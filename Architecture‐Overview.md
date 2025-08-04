# Architecture Overview

This document outlines the architectural decisions, design patterns, and structural organization of the Canvas LMS PHP Package.

## Design Philosophy

The Canvas LMS PHP Package is built with these core principles:

- **Simplicity**: Intuitive API that mirrors Canvas LMS concepts
- **Type Safety**: Leveraging PHP 8.1+ features for robust code
- **Testability**: Interface-based design enabling easy unit testing
- **Maintainability**: Clear separation of concerns and consistent patterns
- **Extensibility**: Base classes and interfaces for easy feature additions

## Core Design Patterns

### 1. Account-as-Default Convention

For resources that exist in multiple contexts (Account, Course, Group, User), Canvas LMS Kit follows a consistent pattern:

```php
// Direct API calls default to Account context
$groups = Group::fetchAll();  // Uses Config::getAccountId()
$rubrics = Rubric::fetchAll(); // Account-level rubrics
$migrations = ContentMigration::fetchAll(); // Account migrations

// Context-specific access via instance methods
$course = Course::find(123);
$courseGroups = $course->getGroups();  // Course-specific groups
$courseRubrics = $course->getRubrics(); // Course-specific rubrics

$user = User::find(456);
$userGroups = $user->groups(); // User's groups
```

**Key Benefits:**
- Consistency across all multi-context resources
- Respects Canvas LMS hierarchy (Account as parent)
- Clean separation of concerns
- Each context class manages its own resources

### 2. Active Record Pattern

Each Canvas resource is represented as an Active Record class that combines data and behavior:

```php
// Static methods for class-level operations
Course::create($data)     // Create new resource
Course::find($id)         // Find by ID
Course::fetchAll($params) // Get multiple resources
Course::update($id, $data) // Update by ID
Course::delete($id)       // Delete by ID

// Instance methods for object-level operations
$course->save()           // Save current state
$course->delete()         // Delete this instance
$course->getName()        // Property getters
$course->setName($name)   // Property setters
```

**Benefits:**
- Intuitive API matching common PHP patterns
- Encapsulates both data and behavior
- Reduces boilerplate code for developers

### 3. Data Transfer Objects (DTOs)

Separate DTOs handle API request formatting and validation:

```php
class CreateCourseDTO extends AbstractBaseDto
{
    public function toArray(): array
    {
        return [
            'course[name]' => $this->name,
            'course[course_code]' => $this->courseCode,
            'course[is_public]' => $this->isPublic,
            // Transform data to Canvas API format
        ];
    }
}
```

**Benefits:**
- Type-safe data handling
- Canvas API format abstraction
- Input validation and transformation
- Reusable across different API endpoints

### 4. Dependency Injection

HTTP client and logger dependencies are injected for flexibility:

```php
interface HttpClientInterface
{
    public function get(string $url, array $options = []): array;
    public function post(string $url, array $data = [], array $options = []): array;
    public function put(string $url, array $data = [], array $options = []): array;
    public function delete(string $url, array $options = []): array;
}
```

**Benefits:**
- Easy unit testing with mocks
- Flexibility to swap HTTP implementations
- PSR-3 logger support for debugging
- Separation of concerns

## Architectural Layers

### 1. Configuration Layer
```
📁 src/Config.php
📁 src/Exceptions/ConfigurationException.php
```

**Responsibility**: Context-aware configuration management
- Multi-tenant configuration support
- Environment variable auto-detection
- Configuration validation and debugging
- Context isolation for testing
- API credentials storage
- Base URL configuration
- Account ID management

#### Traditional Configuration
```php
Config::setApiKey('your-api-key');
Config::setBaseUrl('https://canvas.example.com/api/v1');
Config::setAccountId(1);
```

#### Context-Aware Configuration
```php
// Configure multiple Canvas instances
Config::setContext('production');
Config::setApiKey('prod-api-key');
Config::setBaseUrl('https://prod.canvas.com');
Config::setAccountId(1);

Config::setContext('staging');
Config::setApiKey('staging-api-key');
Config::setBaseUrl('https://staging.canvas.com');
Config::setAccountId(2);

// Switch between contexts
Config::setContext('production');
$course = Course::find(123); // Uses production config
```

#### Environment Auto-Detection
```php
// Automatically loads from CANVAS_* environment variables
Config::autoDetect();

// Or for specific context
Config::autoDetect('production');
```

#### Configuration Features
- **Context Isolation**: Each context maintains separate configuration
- **Backward Compatibility**: Existing code continues to work unchanged
- **Validation**: Built-in configuration validation with detailed error messages
- **Debugging**: Safe configuration debugging with sensitive data masking
- **Environment Integration**: Seamless environment variable integration
- **Middleware Configuration**: Per-context middleware settings

### 2. HTTP Layer
```
📁 src/Http/
├── HttpClient.php
├── HttpClientInterface.php
├── Middleware/
│   ├── MiddlewareInterface.php
│   ├── AbstractMiddleware.php
│   ├── RetryMiddleware.php
│   ├── RateLimitMiddleware.php
│   └── LoggingMiddleware.php
└── Exceptions/
    ├── HttpException.php
    └── CanvasApiException.php
```

**Responsibility**: HTTP communication with Canvas API
- Bearer token authentication
- Request/response handling
- Error response processing
- PSR-3 logging integration
- Automatic retry with exponential backoff
- Canvas API rate limit handling
- Request/response logging

#### Middleware System

The SDK includes a powerful middleware system that provides automatic protection:

##### Default Middleware (Zero Configuration)
```php
// Automatic retry and rate limiting - no configuration needed!
$course = Course::find(123); // Protected by default
```

##### Configurable Middleware
```php
// Global middleware configuration
Config::setMiddleware([
    'retry' => [
        'max_attempts' => 5,
        'delay' => 2000,
        'multiplier' => 2,
        'jitter' => true,
    ],
    'rate_limit' => [
        'bucket_size' => 3000,
        'leak_rate' => 50,
        'wait_on_limit' => true,
        'max_wait_time' => 60,
    ],
    'logging' => [
        'enabled' => true,
        'log_level' => 'debug',
    ],
]);

// Per-context middleware
Config::setContext('production');
Config::setMiddleware([
    'retry' => ['max_attempts' => 3],
    'rate_limit' => ['wait_on_limit' => true],
]);
```

##### Middleware Architecture
- **RetryMiddleware**: Handles transient failures with exponential backoff
- **RateLimitMiddleware**: Implements Canvas's leaky bucket algorithm
- **LoggingMiddleware**: PSR-3 compliant request/response logging
- **Custom Middleware**: Extensible via MiddlewareInterface

### 3. API Layer
```
📁 src/Api/
├── AbstractBaseApi.php
├── Courses/Course.php
├── Users/User.php
├── Modules/Module.php
├── Assignments/Assignment.php
├── Quizzes/Quiz.php
├── Sections/Section.php
├── Enrollments/Enrollment.php
├── DiscussionTopics/DiscussionTopic.php
├── ExternalTools/ExternalTool.php
├── Files/File.php
├── Pages/Page.php
├── Submissions/Submission.php
├── SubmissionComments/SubmissionComment.php
├── QuizSubmissions/QuizSubmission.php
└── Tabs/Tab.php
```

**Responsibility**: Canvas resource management
- Active Record implementation
- CRUD operations
- Business logic
- API endpoint mapping
- Pagination support

### 4. DTO Layer
```
📁 src/Dto/
├── AbstractBaseDto.php
├── Courses/
│   ├── CreateCourseDTO.php
│   └── UpdateCourseDTO.php
├── Users/
│   ├── CreateUserDTO.php
│   └── UpdateUserDTO.php
└── [Other Resources]/
```

**Responsibility**: Data transformation
- Input validation
- Canvas API format conversion
- Type safety enforcement
- Reusable data structures

### 5. Pagination Layer
```
📁 src/Pagination/
├── PaginatedResponse.php
├── PaginationResult.php
└── LinkHeaderParser.php
```

**Responsibility**: Handling paginated API responses
- RFC 5988 Link header parsing
- Automatic page fetching
- Memory-efficient iteration
- Total count tracking

#### Pagination Usage
```php
// Get paginated results
$paginatedCourses = Course::fetchAllPaginated(['per_page' => 50]);

// Access current page data
$currentPageCourses = $paginatedCourses->getData();

// Check pagination info
$hasMore = $paginatedCourses->hasNextPage();
$totalCount = $paginatedCourses->getTotalCount();

// Fetch all pages automatically
$allCourses = Course::fetchAllPages(); // Memory efficient
```

### 6. Exception Layer
```
📁 src/Exceptions/
├── CanvasApiException.php
├── ValidationException.php
├── ConfigurationException.php
└── HttpException.php
```

**Responsibility**: Error handling
- API error responses
- Validation failures
- Configuration issues
- HTTP communication errors

## Class Hierarchy

### Base Classes

#### AbstractBaseApi
All API classes extend this base class:

```php
abstract class AbstractBaseApi
{
    protected HttpClientInterface $httpClient;
    protected LoggerInterface $logger;
    
    // Common CRUD operations
    public static function create(array $data): ?static
    public static function find(int $id): ?static
    public static function fetchAll(array $params = []): array
    public static function update(int $id, array $data): ?static
    public static function delete(int $id): bool
    
    // Instance operations
    public function save(): bool
    public function delete(): bool
    
    // Protected helpers
    protected function getEndpoint(): string
    protected function transformResponse(array $data): void
    protected function validateData(array $data): void
}
```

#### AbstractBaseDto
All DTOs extend this base class:

```php
abstract class AbstractBaseDto
{
    protected array $data = [];
    
    public function __construct(array $data = [])
    {
        $this->data = $data;
        $this->validate();
    }
    
    abstract public function toArray(): array;
    
    protected function validate(): void
    {
        // Common validation logic
    }
    
    // Magic methods for property access
    public function __get(string $property)
    public function __set(string $property, $value): void
    public function __isset(string $property): bool
}
```

## Data Flow

### 1. Create Operation Flow
```
User Code → CreateDTO → API Class → HTTP Client → Canvas API
    ↓
Response ← API Class ← HTTP Client ← Canvas API
```

Example:
```php
// 1. User creates DTO
$dto = new CreateCourseDTO(['name' => 'PHP 101']);

// 2. DTO transforms data
$apiData = $dto->toArray(); // ['course[name]' => 'PHP 101']

// 3. API class sends request
$course = Course::create($apiData);

// 4. Response transformed to object
return $course; // Course instance with Canvas data
```

### 2. Read Operation Flow
```
User Code → API Class → HTTP Client → Canvas API
    ↓
Course Object ← API Class ← HTTP Client ← Canvas API
```

### 3. Update Operation Flow
```
User Code → Course Object → UpdateDTO → HTTP Client → Canvas API
    ↓
Updated Object ← API Class ← HTTP Client ← Canvas API
```

## Error Handling Strategy

### Exception Hierarchy
```
Exception
├── CanvasApiException
│   ├── ValidationException
│   ├── AuthenticationException
│   ├── PermissionException
│   └── ResourceNotFoundException
├── ConfigurationException
└── HttpException
    ├── NetworkException
    └── TimeoutException
```

### Error Flow
```php
try {
    $course = Course::create($invalidData);
} catch (ValidationException $e) {
    // Handle validation errors
    $errors = $e->getFieldErrors();
} catch (CanvasApiException $e) {
    // Handle Canvas API errors
    $statusCode = $e->getStatusCode();
    $message = $e->getMessage();
} catch (Exception $e) {
    // Handle unexpected errors
    $this->logger->error('Unexpected error', ['exception' => $e]);
}
```

## Testing Architecture

### Test Structure
```
tests/
├── Unit/
│   ├── Api/
│   │   ├── CourseTest.php
│   │   └── UserTest.php
│   ├── Dto/
│   │   ├── CreateCourseDTOTest.php
│   │   └── UpdateCourseDTOTest.php
│   └── Http/
│       └── HttpClientTest.php
├── Integration/
│   ├── CourseIntegrationTest.php
│   ├── UserIntegrationTest.php
│   └── MultiTenantConfigTest.php
├── Feature/
│   ├── CourseManagementTest.php
│   └── UserEnrollmentTest.php
└── ConfigTest.php
```

### Context-Aware Testing
The testing framework leverages configuration contexts for better test isolation:

```php
class SomeApiTest extends TestCase
{
    protected function setUp(): void
    {
        parent::setUp();
        
        // Use unique context for test isolation
        Config::setContext('test');
        Config::setApiKey('test-api-key');
        Config::setBaseUrl('https://test.canvas.local');
    }
    
    protected function tearDown(): void
    {
        // Clean up test context
        Config::resetContext('test');
        parent::tearDown();
    }
}
```

### Multi-Tenant Testing
```php
public function testMultipleTenantApiCalls(): void
{
    // Configure first tenant
    Config::setContext('university1');
    Config::setApiKey('uni1-api-key');
    Config::setBaseUrl('https://university1.instructure.com');
    
    // Configure second tenant
    Config::setContext('university2');
    Config::setApiKey('uni2-api-key');
    Config::setBaseUrl('https://university2.instructure.com');
    
    // Test context switching
    Config::setContext('university1');
    $course1 = Course::find(1); // Uses university1 config
    
    Config::setContext('university2');
    $course2 = Course::find(2); // Uses university2 config
    
    // Verify isolation
    $this->assertNotEquals($course1->baseUrl, $course2->baseUrl);
}
```

### Mock Strategy
- **HTTP Client**: Mocked for unit tests
- **Canvas API**: Real API for integration tests
- **Logger**: Test doubles for verification
- **Configuration Contexts**: Isolated test contexts prevent interference

## Performance Considerations

### Lazy Loading
```php
class Course extends AbstractBaseApi
{
    private ?array $modules = null;
    
    public function getModules(): array
    {
        if ($this->modules === null) {
            $this->modules = Module::fetchAll(['course_id' => $this->id]);
        }
        return $this->modules;
    }
}
```

### Caching Strategy
- **HTTP Response Caching**: Optional HTTP client caching layer
- **Object Caching**: In-memory object caching for repeated access
- **Configuration Caching**: Static configuration caching

### Memory Management
- **Selective Loading**: Only load required data
- **Batch Operations**: Support for bulk operations
- **Resource Cleanup**: Proper object destruction

## Security Architecture

### Authentication
- **Bearer Token**: Canvas API token management
- **Token Storage**: Secure configuration handling
- **Token Validation**: Automatic token validation

### Input Validation
- **DTO Validation**: Type-safe input validation
- **Sanitization**: Input sanitization in DTOs
- **Parameter Validation**: API parameter validation

### Secure Defaults
- **HTTPS Only**: Force HTTPS for API communications
- **Timeout Limits**: Reasonable request timeouts
- **Error Masking**: Safe error message exposure

## Extension Points

### Adding New Resources
1. **Create API Class**: Extend `AbstractBaseApi`
2. **Create DTOs**: Extend `AbstractBaseDto` for create/update operations
3. **Add Tests**: Comprehensive test coverage
4. **Update Documentation**: Wiki and PHPDoc updates

### Custom HTTP Clients
Implement `HttpClientInterface` for custom HTTP handling:

```php
class CustomHttpClient implements HttpClientInterface
{
    public function get(string $url, array $options = []): array
    {
        // Custom HTTP implementation
    }
    
    // ... other methods
}

Config::setHttpClient(new CustomHttpClient());
```

### Custom Loggers
Any PSR-3 compatible logger can be used:

```php
$logger = new CustomLogger();
Config::setLogger($logger);
```

This architecture provides a solid foundation for Canvas LMS API integration while maintaining flexibility for future enhancements and customizations.