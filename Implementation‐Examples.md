# Implementation Examples

This page demonstrates how to use the Canvas LMS PHP Package with practical examples following the Active Record pattern, including multi-tenant configuration scenarios.

## Active Record Pattern

Our SDK follows the Active Record pattern, providing intuitive API interactions through both static and instance methods.

### Creating Resources

#### Courses
```php
use CanvasLmsKit\Api\Courses\Course;

// Using static method
$course = Course::create([
    'name' => 'Introduction to Web Development',
    'course_code' => 'WEB101',
    'is_public' => false,
    'course_format' => 'online'
]);

// Using instance method
$course = new Course([
    'name' => 'Advanced JavaScript',
    'course_code' => 'JS201'
]);
$course->save();
```

#### Users
```php
use CanvasLmsKit\Api\Users\User;

$user = User::create([
    'name' => 'John Doe',
    'short_name' => 'John',
    'login_id' => 'john.doe@example.com',
    'email' => 'john.doe@example.com'
]);
```

#### Assignments
```php
use CanvasLmsKit\Api\Assignments\Assignment;

$assignment = Assignment::create([
    'course_id' => 123,
    'name' => 'Final Project',
    'description' => 'Create a web application using PHP',
    'points_possible' => 100,
    'due_at' => '2024-12-31T23:59:00Z'
]);
```

### Finding Resources

#### Single Resource
```php
// Find by ID
$course = Course::find(123);
$user = User::find(456);
$assignment = Assignment::find(789);

// Check if resource exists
if ($course) {
    echo "Course found: " . $course->name;
} else {
    echo "Course not found";
}
```

#### Multiple Resources
```php
// Get all courses
$courses = Course::fetchAll();

// Get all users in a course
$users = User::fetchAll(['course_id' => 123]);

// Get assignments for a course
$assignments = Assignment::fetchAll(['course_id' => 123]);
```

### Updating Resources

#### Using Static Methods
```php
// Update course directly
Course::update(123, [
    'name' => 'Advanced Web Development',
    'course_code' => 'WEB301'
]);

// Update user
User::update(456, [
    'name' => 'Jane Smith',
    'email' => 'jane.smith@example.com'
]);
```

#### Using Instance Methods
```php
// Load, modify, and save
$course = Course::find(123);
$course->name = 'Expert Web Development';
$course->course_code = 'WEB401';
$course->save();

// Update assignment due date
$assignment = Assignment::find(789);
$assignment->due_at = '2024-12-15T23:59:00Z';
$assignment->points_possible = 150;
$assignment->save();
```

### Deleting Resources

#### Using Static Methods
```php
// Delete course
Course::delete(123);

// Delete user
User::delete(456);
```

#### Using Instance Methods
```php
$course = Course::find(123);
if ($course) {
    $course->delete();
}
```

## Data Transfer Objects (DTOs)

Use DTOs for complex data structures and validation:

```php
use CanvasLmsKit\Dto\Courses\CreateCourseDTO;
use CanvasLmsKit\Dto\Assignments\CreateAssignmentDTO;

// Create course with DTO
$courseData = new CreateCourseDTO([
    'name' => 'Data Structures',
    'course_code' => 'CS201',
    'is_public' => false,
    'course_format' => 'blended',
    'default_view' => 'modules'
]);

$course = Course::create($courseData->toArray());
```

## Error Handling

```php
use CanvasLmsKit\Exceptions\CanvasApiException;
use CanvasLmsKit\Exceptions\ValidationException;

try {
    $course = Course::find(999);
    
    if (!$course) {
        throw new \Exception('Course not found');
    }
    
    $course->name = 'Updated Course Name';
    $course->save();
    
} catch (CanvasApiException $e) {
    echo "Canvas API Error: " . $e->getMessage();
    echo "Status Code: " . $e->getStatusCode();
    echo "Response: " . $e->getResponse();
    
} catch (ValidationException $e) {
    echo "Validation Error: " . $e->getMessage();
    echo "Field Errors: " . print_r($e->getFieldErrors(), true);
    
} catch (\Exception $e) {
    echo "General Error: " . $e->getMessage();
}
```

## Multi-Tenant Configuration Examples

### Managing Multiple Canvas Instances

The SDK supports managing multiple Canvas instances using configuration contexts:

#### University Multi-Campus Setup
```php
use CanvasLmsKit\Config;
use CanvasLmsKit\Api\Courses\Course;

// Configure main campus
Config::setContext('main-campus');
Config::setApiKey('main-campus-api-key');
Config::setBaseUrl('https://main.university.edu');
Config::setAccountId(1);

// Configure satellite campus
Config::setContext('satellite-campus');
Config::setApiKey('satellite-api-key');
Config::setBaseUrl('https://satellite.university.edu');
Config::setAccountId(2);

// Create courses on different campuses
Config::setContext('main-campus');
$mainCourse = Course::create([
    'name' => 'Computer Science 101',
    'course_code' => 'CS101-MAIN'
]);

Config::setContext('satellite-campus');
$satelliteCourse = Course::create([
    'name' => 'Computer Science 101',
    'course_code' => 'CS101-SAT'
]);
```

#### Development, Staging, and Production Environments
```php
// Configure development environment
Config::setContext('development');
Config::setApiKey($_ENV['DEV_CANVAS_API_KEY']);
Config::setBaseUrl('https://dev.canvas.university.edu');
Config::setAccountId(1001);

// Configure staging environment
Config::setContext('staging');
Config::setApiKey($_ENV['STAGING_CANVAS_API_KEY']);
Config::setBaseUrl('https://staging.canvas.university.edu');
Config::setAccountId(2001);

// Configure production environment
Config::setContext('production');
Config::setApiKey($_ENV['PROD_CANVAS_API_KEY']);
Config::setBaseUrl('https://canvas.university.edu');
Config::setAccountId(3001);

// Deploy course to all environments
function deployCourseToAllEnvironments(array $courseData): array
{
    $results = [];
    
    foreach (['development', 'staging', 'production'] as $env) {
        Config::setContext($env);
        $course = Course::create($courseData);
        $results[$env] = $course;
    }
    
    return $results;
}

$courseData = [
    'name' => 'Introduction to Data Science',
    'course_code' => 'DS101'
];

$deployedCourses = deployCourseToAllEnvironments($courseData);
```

#### Service Provider Multi-Client Setup
```php
// SaaS platform managing multiple client Canvas instances
class CanvasService
{
    public function setupClient(string $clientId, array $config): void
    {
        Config::setContext($clientId);
        Config::setApiKey($config['api_key']);
        Config::setBaseUrl($config['base_url']);
        Config::setAccountId($config['account_id']);
    }
    
    public function createCourseForClient(string $clientId, array $courseData): Course
    {
        Config::setContext($clientId);
        return Course::create($courseData);
    }
    
    public function syncCoursesAcrossClients(array $clientIds, array $courseData): array
    {
        $results = [];
        
        foreach ($clientIds as $clientId) {
            try {
                $course = $this->createCourseForClient($clientId, $courseData);
                $results[$clientId] = ['success' => true, 'course' => $course];
            } catch (\Exception $e) {
                $results[$clientId] = ['success' => false, 'error' => $e->getMessage()];
            }
        }
        
        return $results;
    }
}

// Usage
$service = new CanvasService();

// Setup clients
$service->setupClient('university-a', [
    'api_key' => 'uni-a-key',
    'base_url' => 'https://univ-a.instructure.com',
    'account_id' => 1
]);

$service->setupClient('university-b', [
    'api_key' => 'uni-b-key',
    'base_url' => 'https://univ-b.instructure.com',
    'account_id' => 1
]);

// Sync course across clients
$results = $service->syncCoursesAcrossClients(
    ['university-a', 'university-b'],
    ['name' => 'Shared Course', 'course_code' => 'SHARED101']
);
```

### Environment-Based Auto-Configuration

#### Using Environment Variables
```php
// .env file for development
// CANVAS_API_KEY=dev-api-key
// CANVAS_BASE_URL=https://dev.canvas.local
// CANVAS_ACCOUNT_ID=1

// .env file for production  
// CANVAS_API_KEY=prod-api-key
// CANVAS_BASE_URL=https://canvas.university.edu
// CANVAS_ACCOUNT_ID=1

// Application bootstrap
Config::autoDetect(); // Automatically loads from environment

// Or load for specific context
Config::autoDetect('production');
```

#### Environment-Specific Configuration Class
```php
class EnvironmentConfig
{
    public static function setupForEnvironment(string $environment): void
    {
        switch ($environment) {
            case 'development':
                Config::setContext('development');
                Config::setApiKey($_ENV['DEV_CANVAS_API_KEY']);
                Config::setBaseUrl('http://localhost:3000'); // HTTP allowed for dev
                Config::setAccountId(1);
                Config::setTimeout(60); // Longer timeout for debugging
                break;
                
            case 'staging':
                Config::setContext('staging');
                Config::setApiKey($_ENV['STAGING_CANVAS_API_KEY']);
                Config::setBaseUrl('https://staging.canvas.example.com');
                Config::setAccountId(2);
                break;
                
            case 'production':
                Config::setContext('production');
                Config::setApiKey($_ENV['PROD_CANVAS_API_KEY']);
                Config::setBaseUrl('https://canvas.example.com');
                Config::setAccountId(1);
                Config::setTimeout(30); // Standard timeout
                break;
                
            default:
                throw new \InvalidArgumentException("Unknown environment: {$environment}");
        }
        
        // Validate configuration
        Config::validate();
    }
}

// Usage in application
$environment = $_ENV['APP_ENV'] ?? 'development';
EnvironmentConfig::setupForEnvironment($environment);
```

### Testing with Contexts

#### Test Isolation
```php
use PHPUnit\Framework\TestCase;
use CanvasLmsKit\Config;
use CanvasLmsKit\Api\Courses\Course;

class CourseTest extends TestCase
{
    protected function setUp(): void
    {
        parent::setUp();
        
        // Use unique context for each test
        $contextName = 'test-' . uniqid();
        Config::setContext($contextName);
        Config::setApiKey('test-api-key');
        Config::setBaseUrl('https://test.canvas.local');
        Config::setAccountId(999);
    }
    
    protected function tearDown(): void
    {
        // Clean up test context
        Config::resetContext(Config::getContext());
        parent::tearDown();
    }
    
    public function testCourseCreation(): void
    {
        $course = Course::create([
            'name' => 'Test Course',
            'course_code' => 'TEST101'
        ]);
        
        $this->assertInstanceOf(Course::class, $course);
        $this->assertEquals('Test Course', $course->name);
    }
}
```

#### Integration Testing Across Environments
```php
class MultiEnvironmentIntegrationTest extends TestCase
{
    public function testCourseCreationAcrossEnvironments(): void
    {
        $courseData = [
            'name' => 'Integration Test Course',
            'course_code' => 'INT101'
        ];
        
        $environments = ['staging', 'integration'];
        $courses = [];
        
        foreach ($environments as $env) {
            Config::setContext($env);
            // Environment-specific setup would be done here
            $courses[$env] = Course::create($courseData);
        }
        
        // Verify courses were created in both environments
        $this->assertCount(2, $courses);
        $this->assertEquals($courseData['name'], $courses['staging']->name);
        $this->assertEquals($courseData['name'], $courses['integration']->name);
    }
}
```

### Configuration Validation and Debugging

#### Configuration Validation
```php
use CanvasLmsKit\Exceptions\ConfigurationException;

function validateAllEnvironments(): array
{
    $environments = ['development', 'staging', 'production'];
    $results = [];
    
    foreach ($environments as $env) {
        try {
            Config::setContext($env);
            Config::validate();
            $results[$env] = ['valid' => true];
        } catch (ConfigurationException $e) {
            $results[$env] = [
                'valid' => false,
                'error' => $e->getMessage()
            ];
        }
    }
    
    return $results;
}

// Check all environment configurations
$validationResults = validateAllEnvironments();
foreach ($validationResults as $env => $result) {
    if (!$result['valid']) {
        echo "Configuration error in {$env}: {$result['error']}\n";
    }
}
```

#### Configuration Debugging
```php
// Debug current configuration (masks sensitive data)
$debug = Config::debugConfig();
print_r($debug);

// Debug specific context
$debug = Config::debugConfig('production');
print_r($debug);

// Compare configurations across contexts
function compareConfigurations(array $contexts): array
{
    $comparison = [];
    
    foreach ($contexts as $context) {
        $comparison[$context] = Config::debugConfig($context);
    }
    
    return $comparison;
}

$comparison = compareConfigurations(['development', 'staging', 'production']);
```

## Navigation
- [← Back to Home](Home)
- [MVP Progress Tracking →](MVP-Progress-Tracking)