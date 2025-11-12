# Implementing DDD Concepts in Laravel

This guide shows how to implement the Domain-Driven Design patterns from this codebase in Laravel applications.

## Table of Contents

1. [Project Structure](#project-structure)
2. [Bounded Contexts](#bounded-contexts)
3. [Domain Layer](#domain-layer)
4. [Application Layer](#application-layer)
5. [Infrastructure Layer](#infrastructure-layer)
6. [CQRS with Laravel](#cqrs-with-laravel)
7. [Event-Driven Architecture](#event-driven-architecture)
8. [Repository Pattern](#repository-pattern)
9. [Service Providers](#service-providers)
10. [Testing Strategy](#testing-strategy)

---

## 1. Project Structure

### Recommended Laravel + DDD Directory Structure

```
app/
├── Domain/                          # Domain Layer (Business Logic)
│   ├── Shared/                      # Shared Kernel
│   │   ├── ValueObjects/
│   │   │   ├── Uuid.php
│   │   │   ├── StringValueObject.php
│   │   │   └── IntValueObject.php
│   │   ├── Aggregates/
│   │   │   └── AggregateRoot.php
│   │   └── Exceptions/
│   │       └── DomainError.php
│   │
│   ├── Courses/                     # Courses Bounded Context
│   │   ├── Models/                  # Aggregates & Entities
│   │   │   ├── Course.php
│   │   │   └── CourseId.php
│   │   ├── ValueObjects/
│   │   │   ├── CourseName.php
│   │   │   └── CourseDuration.php
│   │   ├── Events/
│   │   │   └── CourseCreated.php
│   │   ├── Repositories/            # Repository Interfaces
│   │   │   └── CourseRepository.php
│   │   └── Exceptions/
│   │       └── CourseNotFound.php
│   │
│   └── Videos/                      # Videos Bounded Context
│       └── ...
│
├── Application/                     # Application Layer (Use Cases)
│   ├── Courses/
│   │   ├── Commands/
│   │   │   ├── CreateCourseCommand.php
│   │   │   └── CreateCourseHandler.php
│   │   ├── Queries/
│   │   │   ├── FindCourseQuery.php
│   │   │   └── FindCourseHandler.php
│   │   └── Services/
│   │       ├── CourseCreator.php
│   │       └── CourseFinder.php
│   └── Videos/
│       └── ...
│
├── Infrastructure/                  # Infrastructure Layer
│   ├── Persistence/
│   │   ├── Eloquent/               # Eloquent Repositories
│   │   │   ├── EloquentCourseRepository.php
│   │   │   └── EloquentCourseModel.php
│   │   └── Doctrine/               # Optional: Doctrine Repositories
│   │       └── DoctrineCourseRepository.php
│   ├── Bus/
│   │   ├── LaravelCommandBus.php
│   │   ├── LaravelQueryBus.php
│   │   └── LaravelEventBus.php
│   └── Listeners/                  # Event Subscribers
│       └── IncrementCoursesCounterOnCourseCreated.php
│
├── Http/                           # Laravel's HTTP Layer
│   ├── Controllers/
│   │   └── CourseController.php
│   ├── Requests/
│   │   └── CreateCourseRequest.php
│   └── Resources/
│       └── CourseResource.php
│
└── Providers/
    ├── DomainServiceProvider.php
    └── InfrastructureServiceProvider.php
```

### Key Differences from Standard Laravel

- **Domain layer is framework-agnostic** - No Laravel dependencies
- **Eloquent models are infrastructure** - Not domain entities
- **Controllers are thin** - Delegate to command/query handlers
- **Business logic in domain** - Not in controllers or services

---

## 2. Bounded Contexts

### Organizing Bounded Contexts in Laravel

**Option A: Single Application, Multiple Contexts**
```
app/Domain/Courses/
app/Domain/Videos/
app/Domain/Users/
```

**Option B: Modular Monolith (Recommended for Large Apps)**
```
app/Modules/Courses/
├── Domain/
├── Application/
├── Infrastructure/
└── Http/

app/Modules/Videos/
└── ...
```

**Option C: Multiple Laravel Applications (Microservices)**
```
services/courses/        # Separate Laravel app
services/videos/         # Separate Laravel app
```

### Implementing Context Boundaries

```php
// app/Domain/Courses/Models/Course.php
namespace App\Domain\Courses\Models;

final class Course extends AggregateRoot
{
    public function __construct(
        private readonly CourseId $id,
        private CourseName $name,
        private CourseDuration $duration
    ) {}

    public static function create(
        CourseId $id,
        CourseName $name,
        CourseDuration $duration
    ): self {
        $course = new self($id, $name, $duration);
        $course->record(new CourseCreated(
            $id->value(),
            $name->value(),
            $duration->value()
        ));
        return $course;
    }

    // Getters
    public function id(): CourseId { return $this->id; }
    public function name(): CourseName { return $this->name; }
    public function duration(): CourseDuration { return $this->duration; }
}
```

---

## 3. Domain Layer

### Value Objects

```php
// app/Domain/Shared/ValueObjects/Uuid.php
namespace App\Domain\Shared\ValueObjects;

use InvalidArgumentException;
use Ramsey\Uuid\Uuid as RamseyUuid;

abstract readonly class Uuid
{
    public function __construct(private string $value)
    {
        $this->ensureIsValidUuid($value);
    }

    public static function random(): static
    {
        return new static(RamseyUuid::uuid4()->toString());
    }

    public function value(): string
    {
        return $this->value;
    }

    private function ensureIsValidUuid(string $id): void
    {
        if (!RamseyUuid::isValid($id)) {
            throw new InvalidArgumentException(
                sprintf('<%s> is not a valid UUID', $id)
            );
        }
    }

    public function equals(Uuid $other): bool
    {
        return $this->value() === $other->value();
    }
}
```

```php
// app/Domain/Courses/Models/CourseId.php
namespace App\Domain\Courses\Models;

use App\Domain\Shared\ValueObjects\Uuid;

final readonly class CourseId extends Uuid {}
```

```php
// app/Domain/Courses/ValueObjects/CourseName.php
namespace App\Domain\Courses\ValueObjects;

use InvalidArgumentException;

final readonly class CourseName
{
    public function __construct(private string $value)
    {
        $this->ensureIsValid($value);
    }

    private function ensureIsValid(string $value): void
    {
        if (empty($value)) {
            throw new InvalidArgumentException('Course name cannot be empty');
        }

        if (strlen($value) > 255) {
            throw new InvalidArgumentException('Course name is too long');
        }
    }

    public function value(): string
    {
        return $this->value;
    }
}
```

### Aggregates

```php
// app/Domain/Shared/Aggregates/AggregateRoot.php
namespace App\Domain\Shared\Aggregates;

abstract class AggregateRoot
{
    private array $domainEvents = [];

    final public function pullDomainEvents(): array
    {
        $events = $this->domainEvents;
        $this->domainEvents = [];
        return $events;
    }

    final protected function record(object $domainEvent): void
    {
        $this->domainEvents[] = $domainEvent;
    }
}
```

### Domain Events

```php
// app/Domain/Courses/Events/CourseCreated.php
namespace App\Domain\Courses\Events;

final readonly class CourseCreated
{
    public function __construct(
        public string $courseId,
        public string $name,
        public int $duration,
        public string $occurredAt = ''
    ) {
        $this->occurredAt = $occurredAt ?: now()->toIso8601String();
    }

    public function toPrimitives(): array
    {
        return [
            'courseId' => $this->courseId,
            'name' => $this->name,
            'duration' => $this->duration,
            'occurredAt' => $this->occurredAt,
        ];
    }

    public static function fromPrimitives(array $data): self
    {
        return new self(
            $data['courseId'],
            $data['name'],
            $data['duration'],
            $data['occurredAt'] ?? ''
        );
    }
}
```

### Domain Exceptions

```php
// app/Domain/Shared/Exceptions/DomainError.php
namespace App\Domain\Shared\Exceptions;

use Exception;

abstract class DomainError extends Exception
{
    public function __construct()
    {
        parent::__construct($this->errorMessage());
    }

    abstract public function errorCode(): string;
    abstract protected function errorMessage(): string;
}
```

```php
// app/Domain/Courses/Exceptions/CourseNotFound.php
namespace App\Domain\Courses\Exceptions;

use App\Domain\Shared\Exceptions\DomainError;
use App\Domain\Courses\Models\CourseId;

final class CourseNotFound extends DomainError
{
    public function __construct(private readonly CourseId $id)
    {
        parent::__construct();
    }

    public function errorCode(): string
    {
        return 'course_not_found';
    }

    protected function errorMessage(): string
    {
        return sprintf('Course <%s> not found', $this->id->value());
    }
}
```

---

## 4. Application Layer

### Commands

```php
// app/Application/Courses/Commands/CreateCourseCommand.php
namespace App\Application\Courses\Commands;

final readonly class CreateCourseCommand
{
    public function __construct(
        public string $id,
        public string $name,
        public int $duration
    ) {}
}
```

```php
// app/Application/Courses/Commands/CreateCourseHandler.php
namespace App\Application\Courses\Commands;

use App\Application\Courses\Services\CourseCreator;
use App\Domain\Courses\Models\CourseId;
use App\Domain\Courses\ValueObjects\CourseName;
use App\Domain\Courses\ValueObjects\CourseDuration;

final readonly class CreateCourseHandler
{
    public function __construct(private CourseCreator $creator) {}

    public function handle(CreateCourseCommand $command): void
    {
        $this->creator->create(
            new CourseId($command->id),
            new CourseName($command->name),
            new CourseDuration($command->duration)
        );
    }
}
```

### Application Services

```php
// app/Application/Courses/Services/CourseCreator.php
namespace App\Application\Courses\Services;

use App\Domain\Courses\Models\Course;
use App\Domain\Courses\Models\CourseId;
use App\Domain\Courses\ValueObjects\CourseName;
use App\Domain\Courses\ValueObjects\CourseDuration;
use App\Domain\Courses\Repositories\CourseRepository;
use Illuminate\Contracts\Events\Dispatcher;

final readonly class CourseCreator
{
    public function __construct(
        private CourseRepository $repository,
        private Dispatcher $eventDispatcher
    ) {}

    public function create(
        CourseId $id,
        CourseName $name,
        CourseDuration $duration
    ): void {
        $course = Course::create($id, $name, $duration);

        $this->repository->save($course);

        // Publish domain events
        foreach ($course->pullDomainEvents() as $event) {
            $this->eventDispatcher->dispatch($event);
        }
    }
}
```

### Queries

```php
// app/Application/Courses/Queries/FindCourseQuery.php
namespace App\Application\Courses\Queries;

final readonly class FindCourseQuery
{
    public function __construct(public string $courseId) {}
}
```

```php
// app/Application/Courses/Queries/FindCourseHandler.php
namespace App\Application\Courses\Queries;

use App\Application\Courses\Services\CourseFinder;
use App\Domain\Courses\Models\CourseId;

final readonly class FindCourseHandler
{
    public function __construct(private CourseFinder $finder) {}

    public function handle(FindCourseQuery $query): CourseResponse
    {
        return $this->finder->find(new CourseId($query->courseId));
    }
}
```

```php
// app/Application/Courses/Queries/CourseResponse.php
namespace App\Application\Courses\Queries;

final readonly class CourseResponse
{
    public function __construct(
        public string $id,
        public string $name,
        public int $duration
    ) {}

    public function toArray(): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'duration' => $this->duration,
        ];
    }
}
```

---

## 5. Infrastructure Layer

### Repository Implementation with Eloquent

```php
// app/Infrastructure/Persistence/Eloquent/EloquentCourseModel.php
namespace App\Infrastructure\Persistence\Eloquent;

use Illuminate\Database\Eloquent\Model;

final class EloquentCourseModel extends Model
{
    protected $table = 'courses';
    public $incrementing = false;
    protected $keyType = 'string';
    protected $fillable = ['id', 'name', 'duration'];
}
```

```php
// app/Infrastructure/Persistence/Eloquent/EloquentCourseRepository.php
namespace App\Infrastructure\Persistence\Eloquent;

use App\Domain\Courses\Models\Course;
use App\Domain\Courses\Models\CourseId;
use App\Domain\Courses\ValueObjects\CourseName;
use App\Domain\Courses\ValueObjects\CourseDuration;
use App\Domain\Courses\Repositories\CourseRepository;

final class EloquentCourseRepository implements CourseRepository
{
    public function save(Course $course): void
    {
        EloquentCourseModel::updateOrCreate(
            ['id' => $course->id()->value()],
            [
                'name' => $course->name()->value(),
                'duration' => $course->duration()->value(),
            ]
        );
    }

    public function find(CourseId $id): ?Course
    {
        $model = EloquentCourseModel::find($id->value());

        if (!$model) {
            return null;
        }

        return $this->toDomain($model);
    }

    public function findAll(): array
    {
        return EloquentCourseModel::all()
            ->map(fn($model) => $this->toDomain($model))
            ->toArray();
    }

    private function toDomain(EloquentCourseModel $model): Course
    {
        // Use reflection to reconstruct the aggregate
        return new Course(
            new CourseId($model->id),
            new CourseName($model->name),
            new CourseDuration($model->duration)
        );
    }
}
```

### Command Bus with Laravel

```php
// app/Infrastructure/Bus/LaravelCommandBus.php
namespace App\Infrastructure\Bus;

use Illuminate\Contracts\Bus\Dispatcher;

final readonly class LaravelCommandBus
{
    public function __construct(private Dispatcher $bus) {}

    public function dispatch(object $command): void
    {
        $this->bus->dispatch($command);
    }
}
```

### Query Bus with Laravel

```php
// app/Infrastructure/Bus/LaravelQueryBus.php
namespace App\Infrastructure\Bus;

use Illuminate\Contracts\Bus\Dispatcher;

final readonly class LaravelQueryBus
{
    public function __construct(private Dispatcher $bus) {}

    public function ask(object $query): mixed
    {
        return $this->bus->dispatch($query);
    }
}
```

---

## 6. CQRS with Laravel

### Configuring Command/Query Handlers

```php
// app/Providers/BusServiceProvider.php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Illuminate\Support\Facades\Bus;
use App\Application\Courses\Commands\CreateCourseCommand;
use App\Application\Courses\Commands\CreateCourseHandler;
use App\Application\Courses\Queries\FindCourseQuery;
use App\Application\Courses\Queries\FindCourseHandler;

final class BusServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        // Register command handlers
        Bus::map([
            CreateCourseCommand::class => CreateCourseHandler::class,
        ]);

        // Register query handlers
        Bus::map([
            FindCourseQuery::class => FindCourseHandler::class,
        ]);
    }
}
```

### Using Buses in Controllers

```php
// app/Http/Controllers/CourseController.php
namespace App\Http\Controllers;

use App\Infrastructure\Bus\LaravelCommandBus;
use App\Infrastructure\Bus\LaravelQueryBus;
use App\Application\Courses\Commands\CreateCourseCommand;
use App\Application\Courses\Queries\FindCourseQuery;
use App\Http\Requests\CreateCourseRequest;
use Illuminate\Http\JsonResponse;
use Ramsey\Uuid\Uuid;

final class CourseController
{
    public function __construct(
        private readonly LaravelCommandBus $commandBus,
        private readonly LaravelQueryBus $queryBus
    ) {}

    public function store(CreateCourseRequest $request): JsonResponse
    {
        $courseId = Uuid::uuid4()->toString();

        $this->commandBus->dispatch(new CreateCourseCommand(
            $courseId,
            $request->input('name'),
            $request->input('duration')
        ));

        return response()->json(['id' => $courseId], 201);
    }

    public function show(string $id): JsonResponse
    {
        $response = $this->queryBus->ask(new FindCourseQuery($id));

        return response()->json($response->toArray());
    }
}
```

---

## 7. Event-Driven Architecture

### Laravel Event Listeners for Domain Events

```php
// app/Infrastructure/Listeners/IncrementCoursesCounterOnCourseCreated.php
namespace App\Infrastructure\Listeners;

use App\Domain\Courses\Events\CourseCreated;
use App\Application\CoursesCounter\Services\CoursesCounterIncrementer;

final readonly class IncrementCoursesCounterOnCourseCreated
{
    public function __construct(
        private CoursesCounterIncrementer $incrementer
    ) {}

    public function handle(CourseCreated $event): void
    {
        $this->incrementer->increment();
    }
}
```

### Registering Event Listeners

```php
// app/Providers/EventServiceProvider.php
namespace App\Providers;

use Illuminate\Foundation\Support\Providers\EventServiceProvider as ServiceProvider;
use App\Domain\Courses\Events\CourseCreated;
use App\Infrastructure\Listeners\IncrementCoursesCounterOnCourseCreated;

final class EventServiceProvider extends ServiceProvider
{
    protected $listen = [
        CourseCreated::class => [
            IncrementCoursesCounterOnCourseCreated::class,
        ],
    ];
}
```

### Async Event Processing with Queues

```php
// Make listener queueable
namespace App\Infrastructure\Listeners;

use Illuminate\Contracts\Queue\ShouldQueue;

final readonly class IncrementCoursesCounterOnCourseCreated implements ShouldQueue
{
    public string $queue = 'domain-events';
    public int $tries = 3;

    // ... same as before
}
```

### Event Sourcing in Laravel

```php
// app/Infrastructure/EventStore/MySqlEventStore.php
namespace App\Infrastructure\EventStore;

use Illuminate\Support\Facades\DB;

final class MySqlEventStore
{
    public function append(string $aggregateId, array $events): void
    {
        foreach ($events as $event) {
            DB::table('domain_events')->insert([
                'aggregate_id' => $aggregateId,
                'event_type' => get_class($event),
                'event_data' => json_encode($event->toPrimitives()),
                'occurred_at' => $event->occurredAt,
                'created_at' => now(),
            ]);
        }
    }

    public function getEventsForAggregate(string $aggregateId): array
    {
        $rows = DB::table('domain_events')
            ->where('aggregate_id', $aggregateId)
            ->orderBy('id')
            ->get();

        return $rows->map(function ($row) {
            $eventClass = $row->event_type;
            return $eventClass::fromPrimitives(json_decode($row->event_data, true));
        })->toArray();
    }
}
```

---

## 8. Repository Pattern

### Repository Interface

```php
// app/Domain/Courses/Repositories/CourseRepository.php
namespace App\Domain\Courses\Repositories;

use App\Domain\Courses\Models\Course;
use App\Domain\Courses\Models\CourseId;

interface CourseRepository
{
    public function save(Course $course): void;
    public function find(CourseId $id): ?Course;
    public function findAll(): array;
}
```

### Binding in Service Provider

```php
// app/Providers/RepositoryServiceProvider.php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use App\Domain\Courses\Repositories\CourseRepository;
use App\Infrastructure\Persistence\Eloquent\EloquentCourseRepository;

final class RepositoryServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->bind(
            CourseRepository::class,
            EloquentCourseRepository::class
        );
    }
}
```

### Criteria Pattern with Eloquent

```php
// app/Domain/Shared/Criteria/Criteria.php
namespace App\Domain\Shared\Criteria;

final readonly class Criteria
{
    public function __construct(
        private array $filters = [],
        private ?string $orderBy = null,
        private ?string $order = 'asc',
        private ?int $limit = null,
        private ?int $offset = null
    ) {}

    // Getters...
}
```

```php
// app/Infrastructure/Persistence/Eloquent/CriteriaBuilder.php
namespace App\Infrastructure\Persistence\Eloquent;

use App\Domain\Shared\Criteria\Criteria;
use Illuminate\Database\Eloquent\Builder;

final class CriteriaBuilder
{
    public static function apply(Builder $query, Criteria $criteria): Builder
    {
        // Apply filters
        foreach ($criteria->filters() as $field => $value) {
            if (is_array($value)) {
                $query->whereIn($field, $value);
            } else {
                $query->where($field, $value);
            }
        }

        // Apply ordering
        if ($criteria->orderBy()) {
            $query->orderBy($criteria->orderBy(), $criteria->order());
        }

        // Apply pagination
        if ($criteria->limit()) {
            $query->limit($criteria->limit());
        }

        if ($criteria->offset()) {
            $query->offset($criteria->offset());
        }

        return $query;
    }
}
```

---

## 9. Service Providers

### Domain Service Provider

```php
// app/Providers/DomainServiceProvider.php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;

final class DomainServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        // Register domain services if needed
    }

    public function boot(): void
    {
        // Bootstrap domain-specific configurations
    }
}
```

### Infrastructure Service Provider

```php
// app/Providers/InfrastructureServiceProvider.php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use App\Infrastructure\Bus\LaravelCommandBus;
use App\Infrastructure\Bus\LaravelQueryBus;

final class InfrastructureServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        // Register command bus
        $this->app->singleton(LaravelCommandBus::class);

        // Register query bus
        $this->app->singleton(LaravelQueryBus::class);
    }
}
```

---

## 10. Testing Strategy

### Unit Tests for Domain Layer

```php
// tests/Unit/Domain/Courses/CourseTest.php
namespace Tests\Unit\Domain\Courses;

use Tests\TestCase;
use App\Domain\Courses\Models\Course;
use App\Domain\Courses\Models\CourseId;
use App\Domain\Courses\ValueObjects\CourseName;
use App\Domain\Courses\ValueObjects\CourseDuration;
use App\Domain\Courses\Events\CourseCreated;

final class CourseTest extends TestCase
{
    public function test_it_creates_a_course(): void
    {
        $id = CourseId::random();
        $name = new CourseName('DDD with Laravel');
        $duration = new CourseDuration(120);

        $course = Course::create($id, $name, $duration);

        $this->assertEquals($id, $course->id());
        $this->assertEquals($name, $course->name());
        $this->assertEquals($duration, $course->duration());
    }

    public function test_it_records_course_created_event(): void
    {
        $course = Course::create(
            CourseId::random(),
            new CourseName('DDD with Laravel'),
            new CourseDuration(120)
        );

        $events = $course->pullDomainEvents();

        $this->assertCount(1, $events);
        $this->assertInstanceOf(CourseCreated::class, $events[0]);
    }
}
```

### Integration Tests for Application Layer

```php
// tests/Integration/Application/Courses/CourseCreatorTest.php
namespace Tests\Integration\Application\Courses;

use Tests\TestCase;
use App\Application\Courses\Services\CourseCreator;
use App\Domain\Courses\Models\CourseId;
use App\Domain\Courses\ValueObjects\CourseName;
use App\Domain\Courses\ValueObjects\CourseDuration;
use App\Domain\Courses\Repositories\CourseRepository;

final class CourseCreatorTest extends TestCase
{
    public function test_it_creates_and_persists_a_course(): void
    {
        $creator = app(CourseCreator::class);
        $repository = app(CourseRepository::class);

        $id = CourseId::random();
        $name = new CourseName('DDD with Laravel');
        $duration = new CourseDuration(120);

        $creator->create($id, $name, $duration);

        $course = $repository->find($id);

        $this->assertNotNull($course);
        $this->assertEquals($id->value(), $course->id()->value());
    }
}
```

### Feature Tests for HTTP Layer

```php
// tests/Feature/Http/Controllers/CourseControllerTest.php
namespace Tests\Feature\Http\Controllers;

use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

final class CourseControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_it_creates_a_course_via_api(): void
    {
        $response = $this->postJson('/api/courses', [
            'name' => 'DDD with Laravel',
            'duration' => 120,
        ]);

        $response->assertStatus(201)
            ->assertJsonStructure(['id']);

        $this->assertDatabaseHas('courses', [
            'name' => 'DDD with Laravel',
            'duration' => 120,
        ]);
    }

    public function test_it_finds_a_course_via_api(): void
    {
        // Arrange
        $createResponse = $this->postJson('/api/courses', [
            'name' => 'DDD with Laravel',
            'duration' => 120,
        ]);
        $courseId = $createResponse->json('id');

        // Act
        $response = $this->getJson("/api/courses/{$courseId}");

        // Assert
        $response->assertStatus(200)
            ->assertJson([
                'id' => $courseId,
                'name' => 'DDD with Laravel',
                'duration' => 120,
            ]);
    }
}
```

---

## Key Takeaways

### 1. Laravel Features That Support DDD

- **Service Container**: Perfect for dependency injection
- **Service Providers**: Organize bounded context bindings
- **Events & Listeners**: Native event-driven architecture
- **Queues**: Async processing for domain events
- **Eloquent**: Can be used as infrastructure layer (not domain)
- **Bus/Dispatcher**: Can implement command/query buses

### 2. What to Avoid

- Don't put business logic in Eloquent models
- Don't use Eloquent models as domain entities
- Don't couple domain layer to Laravel framework
- Don't use controllers for business logic
- Don't skip the application layer

### 3. Benefits of DDD in Laravel

- **Testability**: Domain logic is framework-independent
- **Maintainability**: Clear separation of concerns
- **Scalability**: Easy to extract bounded contexts
- **Flexibility**: Can swap infrastructure implementations
- **Clarity**: Business logic is explicit and readable

### 4. When to Use DDD in Laravel

**Use DDD when:**
- Complex business rules
- Large application with multiple contexts
- Long-term project requiring maintainability
- Team needs clear boundaries

**Standard Laravel is fine when:**
- Simple CRUD applications
- MVP or prototype
- Small team or solo developer
- Time-to-market is critical

---

## Additional Resources

- [Domain-Driven Design by Eric Evans](https://www.domainlanguage.com/ddd/)
- [Implementing Domain-Driven Design by Vaughn Vernon](https://vaughnvernon.com/)
- [Laravel Beyond CRUD by Brent Roose](https://laravel-beyond-crud.com/)
- [DDD in PHP YouTube Series](https://www.youtube.com/c/CodelyTV)

---

## Migration Path

### From Standard Laravel to DDD

1. **Start with new features** - Apply DDD to new modules
2. **Extract value objects** - Identify primitives to encapsulate
3. **Create repository interfaces** - Abstract Eloquent away
4. **Move business logic** - From controllers/Eloquent to domain
5. **Introduce command/query buses** - Decouple HTTP from logic
6. **Add domain events** - Enable reactive architecture
7. **Refactor incrementally** - Don't rewrite everything at once

### Example Migration

**Before (Traditional Laravel):**
```php
// app/Http/Controllers/CourseController.php
public function store(Request $request)
{
    $course = Course::create($request->validated());
    event(new CourseCreated($course));
    return response()->json($course, 201);
}
```

**After (DDD):**
```php
// app/Http/Controllers/CourseController.php
public function store(CreateCourseRequest $request)
{
    $courseId = Uuid::uuid4()->toString();

    $this->commandBus->dispatch(new CreateCourseCommand(
        $courseId,
        $request->input('name'),
        $request->input('duration')
    ));

    return response()->json(['id' => $courseId], 201);
}
```

This approach gives you the best of both worlds: Laravel's developer experience with DDD's architectural benefits.
