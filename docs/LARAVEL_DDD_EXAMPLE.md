# Practical Example: Course Management in Laravel with DDD

This document shows a complete, working example of implementing a Course feature using DDD in Laravel, comparing it with traditional Laravel approaches.

---

## Comparison: Traditional Laravel vs DDD Laravel

### Traditional Laravel Approach

#### 1. Eloquent Model (app/Models/Course.php)
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Factories\HasFactory;

class Course extends Model
{
    use HasFactory;

    protected $fillable = ['id', 'name', 'duration'];

    // Business logic mixed with persistence
    public static function createCourse(string $name, int $duration): self
    {
        if (empty($name)) {
            throw new \InvalidArgumentException('Name cannot be empty');
        }

        return self::create([
            'id' => \Ramsey\Uuid\Uuid::uuid4()->toString(),
            'name' => $name,
            'duration' => $duration,
        ]);
    }

    public function videos()
    {
        return $this->hasMany(Video::class);
    }
}
```

#### 2. Controller (app/Http/Controllers/CourseController.php)
```php
namespace App\Http\Controllers;

use App\Models\Course;
use Illuminate\Http\Request;
use Illuminate\Http\JsonResponse;

class CourseController extends Controller
{
    public function store(Request $request): JsonResponse
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'duration' => 'required|integer|min:1',
        ]);

        // Business logic in controller
        $course = Course::createCourse(
            $validated['name'],
            $validated['duration']
        );

        // Event fired
        event(new \App\Events\CourseCreated($course));

        return response()->json($course, 201);
    }

    public function show(string $id): JsonResponse
    {
        $course = Course::findOrFail($id);
        return response()->json($course);
    }

    public function index(): JsonResponse
    {
        $courses = Course::all();
        return response()->json($courses);
    }
}
```

---

### DDD Laravel Approach

#### 1. Domain Layer

**Value Objects:**
```php
// app/Domain/Courses/ValueObjects/CourseId.php
namespace App\Domain\Courses\ValueObjects;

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
            throw new InvalidArgumentException('Course name must not exceed 255 characters');
        }
    }

    public function value(): string
    {
        return $this->value;
    }

    public function equals(CourseName $other): bool
    {
        return $this->value === $other->value;
    }
}
```

```php
// app/Domain/Courses/ValueObjects/CourseDuration.php
namespace App\Domain\Courses\ValueObjects;

use InvalidArgumentException;

final readonly class CourseDuration
{
    public function __construct(private int $minutes)
    {
        $this->ensureIsValid($minutes);
    }

    private function ensureIsValid(int $minutes): void
    {
        if ($minutes < 1) {
            throw new InvalidArgumentException('Course duration must be at least 1 minute');
        }

        if ($minutes > 10080) { // 7 days in minutes
            throw new InvalidArgumentException('Course duration cannot exceed 7 days');
        }
    }

    public function value(): int
    {
        return $this->minutes;
    }

    public function inHours(): float
    {
        return $this->minutes / 60;
    }

    public function equals(CourseDuration $other): bool
    {
        return $this->minutes === $other->minutes;
    }
}
```

**Aggregate Root:**
```php
// app/Domain/Courses/Models/Course.php
namespace App\Domain\Courses\Models;

use App\Domain\Shared\Aggregates\AggregateRoot;
use App\Domain\Courses\ValueObjects\CourseId;
use App\Domain\Courses\ValueObjects\CourseName;
use App\Domain\Courses\ValueObjects\CourseDuration;
use App\Domain\Courses\Events\CourseCreated;
use App\Domain\Courses\Events\CourseNameChanged;

final class Course extends AggregateRoot
{
    private function __construct(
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

    public function changeName(CourseName $newName): void
    {
        if ($this->name->equals($newName)) {
            return; // No change needed
        }

        $oldName = $this->name;
        $this->name = $newName;

        $this->record(new CourseNameChanged(
            $this->id->value(),
            $oldName->value(),
            $newName->value()
        ));
    }

    public function changeDuration(CourseDuration $newDuration): void
    {
        $this->duration = $newDuration;
    }

    // Getters
    public function id(): CourseId
    {
        return $this->id;
    }

    public function name(): CourseName
    {
        return $this->name;
    }

    public function duration(): CourseDuration
    {
        return $this->duration;
    }

    // Business rules
    public function isShortCourse(): bool
    {
        return $this->duration->value() < 60;
    }

    public function isLongCourse(): bool
    {
        return $this->duration->value() > 480; // 8 hours
    }
}
```

**Domain Events:**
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

**Repository Interface:**
```php
// app/Domain/Courses/Repositories/CourseRepository.php
namespace App\Domain\Courses\Repositories;

use App\Domain\Courses\Models\Course;
use App\Domain\Courses\ValueObjects\CourseId;

interface CourseRepository
{
    public function save(Course $course): void;
    public function find(CourseId $id): ?Course;
    public function findAll(): array;
    public function delete(CourseId $id): void;
}
```

**Domain Exceptions:**
```php
// app/Domain/Courses/Exceptions/CourseNotFound.php
namespace App\Domain\Courses\Exceptions;

use App\Domain\Shared\Exceptions\DomainError;
use App\Domain\Courses\ValueObjects\CourseId;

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

#### 2. Application Layer

**Commands:**
```php
// app/Application/Courses/Commands/CreateCourse/CreateCourseCommand.php
namespace App\Application\Courses\Commands\CreateCourse;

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
// app/Application/Courses/Commands/CreateCourse/CreateCourseHandler.php
namespace App\Application\Courses\Commands\CreateCourse;

use App\Application\Courses\Services\CourseCreator;
use App\Domain\Courses\ValueObjects\CourseId;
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

**Queries:**
```php
// app/Application/Courses/Queries/FindCourse/FindCourseQuery.php
namespace App\Application\Courses\Queries\FindCourse;

final readonly class FindCourseQuery
{
    public function __construct(public string $courseId) {}
}
```

```php
// app/Application/Courses/Queries/FindCourse/CourseResponse.php
namespace App\Application\Courses\Queries\FindCourse;

final readonly class CourseResponse
{
    public function __construct(
        public string $id,
        public string $name,
        public int $duration,
        public float $durationInHours,
        public bool $isShortCourse,
        public bool $isLongCourse
    ) {}

    public function toArray(): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'duration' => $this->duration,
            'duration_in_hours' => $this->durationInHours,
            'is_short_course' => $this->isShortCourse,
            'is_long_course' => $this->isLongCourse,
        ];
    }
}
```

```php
// app/Application/Courses/Queries/FindCourse/FindCourseHandler.php
namespace App\Application\Courses\Queries\FindCourse;

use App\Domain\Courses\ValueObjects\CourseId;
use App\Domain\Courses\Repositories\CourseRepository;
use App\Domain\Courses\Exceptions\CourseNotFound;

final readonly class FindCourseHandler
{
    public function __construct(private CourseRepository $repository) {}

    public function handle(FindCourseQuery $query): CourseResponse
    {
        $courseId = new CourseId($query->courseId);
        $course = $this->repository->find($courseId);

        if (!$course) {
            throw new CourseNotFound($courseId);
        }

        return new CourseResponse(
            $course->id()->value(),
            $course->name()->value(),
            $course->duration()->value(),
            $course->duration()->inHours(),
            $course->isShortCourse(),
            $course->isLongCourse()
        );
    }
}
```

**Application Services:**
```php
// app/Application/Courses/Services/CourseCreator.php
namespace App\Application\Courses\Services;

use App\Domain\Courses\Models\Course;
use App\Domain\Courses\ValueObjects\CourseId;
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

#### 3. Infrastructure Layer

**Eloquent Model (Infrastructure, not Domain):**
```php
// app/Infrastructure/Persistence/Eloquent/Models/EloquentCourse.php
namespace App\Infrastructure\Persistence\Eloquent\Models;

use Illuminate\Database\Eloquent\Model;

final class EloquentCourse extends Model
{
    protected $table = 'courses';
    public $incrementing = false;
    protected $keyType = 'string';
    protected $fillable = ['id', 'name', 'duration'];
    protected $casts = [
        'duration' => 'integer',
    ];
}
```

**Repository Implementation:**
```php
// app/Infrastructure/Persistence/Eloquent/EloquentCourseRepository.php
namespace App\Infrastructure\Persistence\Eloquent;

use App\Domain\Courses\Models\Course;
use App\Domain\Courses\ValueObjects\CourseId;
use App\Domain\Courses\ValueObjects\CourseName;
use App\Domain\Courses\ValueObjects\CourseDuration;
use App\Domain\Courses\Repositories\CourseRepository;
use App\Infrastructure\Persistence\Eloquent\Models\EloquentCourse;

final class EloquentCourseRepository implements CourseRepository
{
    public function save(Course $course): void
    {
        EloquentCourse::updateOrCreate(
            ['id' => $course->id()->value()],
            [
                'name' => $course->name()->value(),
                'duration' => $course->duration()->value(),
            ]
        );
    }

    public function find(CourseId $id): ?Course
    {
        $model = EloquentCourse::find($id->value());

        return $model ? $this->toDomain($model) : null;
    }

    public function findAll(): array
    {
        return EloquentCourse::all()
            ->map(fn($model) => $this->toDomain($model))
            ->toArray();
    }

    public function delete(CourseId $id): void
    {
        EloquentCourse::where('id', $id->value())->delete();
    }

    private function toDomain(EloquentCourse $model): Course
    {
        // Use reflection to reconstruct the aggregate
        // This is necessary because the aggregate constructor is private
        $reflection = new \ReflectionClass(Course::class);
        $constructor = $reflection->getConstructor();
        $constructor->setAccessible(true);

        $course = $reflection->newInstanceWithoutConstructor();
        $constructor->invoke(
            $course,
            new CourseId($model->id),
            new CourseName($model->name),
            new CourseDuration($model->duration)
        );

        return $course;
    }
}
```

**Event Listener:**
```php
// app/Infrastructure/Listeners/IncrementCoursesCounterOnCourseCreated.php
namespace App\Infrastructure\Listeners;

use App\Domain\Courses\Events\CourseCreated;
use Illuminate\Support\Facades\Cache;

final class IncrementCoursesCounterOnCourseCreated
{
    public function handle(CourseCreated $event): void
    {
        // Example: Update a counter in cache
        Cache::increment('courses_count');

        // You could also update a read model, send notifications, etc.
        \Log::info('Course created', [
            'course_id' => $event->courseId,
            'name' => $event->name,
        ]);
    }
}
```

#### 4. HTTP Layer

**Form Request:**
```php
// app/Http/Requests/CreateCourseRequest.php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

final class CreateCourseRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            'name' => 'required|string|max:255',
            'duration' => 'required|integer|min:1|max:10080',
        ];
    }

    public function messages(): array
    {
        return [
            'name.required' => 'Course name is required',
            'duration.min' => 'Course duration must be at least 1 minute',
            'duration.max' => 'Course duration cannot exceed 7 days',
        ];
    }
}
```

**Controller:**
```php
// app/Http/Controllers/Api/CourseController.php
namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Requests\CreateCourseRequest;
use App\Infrastructure\Bus\LaravelCommandBus;
use App\Infrastructure\Bus\LaravelQueryBus;
use App\Application\Courses\Commands\CreateCourse\CreateCourseCommand;
use App\Application\Courses\Queries\FindCourse\FindCourseQuery;
use App\Application\Courses\Queries\ListCourses\ListCoursesQuery;
use Illuminate\Http\JsonResponse;
use Ramsey\Uuid\Uuid;

final class CourseController extends Controller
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

    public function index(): JsonResponse
    {
        $response = $this->queryBus->ask(new ListCoursesQuery());

        return response()->json($response->toArray());
    }
}
```

**Exception Handler:**
```php
// app/Exceptions/Handler.php
namespace App\Exceptions;

use Illuminate\Foundation\Exceptions\Handler as ExceptionHandler;
use App\Domain\Shared\Exceptions\DomainError;
use App\Domain\Courses\Exceptions\CourseNotFound;
use Throwable;

class Handler extends ExceptionHandler
{
    public function register(): void
    {
        $this->renderable(function (DomainError $e) {
            $statusCode = match (get_class($e)) {
                CourseNotFound::class => 404,
                default => 400,
            };

            return response()->json([
                'error' => $e->errorCode(),
                'message' => $e->getMessage(),
            ], $statusCode);
        });
    }
}
```

#### 5. Service Providers

```php
// app/Providers/BusServiceProvider.php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Illuminate\Support\Facades\Bus;
use App\Application\Courses\Commands\CreateCourse\CreateCourseCommand;
use App\Application\Courses\Commands\CreateCourse\CreateCourseHandler;
use App\Application\Courses\Queries\FindCourse\FindCourseQuery;
use App\Application\Courses\Queries\FindCourse\FindCourseHandler;

final class BusServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        Bus::map([
            // Commands
            CreateCourseCommand::class => CreateCourseHandler::class,

            // Queries
            FindCourseQuery::class => FindCourseHandler::class,
        ]);
    }
}
```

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

---

## Feature Comparison

| Aspect | Traditional Laravel | DDD Laravel |
|--------|-------------------|-------------|
| **Domain Logic** | Mixed in Model/Controller | Isolated in Domain layer |
| **Validation** | FormRequest + Model | Value Objects + Domain Rules |
| **Persistence** | Eloquent Model = Entity | Eloquent = Infrastructure |
| **Testing** | Couples to database | Unit tests without DB |
| **Events** | Laravel Events | Domain Events + Laravel Events |
| **Dependencies** | Framework-coupled | Framework-independent domain |
| **Complexity** | Lower initial complexity | Higher initial complexity |
| **Scalability** | Harder to scale logic | Easy to extract/scale |
| **Refactoring** | Risky, tightly coupled | Safe, loosely coupled |
| **Learning Curve** | Easier for beginners | Steeper for beginners |

---

## When to Use Each Approach

### Use Traditional Laravel When:
- Building MVPs or prototypes
- Simple CRUD applications
- Small team or solo developer
- Time-to-market is critical
- Business logic is straightforward
- Application unlikely to grow significantly

### Use DDD Laravel When:
- Complex business rules and logic
- Large application with multiple bounded contexts
- Long-term project requiring maintainability
- Team needs clear boundaries and contracts
- Application expected to scale and evolve
- Business domain is rich and nuanced
- Multiple teams working on different contexts

---

## Directory Structure Summary

```
app/
├── Domain/                 # Pure business logic (framework-independent)
│   ├── Courses/
│   │   ├── Models/        # Aggregates
│   │   ├── ValueObjects/  # Value Objects
│   │   ├── Events/        # Domain Events
│   │   ├── Repositories/  # Repository Interfaces
│   │   └── Exceptions/    # Domain Exceptions
│   └── Shared/            # Shared Kernel
│
├── Application/           # Use Cases (orchestration)
│   └── Courses/
│       ├── Commands/      # Write operations
│       ├── Queries/       # Read operations
│       └── Services/      # Application services
│
├── Infrastructure/        # External concerns (Laravel-coupled)
│   ├── Persistence/
│   │   └── Eloquent/     # Repository implementations
│   ├── Bus/              # Command/Query buses
│   └── Listeners/        # Event handlers
│
└── Http/                 # HTTP layer (thin controllers)
    ├── Controllers/
    ├── Requests/
    └── Resources/
```

---

## Testing Example

### Traditional Laravel Test
```php
public function test_it_creates_a_course(): void
{
    $response = $this->postJson('/api/courses', [
        'name' => 'DDD Course',
        'duration' => 120,
    ]);

    $response->assertStatus(201);
    $this->assertDatabaseHas('courses', ['name' => 'DDD Course']);
}
```

### DDD Laravel Tests

**Unit Test (No Database):**
```php
public function test_course_creation_records_event(): void
{
    $course = Course::create(
        CourseId::random(),
        new CourseName('DDD Course'),
        new CourseDuration(120)
    );

    $events = $course->pullDomainEvents();

    $this->assertCount(1, $events);
    $this->assertInstanceOf(CourseCreated::class, $events[0]);
}
```

**Integration Test:**
```php
public function test_course_creator_saves_course(): void
{
    $creator = app(CourseCreator::class);
    $repository = app(CourseRepository::class);

    $id = CourseId::random();
    $creator->create(
        $id,
        new CourseName('DDD Course'),
        new CourseDuration(120)
    );

    $course = $repository->find($id);
    $this->assertNotNull($course);
}
```

**Feature Test:**
```php
public function test_api_creates_course(): void
{
    $response = $this->postJson('/api/courses', [
        'name' => 'DDD Course',
        'duration' => 120,
    ]);

    $response->assertStatus(201);
}
```

---

## Conclusion

DDD in Laravel provides:
- **Clear separation** between business logic and framework
- **Better testability** with unit tests for domain logic
- **Improved maintainability** through explicit boundaries
- **Scalability** for complex applications
- **Team collaboration** with well-defined contracts

The trade-off is **increased initial complexity**, so choose based on your project's needs and expected growth.
