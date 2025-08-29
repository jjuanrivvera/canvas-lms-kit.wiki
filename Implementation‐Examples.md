# Implementation Examples

This page demonstrates how to use the Canvas LMS PHP Package with practical examples following the Active Record pattern, including multi-tenant configuration scenarios and comprehensive logging.

## Active Record Pattern

Our SDK follows the Active Record pattern, providing intuitive API interactions through both static and instance methods.

### Creating Resources

#### Courses
```php
use CanvasLMS\Api\Courses\Course;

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
use CanvasLMS\Api\Users\User;

$user = User::create([
    'name' => 'John Doe',
    'short_name' => 'John',
    'login_id' => 'john.doe@example.com',
    'email' => 'john.doe@example.com'
]);
```

#### Assignments
```php
use CanvasLMS\Api\Assignments\Assignment;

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
// Get first page of courses
$courses = Course::get();

// Get ALL courses
$allCourses = Course::all();

// Get users in a course with pagination
$users = User::get(['course_id' => 123]);     // First page
$allUsers = User::all(['course_id' => 123]);  // All pages

// Get assignments for a course
$assignments = Assignment::get(['course_id' => 123]);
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

**Note:** The SDK internally uses DTOs for validation, but you can simply pass arrays to all methods. DTOs are optional for advanced use cases.

```php
// Recommended: Using arrays (simple and clean)
$course = Course::create([
    'name' => 'Data Structures',
    'course_code' => 'CS201',
    'is_public' => false,
    'course_format' => 'blended',
    'default_view' => 'modules'
]);

// Optional: Using DTOs explicitly (for advanced validation)
use CanvasLMS\Dto\Courses\CreateCourseDTO;

$courseData = new CreateCourseDTO([
    'name' => 'Data Structures',
    'course_code' => 'CS201',
    'is_public' => false,
    'course_format' => 'blended',
    'default_view' => 'modules'
]);
$course = Course::create($courseData);
```

## Error Handling

```php
use CanvasLMS\Exceptions\CanvasApiException;
use CanvasLMS\Exceptions\ValidationException;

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
use CanvasLMS\Config;
use CanvasLMS\Api\Courses\Course;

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

### Middleware Configuration Examples

#### Default Middleware (Zero Configuration)
```php
// No setup needed - automatic retry and rate limiting!
use CanvasLMS\Api\Courses\Course;

$course = Course::find(123); // Automatically protected
```

#### Customizing Middleware Globally
```php
use CanvasLMS\Config;

// Configure middleware for all API calls
Config::setMiddleware([
    'retry' => [
        'max_attempts' => 5,
        'delay' => 2000,        // Start with 2 second delay
        'multiplier' => 2,      // Exponential backoff
        'jitter' => true,       // Add randomness to prevent thundering herd
    ],
    'rate_limit' => [
        'bucket_size' => 3000,  // Canvas default
        'leak_rate' => 50,      // Units leaked per second
        'wait_on_limit' => true,// Wait when rate limited
        'max_wait_time' => 60,  // Max 60 seconds wait
    ],
    'logging' => [
        'enabled' => true,
        'log_level' => 'debug',
        'log_timing' => true,
    ],
]);
```

#### Per-Environment Middleware
```php
// Development environment - aggressive retry, no rate limiting
Config::setContext('development');
Config::setApiKey('dev-key');
Config::setBaseUrl('https://dev.canvas.local');
Config::setMiddleware([
    'retry' => ['max_attempts' => 10, 'delay' => 100],
    'rate_limit' => ['enabled' => false],
    'logging' => ['enabled' => true, 'log_level' => 'debug'],
]);

// Production environment - conservative settings
Config::setContext('production');
Config::setApiKey('prod-key');
Config::setBaseUrl('https://canvas.company.com');
Config::setMiddleware([
    'retry' => ['max_attempts' => 3, 'delay' => 1000],
    'rate_limit' => ['wait_on_limit' => true, 'max_wait_time' => 30],
    'logging' => ['enabled' => true, 'log_level' => 'warning'],
]);

// Test environment - fail fast
Config::setContext('test');
Config::setApiKey('test-key');
Config::setBaseUrl('https://test.canvas.local');
Config::setMiddleware([
    'retry' => ['max_attempts' => 1],
    'rate_limit' => ['wait_on_limit' => false],
]);
```

#### Disabling Specific Middleware
```php
// Disable rate limiting for batch operations
Config::setMiddleware([
    'rate_limit' => ['enabled' => false],
]);

// Effectively disable retry by setting max_attempts to 1
Config::setMiddleware([
    'retry' => ['max_attempts' => 1],
]);

// Disable all middleware (not recommended)
Config::setMiddleware([
    'retry' => ['max_attempts' => 1],
    'rate_limit' => ['enabled' => false],
    'logging' => ['enabled' => false],
]);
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
use CanvasLMS\Config;
use CanvasLMS\Api\Courses\Course;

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
use CanvasLMS\Exceptions\ConfigurationException;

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

## ModuleItem Usage Examples

ModuleItem API provides comprehensive support for managing individual content items within Canvas modules. It requires both Course and Module context for operation.

### Basic ModuleItem Operations

#### Setting Context and Creating Items
```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Modules\Module;
use CanvasLMS\Api\Modules\ModuleItem;

// Set the required context
$course = Course::find(123);
$module = Module::find(456);

ModuleItem::setCourse($course);
ModuleItem::setModule($module);

// Create assignment module item
$assignmentItem = ModuleItem::create([
    'title' => 'Weekly Assignment',
    'type' => 'Assignment',
    'content_id' => 789,
    'position' => 1,
    'completion_requirement' => [
        'type' => 'must_submit'
    ]
]);

// Create external URL item
$externalUrlItem = ModuleItem::create([
    'title' => 'External Resource',
    'type' => 'ExternalUrl',
    'external_url' => 'https://example.com/resource',
    'new_tab' => true
]);
```

#### All Module Item Types
```php
// File item
$fileItem = ModuleItem::create([
    'title' => 'Course Syllabus',
    'type' => 'File',
    'content_id' => 123
]);

// Page item
$pageItem = ModuleItem::create([
    'title' => 'Introduction Page',
    'type' => 'Page',
    'page_url' => 'introduction-to-course'
]);

// Discussion item
$discussionItem = ModuleItem::create([
    'title' => 'Weekly Discussion',
    'type' => 'Discussion',
    'content_id' => 456
]);

// Quiz item
$quizItem = ModuleItem::create([
    'title' => 'Chapter Quiz',
    'type' => 'Quiz',
    'content_id' => 101,
    'completion_requirement' => [
        'type' => 'min_score',
        'min_score' => 80
    ]
]);

// SubHeader for organization
$subheaderItem = ModuleItem::create([
    'title' => 'Week 2: Advanced Topics',
    'type' => 'SubHeader'
]);

// External Tool with iframe
$externalToolItem = ModuleItem::create([
    'title' => 'Interactive Learning Tool',
    'type' => 'ExternalTool',
    'external_url' => 'https://tool.example.com',
    'new_tab' => false,
    'iframe' => [
        'width' => 800,
        'height' => 600
    ]
]);
```

#### Canvas-Specific Operations
```php
// Student progress tracking
$item = ModuleItem::find(123);

// Mark as read (fulfills must_view requirement)
$item->markAsRead();

// Mark as manually done
$item->markAsDone();

// Remove manual completion
$item->markAsNotDone();
```

### Advanced ModuleItem Features

#### Completion Requirements
```php
// Different completion requirement types
$requirements = [
    // Must view the item
    ['type' => 'must_view'],
    
    // Must contribute (assignments, discussions, pages)
    ['type' => 'must_contribute'],
    
    // Must submit (assignments, quizzes)
    ['type' => 'must_submit'],
    
    // Must achieve minimum score
    ['type' => 'min_score', 'min_score' => 75],
    
    // Must manually mark as done
    ['type' => 'must_mark_done']
];

// Create item with specific requirement
$item = ModuleItem::create([
    'title' => 'Required Reading',
    'type' => 'Page',
    'page_url' => 'required-reading',
    'completion_requirement' => $requirements[0] // must_view
]);
```

#### Complex Operations with Validation
```php
// Recommended: Using arrays directly
$item = ModuleItem::create([
    'title' => 'Complex Assignment',
    'type' => 'Assignment',
    'content_id' => 999,
    'position' => 5,
    'indent' => 1,
    'completion_requirement' => [
        'type' => 'min_score',
        'min_score' => 85
    ]
]);

// Update module item
ModuleItem::update($item->getId(), [
    'title' => 'Updated Assignment Title',
    'position' => 3
]);

// Optional: Using DTOs for explicit validation
use CanvasLMS\Dto\Modules\CreateModuleItemDTO;
use CanvasLMS\Dto\Modules\UpdateModuleItemDTO;

$createDto = new CreateModuleItemDTO([
    'title' => 'Complex Assignment',
    'type' => 'Assignment',
    'content_id' => 999,
    'position' => 5,
    'indent' => 1,
    'completion_requirement' => [
        'type' => 'min_score',
        'min_score' => 85
    ]
]);
$item = ModuleItem::create($createDto);

$updateDto = new UpdateModuleItemDTO([
    'title' => 'Updated Assignment Title',
    'position' => 3
]);
ModuleItem::update($item->getId(), $updateDto);
```

#### Error Handling for ModuleItems
```php
use CanvasLMS\Exceptions\CanvasApiException;

try {
    // Attempt to create item with invalid URL
    $item = ModuleItem::create([
        'title' => 'Bad External URL',
        'type' => 'ExternalUrl',
        'external_url' => 'not-a-valid-url'
    ]);
    
} catch (\InvalidArgumentException $e) {
    echo "Validation Error: " . $e->getMessage();
    
} catch (CanvasApiException $e) {
    echo "Canvas API Error: " . $e->getMessage();
    echo "Status Code: " . $e->getStatusCode();
    
} catch (\Exception $e) {
    echo "General Error: " . $e->getMessage();
}
```

#### Multi-Context ModuleItem Management
```php
// Managing items across multiple courses/modules
class ModuleItemManager
{
    public function createItemsAcrossModules(array $moduleContexts, array $itemData): array
    {
        $createdItems = [];
        
        foreach ($moduleContexts as $context) {
            // Set context for each module
            ModuleItem::setCourse($context['course']);
            ModuleItem::setModule($context['module']);
            
            try {
                $item = ModuleItem::create($itemData);
                $createdItems[] = [
                    'course_id' => $context['course']->getId(),
                    'module_id' => $context['module']->getId(),
                    'item' => $item,
                    'success' => true
                ];
            } catch (\Exception $e) {
                $createdItems[] = [
                    'course_id' => $context['course']->getId(),
                    'module_id' => $context['module']->getId(),
                    'error' => $e->getMessage(),
                    'success' => false
                ];
            }
        }
        
        return $createdItems;
    }
}

// Usage
$manager = new ModuleItemManager();

$contexts = [
    ['course' => Course::find(123), 'module' => Module::find(456)],
    ['course' => Course::find(124), 'module' => Module::find(457)]
];

$results = $manager->createItemsAcrossModules($contexts, [
    'title' => 'Shared Assignment',
    'type' => 'Assignment',
    'content_id' => 999
]);
```

## Module Relock and Prerequisites

### Relocking Module Progressions

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Modules\Module;

// Set course context
$course = Course::find(123);
Module::setCourse($course);

// Find a module that has prerequisites
$module = Module::find(456);

// Relock the module - resets progressions to default locked state
$success = $module->relock();

if ($success) {
    echo "Module progressions have been reset";
    echo "State: " . $module->getState(); // Will show 'locked' for students
}
```

### Managing Module Prerequisites

```php
// Create a module with prerequisites
$advancedModule = Module::create([
    'name' => 'Advanced Topics',
    'position' => 5,
    'prerequisiteModuleIds' => [1, 2], // Must complete modules 1 and 2 first
    'requireSequentialProgress' => true,
    'requirementType' => 'all' // Must complete all requirements
]);

// Update prerequisites for existing module
$module = Module::find(456);
$module->setPrerequisiteModuleIds([1, 2, 3]);
$module->save();

// Note: Prerequisites must have lower position values
// The SDK validates this automatically
```

### Module Completion Requirements

```php
// Create module with specific completion requirements
$module = Module::create([
    'name' => 'Week 1: Introduction',
    'position' => 1,
    'requireSequentialProgress' => true,
    'requirementType' => 'all', // 'all' or 'one'
    'publishFinalGrade' => true // Publish grade to SIS on completion
]);

// Add items with completion requirements
$readingItem = $module->createModuleItem([
    'title' => 'Required Reading',
    'type' => 'Page',
    'page_url' => 'week-1-reading',
    'completion_requirement' => [
        'type' => 'must_view'
    ]
]);

$quizItem = $module->createModuleItem([
    'title' => 'Week 1 Quiz',
    'type' => 'Quiz',
    'content_id' => 789,
    'completion_requirement' => [
        'type' => 'min_score',
        'min_score' => 80
    ]
]);
```

### Module Publishing Control

```php
// Control module visibility
$module = Module::find(456);

// Publish module (make visible to students)
$module->setPublished(true);
$module->save();

// Unpublish module (hide from students)
$module->setPublished(false);
$module->save();

// Create unpublished module (draft)
$draftModule = Module::create([
    'name' => 'Future Content (Draft)',
    'position' => 10,
    'published' => false // Hidden from students
]);
```

### Complex Module Progression Example

```php
class ModuleProgressionManager
{
    public function setupCourseModules(int $courseId): void
    {
        $course = Course::find($courseId);
        Module::setCourse($course);
        
        // Module 1: Basics (no prerequisites)
        $basicsModule = Module::create([
            'name' => 'Module 1: Basics',
            'position' => 1,
            'requireSequentialProgress' => true,
            'published' => true
        ]);
        
        // Module 2: Intermediate (requires Module 1)
        $intermediateModule = Module::create([
            'name' => 'Module 2: Intermediate',
            'position' => 2,
            'prerequisiteModuleIds' => [$basicsModule->getId()],
            'requireSequentialProgress' => true,
            'published' => true
        ]);
        
        // Module 3: Advanced (requires Modules 1 and 2)
        $advancedModule = Module::create([
            'name' => 'Module 3: Advanced',
            'position' => 3,
            'prerequisiteModuleIds' => [
                $basicsModule->getId(),
                $intermediateModule->getId()
            ],
            'requirementType' => 'all',
            'requireSequentialProgress' => true,
            'published' => true
        ]);
        
        // Module 4: Final Project (requires all previous, publishes grade)
        $finalModule = Module::create([
            'name' => 'Module 4: Final Project',
            'position' => 4,
            'prerequisiteModuleIds' => [
                $basicsModule->getId(),
                $intermediateModule->getId(),
                $advancedModule->getId()
            ],
            'requirementType' => 'all',
            'publishFinalGrade' => true,
            'published' => false // Will publish when ready
        ]);
    }
    
    public function checkStudentProgress(int $courseId, int $studentId): array
    {
        $course = Course::find($courseId);
        Module::setCourse($course);
        
        // Get all modules with student progress
        $modules = Module::fetchAll([
            'student_id' => $studentId,
            'include' => ['items']
        ]);
        
        $progress = [];
        foreach ($modules as $module) {
            $progress[] = [
                'module_name' => $module->getName(),
                'state' => $module->getState(), // locked, unlocked, started, completed
                'completed_at' => $module->getCompletedAt(),
                'prerequisites' => $module->getPrerequisiteModuleIds(),
                'items_count' => $module->getItemsCount()
            ];
        }
        
        return $progress;
    }
}
```

## Enrollment Relationships Usage Examples

The Enrollment API provides explicit relationship methods to access related Course and User objects, avoiding conflicts with Canvas API data structure. This enables clean, intuitive access to related entities.

### Basic Enrollment Relationships

#### Setting Up Enrollment Context
```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Enrollments\Enrollment;
use CanvasLMS\Api\Users\User;

// Set course context (required for enrollment operations)
$course = Course::find(123);
Enrollment::setCourse($course);
```

#### Accessing Related Objects
```php
// Find an enrollment and access related objects
$enrollment = Enrollment::find(456);

// Access related user using explicit method
$user = $enrollment->user(); // Returns User object or null
echo $user->getName();
echo $user->getEmail();

// Access related course using explicit method  
$course = $enrollment->course(); // Returns Course object or null
echo $course->getName();
echo $course->getCourseCode();
```

#### Working with Collections
```php
// Get enrollments from course perspective
$course = Course::find(123);
$enrollments = $course->enrollments(); // Method alias

foreach ($enrollments as $enrollment) {
    $user = $enrollment->user();
    echo sprintf(
        "%s (%s): %s - %s\n",
        $user->getName(),
        $enrollment->getTypeName(),
        $enrollment->getStateName(),
        $enrollment->getCurrentGrade() ?? 'No grade'
    );
}

// Get enrollments from user perspective
$user = User::find(456);
$userEnrollments = $user->enrollments();

foreach ($userEnrollments as $enrollment) {
    $course = $enrollment->course();
    echo sprintf(
        "Enrolled in %s as %s\n",
        $course->getName(),
        $enrollment->getTypeName()
    );
}
```

### Advanced Enrollment Relationship Features

#### Filtering and Type Checking
```php
// Get all enrollments and filter by type
$allEnrollments = Enrollment::fetchAll();

// Filter students only
$students = array_filter($allEnrollments, fn($e) => $e->isStudent());

// Filter by enrollment state
$activeEnrollments = array_filter($allEnrollments, fn($e) => $e->isActive());

// Get teaching staff (teachers and TAs)
$teachingStaff = array_filter($allEnrollments, function($enrollment) {
    return $enrollment->isTeacher() || $enrollment->isTa();
});

foreach ($teachingStaff as $staff) {
    $user = $staff->user();
    echo sprintf(
        "%s - %s (%s)\n",
        $user->getName(),
        $staff->getTypeName(),
        $staff->getRole()
    );
}
```

#### Working with Embedded User Data
```php
// When Canvas API includes user data, use it efficiently
$enrollments = Enrollment::fetchAll(['include' => ['user']]);

foreach ($enrollments as $enrollment) {
    // This uses embedded data from API response (no additional API call)
    $user = $enrollment->user();
    
    echo sprintf(
        "Student: %s, Score: %s%%\n",
        $user->getName(),
        $enrollment->getCurrentScore()
    );
}
```

#### Error Handling for Relationships
```php
use CanvasLMS\Exceptions\CanvasApiException;

try {
    $enrollment = Enrollment::find(456);
    
    // Safely access relationships with error handling
    $user = $enrollment->user();
    if ($user) {
        echo "User: " . $user->getName();
    } else {
        echo "No user associated with enrollment";
    }
    
    $course = $enrollment->course();
    if ($course) {
        echo "Course: " . $course->getName();
    }
    
} catch (CanvasApiException $e) {
    // Handle specific relationship loading errors
    $context = $e->getErrors();
    if (isset($context['enrollment_id'])) {
        echo "Failed to load relationship for enrollment: " . $context['enrollment_id'];
        echo "Original error: " . $context['original_error'];
    }
}
```

### Enrollment Management with Relationships

#### Creating Enrollments with Validation
```php
// Recommended: Using arrays directly
$newEnrollment = Enrollment::create([
    'userId' => 789,
    'type' => Enrollment::TYPE_STUDENT,
    'enrollmentState' => Enrollment::STATE_ACTIVE,
    'courseSectionId' => 101,
    'notify' => true
]);

// Optional: Using DTOs for explicit validation
use CanvasLMS\Dto\Enrollments\CreateEnrollmentDTO;

$enrollmentData = new CreateEnrollmentDTO([
    'userId' => 789,
    'type' => Enrollment::TYPE_STUDENT,
    'enrollmentState' => Enrollment::STATE_ACTIVE,
    'courseSectionId' => 101,
    'notify' => true
]);
$newEnrollment = Enrollment::create($enrollmentData);

// Access related objects
$enrolledUser = $newEnrollment->user();
$enrolledCourse = $newEnrollment->course();

echo sprintf(
    "Successfully enrolled %s in %s as %s\n",
    $enrolledUser->getName(),
    $enrolledCourse->getName(),
    $newEnrollment->getTypeName()
);
```

#### Bulk Operations with Relationships
```php
// Bulk enrollment operations
class EnrollmentManager
{
    public function enrollStudentsInCourse(int $courseId, array $userIds): array
    {
        $course = Course::find($courseId);
        Enrollment::setCourse($course);
        
        $results = [];
        
        foreach ($userIds as $userId) {
            try {
                $enrollment = Enrollment::create([
                    'user_id' => $userId,
                    'type' => Enrollment::TYPE_STUDENT,
                    'enrollment_state' => Enrollment::STATE_ACTIVE
                ]);
                
                $user = $enrollment->user();
                $results[] = [
                    'success' => true,
                    'user_name' => $user->getName(),
                    'enrollment_id' => $enrollment->getId()
                ];
                
            } catch (\Exception $e) {
                $results[] = [
                    'success' => false,
                    'user_id' => $userId,
                    'error' => $e->getMessage()
                ];
            }
        }
        
        return $results;
    }
    
    public function getEnrollmentSummary(int $courseId): array
    {
        $course = Course::find($courseId);
        Enrollment::setCourse($course);
        
        $enrollments = Enrollment::fetchAll(['include' => ['user']]);
        
        $summary = [
            'total' => count($enrollments),
            'by_type' => [],
            'by_state' => [],
            'students' => []
        ];
        
        foreach ($enrollments as $enrollment) {
            // Count by type
            $type = $enrollment->getType();
            $summary['by_type'][$type] = ($summary['by_type'][$type] ?? 0) + 1;
            
            // Count by state
            $state = $enrollment->getEnrollmentState();
            $summary['by_state'][$state] = ($summary['by_state'][$state] ?? 0) + 1;
            
            // Collect student details
            if ($enrollment->isStudent()) {
                $user = $enrollment->user();
                $summary['students'][] = [
                    'name' => $user->getName(),
                    'email' => $user->getEmail(),
                    'current_grade' => $enrollment->getCurrentGrade(),
                    'current_score' => $enrollment->getCurrentScore()
                ];
            }
        }
        
        return $summary;
    }
}

// Usage
$manager = new EnrollmentManager();

// Enroll multiple students
$enrollmentResults = $manager->enrollStudentsInCourse(123, [456, 789, 101]);
foreach ($enrollmentResults as $result) {
    if ($result['success']) {
        echo "✓ Enrolled: " . $result['user_name'];
    } else {
        echo "✗ Failed to enroll user {$result['user_id']}: {$result['error']}";
    }
}

// Get course enrollment summary
$summary = $manager->getEnrollmentSummary(123);
echo "Total enrollments: " . $summary['total'];
echo "Students: " . ($summary['by_type'][Enrollment::TYPE_STUDENT] ?? 0);
echo "Teachers: " . ($summary['by_type'][Enrollment::TYPE_TEACHER] ?? 0);
```

#### Grade Book Integration
```php
// Working with enrollment grades and relationships
function generateGradeReport(int $courseId): array
{
    $course = Course::find($courseId);
    Enrollment::setCourse($course);
    
    // Get active student enrollments
    $studentEnrollments = Enrollment::fetchAll([
        'type[]' => ['StudentEnrollment'],
        'state[]' => ['active'],
        'include' => ['user']
    ]);
    
    $gradeReport = [];
    
    foreach ($studentEnrollments as $enrollment) {
        $user = $enrollment->user();
        
        $gradeReport[] = [
            'student_id' => $user->getId(),
            'student_name' => $user->getName(),
            'student_email' => $user->getEmail(),
            'current_score' => $enrollment->getCurrentScore(),
            'current_grade' => $enrollment->getCurrentGrade(),
            'final_score' => $enrollment->getFinalScore(),
            'final_grade' => $enrollment->getFinalGrade(),
            'last_activity' => $enrollment->getLastActivityAt()?->format('Y-m-d H:i:s'),
            'total_activity_time' => $enrollment->getTotalActivityTime()
        ];
    }
    
    // Sort by score (highest first)
    usort($gradeReport, function($a, $b) {
        return ($b['current_score'] ?? 0) <=> ($a['current_score'] ?? 0);
    });
    
    return $gradeReport;
}

// Generate and display grade report
$report = generateGradeReport(123);
foreach ($report as $student) {
    echo sprintf(
        "%s (%s): %s%% (%s)\n",
        $student['student_name'],
        $student['student_email'],
        $student['current_score'] ?? 'No score',
        $student['current_grade'] ?? 'No grade'
    );
}
```

#### Section-Based Enrollment Management
```php
// Managing enrollments by course section
function manageEnrollmentsBySection(int $courseId): array
{
    $course = Course::find($courseId);
    Enrollment::setCourse($course);
    
    // Get all enrollments with section information
    $enrollments = Enrollment::fetchAll(['include' => ['user']]);
    
    $sectionData = [];
    
    foreach ($enrollments as $enrollment) {
        $sectionId = $enrollment->getSectionId();
        
        if (!isset($sectionData[$sectionId])) {
            $sectionData[$sectionId] = [
                'section_id' => $sectionId,
                'enrollments' => [],
                'student_count' => 0,
                'teacher_count' => 0
            ];
        }
        
        $user = $enrollment->user();
        $sectionData[$sectionId]['enrollments'][] = [
            'user' => $user,
            'enrollment' => $enrollment,
            'type' => $enrollment->getTypeName(),
            'state' => $enrollment->getStateName()
        ];
        
        // Count by type
        if ($enrollment->isStudent()) {
            $sectionData[$sectionId]['student_count']++;
        } elseif ($enrollment->isTeacher()) {
            $sectionData[$sectionId]['teacher_count']++;
        }
    }
    
    return $sectionData;
}

// Usage
$sectionData = manageEnrollmentsBySection(123);
foreach ($sectionData as $section) {
    echo "Section {$section['section_id']}: ";
    echo "{$section['student_count']} students, {$section['teacher_count']} teachers\n";
}
```

## Module Assignment Overrides Usage Examples

Module Assignment Overrides allow applying modules to specific students or sections within a course. When active overrides exist on a module, only students who have an applicable override can access the module and are assigned its items.

### Basic Module Override Operations

#### Listing Module Overrides
```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Modules\Module;

// Set the required context
$course = Course::find(123);
Module::setCourse($course);

// Get a specific module
$module = Module::find(456);

// List all assignment overrides for the module
$overrides = $module->listOverrides();

foreach ($overrides as $override) {
    echo "Override: " . $override->getTitle() . "\n";
    
    // Check what type of override it is
    if ($override->getCourseSection()) {
        echo "  Section: " . $override->getCourseSection()['name'] . "\n";
    } elseif ($override->getStudents()) {
        echo "  Students: " . count($override->getStudents()) . " students\n";
    } elseif ($override->getGroup()) {
        echo "  Group: " . $override->getGroup()['name'] . "\n";
    }
}
```

#### Bulk Updating Module Overrides
```php
// Recommended: Using arrays directly
$module->bulkUpdateOverrides([
    ['course_section_id' => 123, 'title' => 'Section A Students'],
    ['student_ids' => [456, 789, 101], 'title' => 'Special Group'],
    ['group_id' => 321, 'title' => 'Advanced Students']
]);

// Optional: Using DTOs for structured building
use CanvasLMS\Dto\Modules\BulkUpdateModuleAssignmentOverridesDTO;

$dto = new BulkUpdateModuleAssignmentOverridesDTO();
$dto->addSectionOverride(123, null, 'Section A Students');
$dto->addStudentOverride([456, 789, 101], null, 'Special Group');
$dto->addGroupOverride(321, null, 'Advanced Students');
$module->bulkUpdateOverrides($dto);
```

### Advanced Module Override Features

#### Managing Section-Specific Access
```php
// Restrict module to specific sections only
$module->bulkUpdateOverrides([
    [
        'course_section_id' => 101,
        'title' => 'Morning Section'
    ],
    [
        'course_section_id' => 102,
        'title' => 'Evening Section'
    ]
]);

// Now only students in sections 101 and 102 can access this module
```

#### Creating Individual Student Overrides
```php
// Grant module access to specific students
$specialStudents = [123, 456, 789]; // Student IDs

$module->bulkUpdateOverrides([
    [
        'student_ids' => $specialStudents,
        'title' => 'Extended Access Students'
    ]
]);
```

#### Updating Existing Overrides
```php
// First, get existing overrides
$existingOverrides = $module->listOverrides();

// Find the override to update
$overrideToUpdate = null;
foreach ($existingOverrides as $override) {
    if ($override->getTitle() === 'Special Students') {
        $overrideToUpdate = $override;
        break;
    }
}

// Update with new student list
if ($overrideToUpdate) {
    $module->bulkUpdateOverrides([
        [
            'id' => $overrideToUpdate->getId(), // Include ID to update
            'student_ids' => [456, 789, 101, 202], // New student list
            'title' => 'Updated Special Students'
        ]
    ]);
}
```

#### Clearing All Module Overrides
```php
// Recommended: Using empty array
$module->bulkUpdateOverrides([]);

// Optional: Using DTO method
use CanvasLMS\Dto\Modules\BulkUpdateModuleAssignmentOverridesDTO;

$dto = new BulkUpdateModuleAssignmentOverridesDTO();
$dto->clearOverrides();
$module->bulkUpdateOverrides($dto);
```

### Module Override Management Patterns

#### Differentiated Learning Paths
```php
class DifferentiatedLearningManager
{
    public function setupLearningPaths(int $courseId): void
    {
        $course = Course::find($courseId);
        Module::setCourse($course);
        
        // Get all modules
        $modules = Module::fetchAll();
        
        // Setup beginner path
        $beginnerModules = array_filter($modules, fn($m) => 
            str_contains($m->getName(), 'Beginner'));
        
        foreach ($beginnerModules as $module) {
            $module->bulkUpdateOverrides([
                [
                    'course_section_id' => 201, // Beginner section
                    'title' => 'Beginner Track Students'
                ]
            ]);
        }
        
        // Setup advanced path
        $advancedModules = array_filter($modules, fn($m) => 
            str_contains($m->getName(), 'Advanced'));
        
        foreach ($advancedModules as $module) {
            $module->bulkUpdateOverrides([
                [
                    'course_section_id' => 202, // Advanced section
                    'title' => 'Advanced Track Students'
                ]
            ]);
        }
    }
}
```

#### Special Accommodations
```php
// Grant extended access to students with accommodations
class AccommodationManager
{
    public function grantExtendedAccess(
        int $courseId, 
        array $studentIds, 
        array $moduleIds
    ): void {
        $course = Course::find($courseId);
        Module::setCourse($course);
        
        foreach ($moduleIds as $moduleId) {
            $module = Module::find($moduleId);
            
            // Get existing overrides
            $existingOverrides = $module->listOverrides();
            
            // Build new override list preserving existing ones
            $newOverrides = [];
            
            // Keep existing overrides
            foreach ($existingOverrides as $override) {
                if ($override->getCourseSection()) {
                    $newOverrides[] = [
                        'id' => $override->getId(),
                        'course_section_id' => $override->getCourseSection()['id']
                    ];
                } elseif ($override->getStudents()) {
                    $newOverrides[] = [
                        'id' => $override->getId(),
                        'student_ids' => array_column($override->getStudents(), 'id'),
                        'title' => $override->getTitle()
                    ];
                }
            }
            
            // Add accommodation override
            $newOverrides[] = [
                'student_ids' => $studentIds,
                'title' => 'Extended Access - Accommodations'
            ];
            
            $module->bulkUpdateOverrides($newOverrides);
        }
    }
}
```

#### Module Release Schedule
```php
// Control module access based on performance
class ProgressBasedReleaseManager
{
    public function updateModuleAccess(
        int $courseId,
        int $moduleId,
        array $qualifiedStudentIds
    ): void {
        $course = Course::find($courseId);
        Module::setCourse($course);
        
        $module = Module::find($moduleId);
        
        // Only qualified students can access the next module
        $module->bulkUpdateOverrides([
            [
                'student_ids' => $qualifiedStudentIds,
                'title' => 'Qualified for Next Module'
            ]
        ]);
    }
    
    public function checkAndReleaseModules(int $courseId): void
    {
        $course = Course::find($courseId);
        Module::setCourse($course);
        
        $modules = Module::fetchAll();
        
        foreach ($modules as $module) {
            // Skip if no prerequisites
            if (empty($module->getPrerequisiteModuleIds())) {
                continue;
            }
            
            // Get students who completed prerequisites
            $qualifiedStudents = $this->getQualifiedStudents(
                $courseId, 
                $module->getPrerequisiteModuleIds()
            );
            
            // Update module access
            if (!empty($qualifiedStudents)) {
                $this->updateModuleAccess(
                    $courseId,
                    $module->getId(),
                    $qualifiedStudents
                );
            }
        }
    }
    
    private function getQualifiedStudents(
        int $courseId, 
        array $prerequisiteModuleIds
    ): array {
        // Implementation would check module completion status
        // This is a placeholder
        return [];
    }
}
```

#### Group Project Module Management
```php
// Manage module access for group projects
class GroupProjectModuleManager
{
    public function setupGroupModules(
        int $courseId,
        array $groupAssignments
    ): void {
        $course = Course::find($courseId);
        Module::setCourse($course);
        
        foreach ($groupAssignments as $assignment) {
            $module = Module::find($assignment['module_id']);
            
            // Each group gets their own module variant
            $overrides = [];
            foreach ($assignment['groups'] as $group) {
                $overrides[] = [
                    'student_ids' => $group['student_ids'],
                    'title' => "Group {$group['name']} - Project Module"
                ];
            }
            
            $module->bulkUpdateOverrides($overrides);
        }
    }
}

// Usage
$manager = new GroupProjectModuleManager();
$manager->setupGroupModules(123, [
    [
        'module_id' => 456,
        'groups' => [
            ['name' => 'Alpha', 'student_ids' => [1, 2, 3]],
            ['name' => 'Beta', 'student_ids' => [4, 5, 6]],
            ['name' => 'Gamma', 'student_ids' => [7, 8, 9]]
        ]
    ]
]);
```

## QuizSubmission Usage Examples

QuizSubmission API manages quiz attempts and submissions in Canvas. It requires both Course and Quiz context for operation.

### Basic QuizSubmission Operations

#### Setting Context and Starting Submissions
```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Quizzes\Quiz;
use CanvasLMS\Api\Quizzes\QuizSubmission;

// Set the required context
$course = Course::find(123);
$quiz = Quiz::find(456);

QuizSubmission::setCourse($course);
QuizSubmission::setQuiz($quiz);

// Start a new quiz submission
$submission = QuizSubmission::start([
    'access_code' => 'quiz-password-123'
]);

// Get current user's submission
$userSubmission = QuizSubmission::getCurrentUserSubmission();

// Find specific submission
$submission = QuizSubmission::find(789);
```

#### Managing Quiz Attempts
```php
// List all submissions for the quiz
$allSubmissions = QuizSubmission::fetchAll();

// Get submissions with additional data
$detailedSubmissions = QuizSubmission::fetchAll([
    'include' => ['user', 'quiz', 'submission_history']
]);

// Get submissions for specific user
$userSubmissions = QuizSubmission::fetchAll([
    'user_id' => 123
]);

// Complete a quiz submission
$completedSubmission = QuizSubmission::complete(789, [
    'validation_token' => 'abc123def456',
    'access_code' => 'quiz-password-123'
]);
```

#### Submission Workflow
```php
// Typical quiz submission workflow
$course = Course::find(123);
$quiz = Quiz::find(456);

QuizSubmission::setCourse($course);
QuizSubmission::setQuiz($quiz);

// 1. Start the submission
$submission = QuizSubmission::start([
    'access_code' => 'required-password'
]);

// 2. Answer questions (handled by Quiz Questions API)
// Questions would be answered here via separate API calls

// 3. Complete the submission
$completedSubmission = QuizSubmission::complete($submission->getId(), [
    'validation_token' => $submission->getValidationToken(),
    'access_code' => 'required-password'
]);

// 4. Check final score
echo "Final Score: " . $completedSubmission->getScore();
echo "Kept Score: " . $completedSubmission->getKeptScore();
```

### Advanced QuizSubmission Features

#### Manual Scoring and Grading
```php
// Recommended: Using arrays directly
$gradedSubmission = QuizSubmission::update(789, [
    'fudge_points' => 2.5,
    'quiz_submissions' => [
        [
            'attempt' => 1,
            'fudge_points' => 2.5
        ]
    ]
]);

// Optional: Using DTOs for explicit validation
use CanvasLMS\Dto\Quizzes\UpdateQuizSubmissionDTO;

$updateDto = new UpdateQuizSubmissionDTO([
    'fudge_points' => 2.5,
    'quiz_submissions' => [
        [
            'attempt' => 1,
            'fudge_points' => 2.5
        ]
    ]
]);
$gradedSubmission = QuizSubmission::update(789, $updateDto);

// Update multiple submissions at once
$bulkUpdate = QuizSubmission::update(789, [
    'quiz_submissions' => [
        ['attempt' => 1, 'fudge_points' => 2.0],
        ['attempt' => 2, 'fudge_points' => 1.5]
    ]
]);
```

#### Time Extensions and Special Accommodations
```php
// Grant time extension for specific submission
$extendedSubmission = QuizSubmission::update(789, [
    'quiz_submissions' => [
        [
            'attempt' => 1,
            'extra_time' => 30, // Additional 30 minutes
            'extra_attempts' => 1
        ]
    ]
]);

// Handle late submissions
$lateSubmission = QuizSubmission::update(789, [
    'quiz_submissions' => [
        [
            'attempt' => 1,
            'end_at' => '2024-12-31T23:59:59Z', // Extended deadline
            'fudge_points' => -5.0 // Late penalty
        ]
    ]
]);
```

#### Submission Analytics and Reporting
```php
// Get comprehensive submission data
$analyticsSubmissions = QuizSubmission::fetchAll([
    'include' => [
        'user',
        'quiz', 
        'submission_history',
        'submission_comments'
    ]
]);

foreach ($analyticsSubmissions as $submission) {
    echo "User: " . $submission->getUser()->getName();
    echo "Score: " . $submission->getScore() . "/" . $submission->getQuiz()->getPointsPossible();
    echo "Attempts: " . $submission->getAttempt();
    echo "Time Taken: " . $submission->getTimeSpent() . " seconds";
    echo "Started: " . $submission->getStartedAt();
    echo "Finished: " . $submission->getFinishedAt();
}
```

#### Error Handling for Quiz Submissions
```php
use CanvasLMS\Exceptions\CanvasApiException;

try {
    // Attempt to start quiz without proper access
    $submission = QuizSubmission::start([
        'access_code' => 'wrong-password'
    ]);
    
} catch (CanvasApiException $e) {
    if ($e->getStatusCode() === 403) {
        echo "Access denied: Invalid quiz password";
    } elseif ($e->getStatusCode() === 422) {
        echo "Validation error: " . $e->getMessage();
    } else {
        echo "Quiz submission error: " . $e->getMessage();
    }
    
} catch (\Exception $e) {
    echo "General error: " . $e->getMessage();
}
```

#### Multi-Attempt Quiz Management
```php
// Handle multiple attempts for practice quizzes
class QuizAttemptManager
{
    public function manageStudentAttempts(int $courseId, int $quizId, int $userId): array
    {
        $course = Course::find($courseId);
        $quiz = Quiz::find($quizId);
        
        QuizSubmission::setCourse($course);
        QuizSubmission::setQuiz($quiz);
        
        // Get all attempts for the user
        $userSubmissions = QuizSubmission::fetchAll([
            'user_id' => $userId
        ]);
        
        $attempts = [];
        foreach ($userSubmissions as $submission) {
            $attempts[] = [
                'attempt_number' => $submission->getAttempt(),
                'score' => $submission->getScore(),
                'kept_score' => $submission->getKeptScore(),
                'started_at' => $submission->getStartedAt(),
                'finished_at' => $submission->getFinishedAt(),
                'time_spent' => $submission->getTimeSpent(),
                'workflow_state' => $submission->getWorkflowState()
            ];
        }
        
        return [
            'total_attempts' => count($attempts),
            'best_score' => max(array_column($attempts, 'score')),
            'latest_score' => end($attempts)['score'] ?? null,
            'attempts' => $attempts
        ];
    }
}

// Usage
$attemptManager = new QuizAttemptManager();
$studentProgress = $attemptManager->manageStudentAttempts(123, 456, 789);

echo "Student has made {$studentProgress['total_attempts']} attempts";
echo "Best score: {$studentProgress['best_score']}";
```

#### Timed Quiz Handling
```php
// Handle timed quiz submissions with auto-complete
try {
    // Start timed quiz
    $submission = QuizSubmission::start([
        'access_code' => 'timed-quiz-password'
    ]);
    
    // Check time remaining
    $timeLimit = $submission->getQuiz()->getTimeLimit(); // in minutes
    $startTime = new \DateTime($submission->getStartedAt());
    $now = new \DateTime();
    $timeElapsed = $now->getTimestamp() - $startTime->getTimestamp();
    $timeRemaining = ($timeLimit * 60) - $timeElapsed; // in seconds
    
    if ($timeRemaining <= 0) {
        // Auto-submit if time expired
        $autoSubmitted = QuizSubmission::complete($submission->getId(), [
            'validation_token' => $submission->getValidationToken()
        ]);
        echo "Quiz auto-submitted due to time limit";
    } else {
        echo "Time remaining: " . gmdate("H:i:s", $timeRemaining);
    }
    
} catch (CanvasApiException $e) {
    echo "Timed quiz error: " . $e->getMessage();
}
```

## Discussion Topics Usage Examples

Discussion Topics API provides comprehensive support for creating and managing course discussions in Canvas.

### Basic Discussion Topic Operations

#### Creating Discussion Topics
```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\DiscussionTopics\DiscussionTopic;

// Set course context
$course = Course::find(123);
DiscussionTopic::setCourse($course);

// Create a basic discussion
$discussion = DiscussionTopic::create([
    'title' => 'Week 1 Discussion',
    'message' => 'Please discuss the reading materials',
    'discussion_type' => 'threaded',
    'published' => true
]);

// Create with more options
$discussion = DiscussionTopic::create([
    'title' => 'Group Discussion',
    'message' => 'Collaborate with your team',
    'discussion_type' => 'side_comment',
    'require_initial_post' => true,
    'delayed_post_at' => '2024-01-15T09:00:00Z',
    'lock_at' => '2024-01-22T23:59:59Z'
]);
```

#### Managing Discussion Settings
```php
// Find and update a discussion
$discussion = DiscussionTopic::find(456);

// Update properties
$discussion->setTitle('Updated Discussion Title');
$discussion->setRequireInitialPost(true);
$discussion->setAllowRating(true);
$discussion->setOnlyGradersCanRate(true);
$discussion->save();

// Pin important discussions
$discussion->pin();

// Lock discussion to prevent new posts
$discussion->lock();

// Unlock later if needed
$discussion->unlock();

// Unpin when no longer featured
$discussion->unpin();
```

### Graded Discussions

```php
// Create a graded discussion
$gradedDiscussion = DiscussionTopic::create([
    'title' => 'Graded Discussion: Ethics in Technology',
    'message' => 'Discuss the ethical implications of AI',
    'discussion_type' => 'threaded',
    'points_possible' => 50.0,
    'grading_type' => 'points',
    'assignment' => [
        'due_at' => '2024-01-20T23:59:59Z',
        'lock_at' => '2024-01-21T23:59:59Z'
    ]
]);

// Update grading settings
$discussion = DiscussionTopic::find(789);
$discussion->setPointsPossible(100.0);
$discussion->setGradingType('percent');
$discussion->save();
```

### Advanced Discussion Features

#### Podcasts and Attachments
```php
// Create discussion with podcast enabled
$podcastDiscussion = DiscussionTopic::create([
    'title' => 'Audio Discussion',
    'message' => 'Record your thoughts',
    'podcast_enabled' => true,
    'podcast_has_student_posts' => false // Will update when students post
]);

// Discussion with file attachment
$discussionWithFile = DiscussionTopic::create([
    'title' => 'Review the Attached Document',
    'message' => 'Please review and discuss',
    'attachment' => [
        'filename' => 'guidelines.pdf',
        'content_type' => 'application/pdf'
    ]
]);
```

#### Section-Specific Discussions
```php
// Create discussion for specific sections only
$sectionDiscussion = DiscussionTopic::create([
    'title' => 'Section A Discussion',
    'message' => 'For Section A students only',
    'is_section_specific' => true,
    'specific_sections' => ['section_123', 'section_456']
]);
```

#### Anonymous Discussions
```php
// Create anonymous discussion
$anonymousDiscussion = DiscussionTopic::create([
    'title' => 'Anonymous Feedback',
    'message' => 'Share your honest feedback',
    'anonymous_state' => 'full_anonymity' // or 'partial_anonymity'
]);
```

### Discussion Management Patterns

#### Weekly Discussion Generator
```php
class WeeklyDiscussionManager
{
    public function createWeeklyDiscussions(int $courseId, int $numberOfWeeks): array
    {
        $course = Course::find($courseId);
        DiscussionTopic::setCourse($course);
        
        $discussions = [];
        $startDate = new DateTime('next Monday');
        
        for ($week = 1; $week <= $numberOfWeeks; $week++) {
            $postAt = clone $startDate;
            $lockAt = clone $startDate;
            $lockAt->modify('+6 days 23:59:59');
            
            $discussion = DiscussionTopic::create([
                'title' => "Week {$week} Discussion",
                'message' => "Discussion topics for week {$week}",
                'discussion_type' => 'threaded',
                'require_initial_post' => true,
                'delayed_post_at' => $postAt->format('c'),
                'lock_at' => $lockAt->format('c'),
                'points_possible' => 10.0,
                'grading_type' => 'points'
            ]);
            
            $discussions[] = $discussion;
            $startDate->modify('+1 week');
        }
        
        return $discussions;
    }
}
```

#### Discussion Analytics
```php
class DiscussionAnalytics
{
    public function getDiscussionStats(int $courseId): array
    {
        $course = Course::find($courseId);
        DiscussionTopic::setCourse($course);
        
        $allDiscussions = DiscussionTopic::fetchAll();
        
        $stats = [
            'total' => count($allDiscussions),
            'published' => 0,
            'locked' => 0,
            'pinned' => 0,
            'graded' => 0,
            'anonymous' => 0,
            'with_podcasts' => 0
        ];
        
        foreach ($allDiscussions as $discussion) {
            if ($discussion->getPublished()) $stats['published']++;
            if ($discussion->getLocked()) $stats['locked']++;
            if ($discussion->getPinned()) $stats['pinned']++;
            if ($discussion->getAssignmentId()) $stats['graded']++;
            if ($discussion->getAnonymousState()) $stats['anonymous']++;
            if ($discussion->getPodcastEnabled()) $stats['with_podcasts']++;
        }
        
        return $stats;
    }
}
```

## Conversations Usage Examples

The Conversations API handles Canvas's internal messaging system. All conversations are user-scoped - they belong to the authenticated user making the API calls.

### Basic Conversation Operations

```php
use CanvasLMS\Api\Conversations\Conversation;

// List all conversations
$conversations = Conversation::fetchAll();

// Filter by scope
$unread = Conversation::fetchAll(['scope' => 'unread']);
$starred = Conversation::fetchAll(['scope' => 'starred']);

// Get a specific conversation
$conversation = Conversation::find(123);

// Create a new conversation
$conversation = Conversation::create([
    'recipients' => ['user_123', 'user_456'],
    'subject' => 'Project Discussion',
    'body' => 'Let\'s discuss the upcoming project deadline.',
    'group_conversation' => true
]);

// Send to course groups
$announcement = Conversation::create([
    'recipients' => ['course_789_students'],
    'subject' => 'Assignment Reminder',
    'body' => 'Don\'t forget to submit your assignments by Friday!',
    'bulk_message' => true,
    'context_code' => 'course_789'
]);
```

### Managing Conversation State

```php
// Mark as read/unread
$conversation->markAsRead();
$conversation->markAsUnread();

// Star/unstar conversations
$conversation->star();
$conversation->unstar();

// Archive conversation
$conversation->archive();

// Update multiple properties at once
$conversation->workflowState = 'archived';
$conversation->starred = true;
$conversation->save();
```

### Adding Messages and Recipients

```php
// Add a message to existing conversation
$conversation->addMessage([
    'body' => 'Thanks for your response!',
    'attachment_ids' => [123, 124] // Attach files
]);

// Add message with media comment
$conversation->addMessage([
    'body' => 'Please review my video response.',
    'media_comment_id' => 'abc123',
    'media_comment_type' => 'video'
]);

// Add recipients to group conversation
$conversation->addRecipients([
    'recipients' => ['user_999', 'user_1000']
]);

// Remove messages from conversation
$conversation->removeMessages([101, 102, 103]);
```

### Batch Operations

```php
// Update multiple conversations at once
$conversationIds = [1, 2, 3, 4, 5];

// Mark multiple as read
Conversation::batchUpdate($conversationIds, ['event' => 'mark_as_read']);

// Star multiple conversations
Conversation::batchUpdate($conversationIds, ['event' => 'star']);

// Archive multiple conversations
Conversation::batchUpdate($conversationIds, ['event' => 'archive']);

// Mark ALL conversations as read
Conversation::markAllAsRead();

// Get unread count
$unreadCount = Conversation::getUnreadCount();
echo "You have {$unreadCount} unread messages";

// Check for running batch operations
$batches = Conversation::getRunningBatches();
foreach ($batches as $batch) {
    echo "Batch {$batch['id']}: {$batch['progress']}% complete\n";
}
```

### Working with Participants

```php
// Access participant information
$conversation = Conversation::find(123);

foreach ($conversation->participants as $participant) {
    echo "Name: {$participant->name}\n";
    echo "Full Name: {$participant->fullName}\n";
    echo "User ID: {$participant->id}\n";
    echo "Avatar: {$participant->avatarUrl}\n";
}
```

### Advanced Conversation Patterns

```php
class ConversationManager
{
    /**
     * Send announcement to multiple courses
     */
    public function sendCourseAnnouncement(array $courseIds, string $subject, string $body): array
    {
        $results = [];
        
        foreach ($courseIds as $courseId) {
            $conversation = Conversation::create([
                'recipients' => ["course_{$courseId}_students", "course_{$courseId}_teachers"],
                'subject' => $subject,
                'body' => $body,
                'bulk_message' => true,
                'context_code' => "course_{$courseId}"
            ]);
            
            $results[$courseId] = $conversation;
        }
        
        return $results;
    }
    
    /**
     * Clean up old archived conversations
     */
    public function cleanupArchivedConversations(int $daysOld = 90): void
    {
        $archived = Conversation::fetchAll(['scope' => 'archived']);
        $cutoffDate = new DateTime("-{$daysOld} days");
        $toDelete = [];
        
        foreach ($archived as $conversation) {
            $lastMessageDate = new DateTime($conversation->lastMessageAt);
            if ($lastMessageDate < $cutoffDate) {
                $toDelete[] = $conversation->id;
            }
        }
        
        if (!empty($toDelete)) {
            // Delete in batches of 50
            foreach (array_chunk($toDelete, 50) as $batch) {
                Conversation::batchUpdate($batch, ['event' => 'destroy']);
            }
        }
    }
    
    /**
     * Process unread conversations with auto-reply
     */
    public function processUnreadWithAutoReply(): void
    {
        $unread = Conversation::fetchAll(['scope' => 'unread']);
        
        foreach ($unread as $conversation) {
            // Check if it needs auto-reply based on subject
            if (str_contains($conversation->subject, '[Auto-Reply]')) {
                continue; // Skip if already auto-replied
            }
            
            if (str_contains($conversation->subject, 'Out of Office')) {
                $conversation->addMessage([
                    'body' => 'Thank you for your message. I am currently out of office and will respond when I return.'
                ]);
                $conversation->markAsRead();
            }
        }
    }
    
    /**
     * Forward important conversations to another user
     */
    public function forwardImportantConversations(string $toUserId): void
    {
        $starred = Conversation::fetchAll(['scope' => 'starred']);
        
        foreach ($starred as $conversation) {
            // Create a new conversation with the forwarded content
            Conversation::create([
                'recipients' => [$toUserId],
                'subject' => "FW: {$conversation->subject}",
                'body' => "Forwarded conversation:\n\n{$conversation->lastMessage}",
                'forwarded_message_ids' => [$conversation->id]
            ]);
        }
    }
}
```

### Conversation with File Attachments

```php
use CanvasLMS\Api\Files\File;

// Upload file first
$file = File::upload([
    'file_path' => '/path/to/document.pdf',
    'name' => 'Project Proposal.pdf'
]);

// Create conversation with attachment
$conversation = Conversation::create([
    'recipients' => ['user_123'],
    'subject' => 'Project Proposal',
    'body' => 'Please review the attached proposal.',
    'attachment_ids' => [$file->id]
]);

// Add message with multiple attachments
$conversation->addMessage([
    'body' => 'Here are the additional documents.',
    'attachment_ids' => [$file1->id, $file2->id, $file3->id]
]);
```

#### Batch Discussion Operations
```php
class BatchDiscussionManager
{
    public function lockOldDiscussions(int $courseId, int $daysOld): int
    {
        $course = Course::find($courseId);
        DiscussionTopic::setCourse($course);
        
        $discussions = DiscussionTopic::fetchAll();
        $cutoffDate = new DateTime("-{$daysOld} days");
        $lockedCount = 0;
        
        foreach ($discussions as $discussion) {
            $createdAt = new DateTime($discussion->getCreatedAt());
            
            if ($createdAt < $cutoffDate && !$discussion->getLocked()) {
                $discussion->lock();
                $lockedCount++;
            }
        }
        
        return $lockedCount;
    }
    
    public function pinImportantDiscussions(int $courseId, array $keywords): array
    {
        $course = Course::find($courseId);
        DiscussionTopic::setCourse($course);
        
        $discussions = DiscussionTopic::fetchAll();
        $pinnedDiscussions = [];
        
        foreach ($discussions as $discussion) {
            foreach ($keywords as $keyword) {
                if (stripos($discussion->getTitle(), $keyword) !== false) {
                    $discussion->pin();
                    $pinnedDiscussions[] = $discussion;
                    break;
                }
            }
        }
        
        return $pinnedDiscussions;
    }
}
```

## Multi-Context Resources and Account-as-Default

Canvas LMS Kit uses the **Account-as-Default** convention for resources that exist in multiple contexts. This provides consistency and clarity when working with Canvas resources.

### Understanding the Pattern

```php
// Direct API calls use Account context (Config::getAccountId())
$resource = ResourceClass::fetchAll();

// Context-specific access via instance methods
$course = Course::find(123);
$resource = $course->getResources();
```

### Quick Reference

| Resource | Direct API (Account) | Course Context | Group Context | User Context |
|----------|---------------------|----------------|---------------|--------------|
| Groups | `Group::fetchAll()` | `$course->getGroups()` | N/A | `$user->groups()` |
| Content Migrations | `ContentMigration::fetchAll()` | `$course->contentMigrations()` | `$group->contentMigrations()` | `$user->contentMigrations()` |
| Rubrics | `Rubric::fetchAll()` | `$course->getRubrics()` | N/A | N/A |
| External Tools | `ExternalTool::fetchAll()` | `$course->getExternalTools()` | N/A | N/A |
| Calendar Events | `CalendarEvent::fetchAll()` | `$course->getCalendarEvents()` | N/A | `$user->getCalendarEvents()` |
| Files | `File::fetchAll()` | `$course->getFiles()` | `$group->getFiles()` | `$user->getFiles()` |

### Example: Working with Groups

```php
use CanvasLMS\Api\Groups\Group;
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Users\User;
use CanvasLMS\Config;

// Configure your account
Config::setAccountId(1);

// Account context - gets all groups in the account
$accountGroups = Group::fetchAll();
echo "Total groups in account: " . count($accountGroups);

// Course context - gets groups in a specific course
$course = Course::find(123);
$courseGroups = $course->getGroups();
echo "Groups in course: " . count($courseGroups);

// User context - gets groups for a specific user
$user = User::find(456);
$userGroups = $user->groups();
echo "User's groups: " . count($userGroups);

// Self pattern for current user
$currentUser = User::self();
$myGroups = $currentUser->groups();
echo "My groups: " . count($myGroups);
```

## Navigation
- [← Back to Home](Home)

## Groups API Usage Examples

The Groups API provides comprehensive support for student collaboration, group projects, and team-based learning in Canvas.

### Basic Group Operations

#### Creating and Managing Groups
```php
use CanvasLMS\Api\Groups\Group;
use CanvasLMS\Api\GroupCategories\GroupCategory;

// Create a group in your account
$group = Group::create([
    'name' => 'Project Team Alpha',
    'description' => 'Working on the final project',
    'is_public' => false,
    'join_level' => 'invitation_only',
    'storage_quota_mb' => 100
]);

// Update group settings
$group->setName('Team Alpha - Updated');
$group->setJoinLevel('parent_context_request');
$group->save();

// Find a group
$group = Group::find(123);
echo "Group: " . $group->getName();
echo "Members: " . $group->getMembersCount();
```

#### Group Membership Management
```php
use CanvasLMS\Api\Groups\GroupMembership;

// Add a member to the group
$membership = $group->createMembership([
    'user_id' => 456,
    'workflow_state' => 'accepted'
]);

// List group members
$members = $group->members();
foreach ($members as $member) {
    echo $member->getName() . " (" . $member->getEmail() . ")
";
}

// Invite users by email
$group->invite(['student1@example.com', 'student2@example.com']);

// Remove a member
$group->removeUser(456);
```

### Group Categories

```php
// Create a group category for organizing groups
$category = GroupCategory::create([
    'name' => 'Project Groups',
    'self_signup' => 'enabled',
    'group_limit' => 5,
    'auto_leader' => 'first'
]);

// Assign unassigned students to groups
$progressUrl = $category->assignUnassignedMembers();

// Get groups in category
$groups = $category->groups();
foreach ($groups as $group) {
    echo $group->getName() . ": " . $group->getMembersCount() . " members
";
}
```

### Advanced Group Features

#### Group Activity and Permissions
```php
// Get group activity stream
$activities = $group->activityStream();
foreach ($activities as $activity) {
    echo $activity['title'] . " - " . $activity['created_at'] . "
";
}

// Check permissions
$permissions = $group->permissions(['create_discussion_topic', 'create_announcement']);
if ($permissions['create_discussion_topic']) {
    echo "User can create discussions in this group";
}
```

## Content Migrations Usage Examples

Content Migrations API enables importing and exporting course content, supporting various formats including Common Cartridge, QTI packages, and course copying.

### Basic Content Migration

#### Course Copying
```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\ContentMigrations\ContentMigration;

// Copy entire course
$targetCourse = Course::find(456);
$migration = $targetCourse->copyContentFrom(123);

// Copy with exclusions
$migration = $targetCourse->copyContentFrom(123, [
    'except' => ['announcements', 'calendar_events']
]);

// Selective copy
$migration = $targetCourse->selectiveCopyFrom(123, [
    'assignments' => [1, 2, 3],
    'quizzes' => ['quiz-1', 'quiz-2'],
    'modules' => [10, 11],
    'discussion_topics' => [5, 6]
]);
```

#### File Imports
```php
// Import Common Cartridge
$migration = $course->importCommonCartridge('/path/to/course.imscc', [
    'adjust_dates' => [
        'enabled' => true,
        'operation' => 'shift_dates'
    ]
]);

// Import ZIP file
$migration = $course->importZipFile('/path/to/content.zip');

// Groups and Users can also import content
$group = Group::find(789);
$migration = $group->importCommonCartridge('/path/to/group-content.imscc');
```

### Date Shifting

```php
// Copy course with date adjustment
$migration = $course->copyWithDateShift(123, '2024-01-01', '2025-01-01', [
    'shift_dates' => true,
    'old_start_date' => '2024-01-01',
    'new_start_date' => '2025-01-01',
    'old_end_date' => '2024-05-31',
    'new_end_date' => '2025-05-31'
]);
```

### Migration Progress Tracking

```php
// Track migration progress
while (\!$migration->isCompleted()) {
    $progress = $migration->getProgress();
    echo sprintf(
        "Migration %s: %d%% complete
",
        $progress->workflow_state,
        $progress->completion ?? 0
    );
    
    if ($migration->isFailed()) {
        echo "Migration failed: " . $migration->getWorkflowState();
        break;
    }
    
    sleep(5);
    $migration->refresh();
}
```

### Handling Migration Issues

```php
use CanvasLMS\Api\ContentMigrations\MigrationIssue;

// Get migration issues
$issues = $migration->migrationIssues();

foreach ($issues as $issue) {
    echo "Issue: " . $issue->getDescription() . "
";
    echo "Type: " . $issue->getIssueType() . "
";
    echo "Severity: " . $issue->getWorkflowState() . "
";
    
    if ($issue->getWorkflowState() === 'active' && $issue->getFixIssueHtmlUrl()) {
        // Resolve the issue
        $issue->resolve();
    }
}
```

### Advanced Migration Features

#### Selective Import with Settings
```php
// Complex migration with detailed settings
$migration = ContentMigration::create('courses', 456, [
    'migration_type' => 'course_copy_importer',
    'settings' => [
        'source_course_id' => 123,
        'import_quizzes' => true,
        'import_assignments' => true,
        'import_announcements' => false,
        'import_calendar_events' => false,
        'shift_dates' => true,
        'old_start_date' => '2024-01-01',
        'new_start_date' => '2025-01-01'
    ],
    'selective_import' => true,
    'select' => [
        'assignments' => [1, 2, 3],
        'quizzes' => [4, 5, 6]
    ]
]);
```

#### Migration Manager Pattern
```php
class MigrationManager
{
    public function duplicateCourseForNewTerm(
        int $sourceCourseId,
        string $newCourseName,
        DateTime $newStartDate
    ): Course {
        // Create new course
        $newCourse = Course::create([
            'name' => $newCourseName,
            'course_code' => $this->generateCourseCode($newCourseName),
            'start_at' => $newStartDate->format('c')
        ]);
        
        // Calculate date shift
        $sourceCourse = Course::find($sourceCourseId);
        $oldStartDate = new DateTime($sourceCourse->getStartAt());
        
        // Copy with date shifting
        $migration = $newCourse->copyWithDateShift(
            $sourceCourseId,
            $oldStartDate->format('Y-m-d'),
            $newStartDate->format('Y-m-d')
        );
        
        // Wait for completion
        $migration->waitForCompletion([
            'timeout' => 3600, // 1 hour
            'interval' => 10   // Check every 10 seconds
        ]);
        
        // Handle any issues
        $this->handleMigrationIssues($migration);
        
        return $newCourse;
    }
    
    private function handleMigrationIssues(ContentMigration $migration): void
    {
        $issues = $migration->migrationIssues();
        
        foreach ($issues as $issue) {
            if ($issue->canBeResolved()) {
                $issue->resolve();
            } else {
                // Log unresolvable issues
                error_log("Migration issue: " . $issue->getDescription());
            }
        }
    }
}
```

## User Self Pattern Usage Examples

The User API now supports Canvas's "self" pattern for endpoints that allow users to access their own data without knowing their user ID.

### Using User::self()

```php
use CanvasLMS\Api\Users\User;

// Get current user instance
$currentUser = User::self();

// These methods support the 'self' pattern
$profile = $currentUser->getProfile();
$activityStream = $currentUser->getActivityStream();
$todoItems = $currentUser->getTodo();
$upcomingEvents = $currentUser->getUpcomingEvents();
$groups = $currentUser->groups();

// Display current user's activity
foreach ($activityStream as $activity) {
    echo $activity['title'] . " - " . $activity['created_at'] . "
";
}

// Get todo items
foreach ($todoItems as $todo) {
    echo "Due: " . $todo['assignment']['name'] . " by " . $todo['assignment']['due_at'] . "
";
}
```

### Self Pattern Limitations

```php
// Methods that DON'T support 'self' require a numeric ID
$currentUser = User::self();

// These will throw exceptions:
try {
    $enrollments = $currentUser->enrollments(); // Requires numeric ID
} catch (CanvasApiException $e) {
    echo "Error: User ID is required for enrollments";
}

// To use these methods, fetch the actual user first:
$profile = $currentUser->getProfile();
$userId = $profile['id'];

// Now fetch the full user object
$user = User::find($userId);
$enrollments = $user->enrollments(); // Works\!
$courses = $user->courses();         // Works\!
```

## Logging System Examples

The Canvas LMS Kit includes comprehensive logging capabilities introduced in v1.3.0. Here are practical examples of implementing and using the logging system.

### Basic Logger Setup

#### Monolog Integration (Recommended)

```php
use Monolog\Logger;
use Monolog\Handler\StreamHandler;
use Monolog\Handler\RotatingFileHandler;
use Monolog\Formatter\JsonFormatter;
use CanvasLMS\Config;

// Create a Monolog logger
$logger = new Logger('canvas-lms-kit');

// Add file handler with JSON formatting
$fileHandler = new StreamHandler('logs/canvas-api.log', Logger::INFO);
$fileHandler->setFormatter(new JsonFormatter());
$logger->pushHandler($fileHandler);

// Add rotating file handler for production
$rotatingHandler = new RotatingFileHandler('logs/canvas-api.log', 7, Logger::INFO);
$logger->pushHandler($rotatingHandler);

// Configure Canvas SDK
Config::setLogger($logger);

// Now all API operations are automatically logged
$course = Course::find(123); // This operation will be logged
```

#### Laravel Integration

```php
use Illuminate\Support\Facades\Log;
use CanvasLMS\Config;

// Use Laravel's default logger
Config::setLogger(Log::getFacadeRoot());

// Or use a specific channel
Config::setLogger(Log::channel('canvas'));

// Example: Course operations with Laravel logging
$course = Course::create([
    'name' => 'Laravel Integration Course',
    'course_code' => 'LARAVEL101'
]);
// This will appear in your Laravel logs
```

#### Symfony Integration

```php
use Symfony\Component\HttpKernel\Log\Logger;
use CanvasLMS\Config;

// In a Symfony service
class CanvasService
{
    public function __construct(LoggerInterface $logger)
    {
        Config::setLogger($logger);
    }
    
    public function createCourse(array $data): Course
    {
        // This operation will be logged via Symfony's logger
        return Course::create($data);
    }
}
```

### Production Logging Setup

```php
use Monolog\Logger;
use Monolog\Handler\RotatingFileHandler;
use Monolog\Handler\SlackWebhookHandler;
use Monolog\Handler\NewRelicHandler;
use Monolog\Formatter\JsonFormatter;
use Monolog\Processor\IntrospectionProcessor;
use Monolog\Processor\WebProcessor;

// Create production logger with multiple handlers
$logger = new Logger('canvas-production');

// Rotating file handler
$fileHandler = new RotatingFileHandler('logs/canvas-api.log', 30, Logger::INFO);
$fileHandler->setFormatter(new JsonFormatter());
$logger->pushHandler($fileHandler);

// Slack notifications for errors
$slackHandler = new SlackWebhookHandler(
    'https://hooks.slack.com/your-webhook-url',
    '#alerts',
    'Canvas-Bot',
    Logger::ERROR
);
$logger->pushHandler($slackHandler);

// NewRelic integration
$logger->pushHandler(new NewRelicHandler(Logger::WARNING));

// Add context processors
$logger->pushProcessor(new IntrospectionProcessor());
$logger->pushProcessor(new WebProcessor());

Config::setLogger($logger);

// Configure enhanced middleware logging
Config::setMiddleware([
    'logging' => [
        'log_errors' => true,
        'log_timing' => true,
        'log_level' => 'info',
        'performance_thresholds' => [
            'fast' => 1000,     // < 1 second
            'moderate' => 5000, // 1-5 seconds
            'slow' => 5000      // > 5 seconds
        ]
    ]
]);
```

### Multi-Tenant Logging

```php
use Monolog\Logger;
use Monolog\Handler\StreamHandler;
use CanvasLMS\Config;

// Production tenant
Config::setContext('production');
$prodLogger = new Logger('canvas-production');
$prodLogger->pushHandler(new StreamHandler('logs/production-canvas.log', Logger::INFO));
Config::setLogger($prodLogger);

// Staging tenant
Config::setContext('staging');
$stagingLogger = new Logger('canvas-staging');
$stagingLogger->pushHandler(new StreamHandler('logs/staging-canvas.log', Logger::DEBUG));
Config::setLogger($stagingLogger);

// Switch between contexts
Config::setContext('production');
$course = Course::find(123); // Logged to production-canvas.log

Config::setContext('staging');
$course = Course::find(123); // Logged to staging-canvas.log
```

### Automatic Activity Logging Examples

All API operations are automatically logged with comprehensive context:

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Assignments\Assignment;
use CanvasLMS\Api\GradebookHistory\GradebookHistory;

// Course operations
$course = Course::find(123);
// Logs: "Canvas API operation completed" with course_id, duration, status

$newCourse = Course::create([
    'name' => 'Advanced PHP',
    'course_code' => 'PHP301'
]);
// Logs: Creation details with course data and performance metrics

// Assignment operations
$assignment = Assignment::create([
    'course_id' => $course->getId(),
    'name' => 'Final Project',
    'points_possible' => 100
]);
// Logs: Assignment creation with course context

// Gradebook History operations (New in v1.3.0)
$gradebookHistory = new GradebookHistory();
$gradebookHistory->setCourse($course);

$gradeChanges = $gradebookHistory->fetchFeed();
// Logs: Grade history access with compliance context

$dayHistory = $gradebookHistory->fetchDay('2023-12-15');
// Logs: Specific day grade history with audit trail information
```

### Performance Monitoring Examples

```php
// Operations are automatically categorized by performance:

// Fast operation (< 1 second) - INFO level
$course = Course::find(123);

// Moderate operation (1-5 seconds) - INFO level with performance note
$courses = Course::fetchAll(['per_page' => 100]);

// Slow operation (> 5 seconds) - WARNING level
$allCourses = Course::all(); // Large dataset

// The logs will contain:
// Fast: {"level":"info","message":"Canvas API operation completed","context":{"duration_ms":245}}
// Slow: {"level":"warning","message":"Slow Canvas API operation detected","context":{"duration_ms":7500}}
```

### OAuth Logging Examples

```php
use CanvasLMS\Auth\OAuth;

// OAuth operations have specialized logging with security features
$tokens = OAuth::exchangeCode('authorization_code', 'client_id', 'client_secret');
// Logs: OAuth token exchange with sanitized tokens

$refreshedTokens = OAuth::refreshToken('refresh_token');
// Logs: Token refresh with performance metrics

// Failed OAuth operations
try {
    $tokens = OAuth::refreshToken('invalid_token');
} catch (Exception $e) {
    // Automatically logged with error context and security information
}
```

### File Upload Progress Logging

```php
use CanvasLMS\Api\Files\File;

// File uploads show detailed progress through all 3 steps
$file = File::upload('/path/to/large-document.pdf', [
    'name' => 'Course Syllabus',
    'parent_folder_id' => 123
]);

// Generates logs for each step:
// Step 1: Upload token request
// Step 2: File upload to S3/storage
// Step 3: Upload confirmation
// Each step includes timing and file metadata
```

### Pagination Logging Examples

```php
use CanvasLMS\Api\Courses\Course;

// Paginated operations are logged with metrics
$paginatedCourses = Course::paginate(['per_page' => 50]);
// Logs: Page size, total pages, current page, duration

// Auto-fetching all pages shows progress
$allCourses = Course::all();
// Logs: Progress updates as pages are fetched
// "Auto-pagination started", "Progress: 50%", "Auto-pagination completed"
```

### Error Handling with Logging

```php
use CanvasLMS\Exceptions\CanvasApiException;
use CanvasLMS\Api\Courses\Course;

try {
    $course = Course::find(99999); // Non-existent course
} catch (CanvasApiException $e) {
    // Error is automatically logged with:
    // - Operation details
    // - Error message and code
    // - Request duration
    // - Context information
    
    // You can add additional context if needed
    $logger = Config::getLogger();
    $logger->error('Course lookup failed in user workflow', [
        'user_id' => $currentUser->getId(),
        'requested_course_id' => 99999,
        'workflow' => 'course_enrollment'
    ]);
}
```

### Custom Activity Logging

For custom operations, you can use the ActivityLoggingTrait:

```php
use CanvasLMS\Traits\ActivityLoggingTrait;

class CustomCanvasService
{
    use ActivityLoggingTrait;
    
    public function syncCoursesFromExternalSystem(): array
    {
        $startTime = microtime(true);
        
        try {
            // Your custom logic here
            $courses = $this->fetchExternalCourses();
            $createdCourses = [];
            
            foreach ($courses as $courseData) {
                $course = Course::create($courseData);
                $createdCourses[] = $course;
            }
            
            $duration = (microtime(true) - $startTime) * 1000;
            
            // Log successful operation
            $this->logActivity('sync_courses', 'success', [
                'courses_synced' => count($createdCourses),
                'duration_ms' => $duration,
                'source' => 'external_system'
            ]);
            
            return $createdCourses;
            
        } catch (Exception $e) {
            $duration = (microtime(true) - $startTime) * 1000;
            
            // Log failed operation
            $this->logActivity('sync_courses', 'error', [
                'error' => $e->getMessage(),
                'duration_ms' => $duration,
                'source' => 'external_system'
            ]);
            
            throw $e;
        }
    }
}
```

### Log Analysis Examples

With structured JSON logging, you can easily analyze your Canvas API usage:

```bash
# Find slow operations
cat logs/canvas-api.log | jq 'select(.context.duration_ms > 5000)'

# Track OAuth operations
cat logs/canvas-api.log | jq 'select(.context.operation | contains("oauth"))'

# Monitor error rates
cat logs/canvas-api.log | jq 'select(.level == "error")' | wc -l

# Find operations by specific course
cat logs/canvas-api.log | jq 'select(.context.course_id == 123)'

# Performance summary
cat logs/canvas-api.log | jq '.context.duration_ms' | awk '{sum+=$1; count++} END {print "Average:", sum/count "ms"}'
```

### Testing with Logging

```php
use Monolog\Logger;
use Monolog\Handler\TestHandler;
use CanvasLMS\Config;

class CourseServiceTest extends TestCase
{
    private TestHandler $testHandler;
    
    protected function setUp(): void
    {
        // Create test logger
        $logger = new Logger('test');
        $this->testHandler = new TestHandler();
        $logger->pushHandler($this->testHandler);
        
        Config::setLogger($logger);
    }
    
    public function testCourseCreationLogging(): void
    {
        $course = Course::create([
            'name' => 'Test Course',
            'course_code' => 'TEST101'
        ]);
        
        // Assert logs were created
        $this->assertTrue($this->testHandler->hasInfoThatContains('Canvas API operation completed'));
        $this->assertTrue($this->testHandler->hasInfoThatMatches('/operation.*create/'));
        
        // Check log context
        $records = $this->testHandler->getRecords();
        $lastRecord = end($records);
        
        $this->assertEquals('success', $lastRecord['context']['status']);
        $this->assertEquals('Course', $lastRecord['context']['class']);
        $this->assertArrayHasKey('duration_ms', $lastRecord['context']);
    }
}
```

### Security and Compliance Logging

```php
use CanvasLMS\Api\GradebookHistory\GradebookHistory;
use CanvasLMS\Api\Users\User;

// Grade change audit logging (new in v1.3.0)
$gradebook = new GradebookHistory();
$gradebook->setCourse($course);

// This operation is logged for compliance
$gradeChanges = $gradebook->fetchFeed([
    'start_time' => '2023-12-01T00:00:00Z',
    'end_time' => '2023-12-31T23:59:59Z'
]);

// Logs include:
// - User accessing grade history
// - Date range queried
// - Number of records returned
// - Compliance context

// User data access logging
$user = User::self();
$profile = $user->getProfile(); // Logged with privacy context

// Sensitive operations are automatically logged with enhanced security context
```

For more detailed logging configuration and advanced features, see the [Logging System Guide](Logging-System-Guide).

## Raw URL Support Examples

The Canvas facade class enables direct API calls to arbitrary Canvas URLs. This is useful for pagination, custom endpoints, webhooks, and file downloads.

### Basic Raw URL Usage

#### Following Pagination URLs

```php
use CanvasLMS\Canvas;
use CanvasLMS\Api\Courses\Course;

// Get first page with pagination info
$result = Course::paginate(['per_page' => 10]);
$courses = $result->getData();

// Follow pagination using raw URLs
while ($nextUrl = $result->getNextUrl()) {
    // Use Canvas facade to follow the URL
    $nextPageData = Canvas::get($nextUrl);
    
    // Process the courses
    foreach ($nextPageData as $course) {
        echo "Course: {$course['name']}\n";
    }
    
    // Note: For continuous pagination, you'd need to parse Link headers
    // or use the PaginatedResponse class with the raw response
}
```

#### Calling Custom Endpoints

```php
use CanvasLMS\Canvas;

// Institution-specific analytics endpoint
$analytics = Canvas::get('/api/v1/courses/123/custom_analytics', [
    'query' => [
        'start_date' => '2024-01-01',
        'end_date' => '2024-12-31',
        'metrics' => ['engagement', 'submissions']
    ]
]);

// Beta/experimental features (hypothetical example)
$betaResponse = Canvas::post('/api/v1/beta/new_feature', [
    'course_id' => 456,
    'feature_settings' => ['enabled' => true]
]);

// Custom LTI tool endpoints
$ltiData = Canvas::get('/api/v1/external_tools/789/custom_data');
```

### File Operations with Raw URLs

#### Downloading Files

```php
use CanvasLMS\Canvas;
use CanvasLMS\Api\Files\File;

// Get file metadata through SDK
$file = File::find(123);

// Download the actual file content using raw URL
$fileContent = Canvas::get($file->url);

// Save to disk
file_put_contents("downloads/{$file->filename}", $fileContent);

// For large files, use streaming
$largeFile = File::find(456);
$handle = fopen("downloads/{$largeFile->filename}", 'w');

Canvas::get($largeFile->url, [
    'sink' => $handle  // Guzzle option for streaming
]);

fclose($handle);
```

#### Batch File Downloads

```php
use CanvasLMS\Canvas;
use CanvasLMS\Api\Courses\Course;

$course = Course::find(123);
$files = $course->files();

// Download all course files
foreach ($files as $file) {
    try {
        $content = Canvas::get($file->url);
        $path = "course_files/{$course->id}/{$file->filename}";
        
        // Create directory if needed
        $dir = dirname($path);
        if (!is_dir($dir)) {
            mkdir($dir, 0777, true);
        }
        
        file_put_contents($path, $content);
        echo "Downloaded: {$file->filename}\n";
    } catch (\Exception $e) {
        echo "Failed to download {$file->filename}: {$e->getMessage()}\n";
    }
}
```

### Webhook Processing

#### Handling Canvas Webhooks

```php
use CanvasLMS\Canvas;

// In your webhook endpoint controller
class CanvasWebhookController {
    public function handle(Request $request) {
        $payload = json_decode($request->getContent(), true);
        
        // Canvas sends resource URLs in webhooks
        if (isset($payload['body']['resource_url'])) {
            $resourceUrl = $payload['body']['resource_url'];
            
            // Fetch the full resource data
            $resource = Canvas::get($resourceUrl);
            
            // Process based on event type
            switch ($payload['body']['event_type']) {
                case 'submission_created':
                    $this->processNewSubmission($resource);
                    break;
                case 'grade_change':
                    $this->processGradeChange($resource);
                    break;
                case 'enrollment_created':
                    $this->processNewEnrollment($resource);
                    break;
            }
        }
        
        return response()->json(['status' => 'ok']);
    }
    
    private function processNewSubmission($submission) {
        // Get additional data if needed
        $user = Canvas::get("/api/v1/users/{$submission['user_id']}");
        $assignment = Canvas::get("/api/v1/courses/{$submission['course_id']}/assignments/{$submission['assignment_id']}");
        
        // Your processing logic here
        $this->notifyInstructor($submission, $user, $assignment);
    }
}
```

### Advanced Raw URL Patterns

#### Batch Operations with Error Handling

```php
use CanvasLMS\Canvas;
use CanvasLMS\Exceptions\CanvasApiException;

class BatchProcessor {
    private $failures = [];
    
    public function processBatch(array $urls) {
        $results = [];
        
        foreach ($urls as $url) {
            try {
                $data = Canvas::get($url);
                $results[$url] = $data;
            } catch (CanvasApiException $e) {
                // Log failure but continue
                $this->failures[$url] = [
                    'error' => $e->getMessage(),
                    'code' => $e->getCode()
                ];
            }
        }
        
        return $results;
    }
    
    public function getFailures() {
        return $this->failures;
    }
}

// Usage
$processor = new BatchProcessor();
$urls = [
    '/api/v1/courses/123',
    '/api/v1/courses/456',
    '/api/v1/users/789',
    '/api/v1/accounts/1'
];

$results = $processor->processBatch($urls);

if ($failures = $processor->getFailures()) {
    foreach ($failures as $url => $error) {
        echo "Failed: $url - {$error['error']}\n";
    }
}
```

#### Custom Response Processing

```php
use CanvasLMS\Canvas;

class CanvasReportGenerator {
    public function generateCourseReport($courseId) {
        // Get various data points using raw URLs
        $courseData = Canvas::get("/api/v1/courses/$courseId");
        $enrollments = Canvas::get("/api/v1/courses/$courseId/enrollments", [
            'query' => ['per_page' => 100]
        ]);
        $assignments = Canvas::get("/api/v1/courses/$courseId/assignments");
        $analytics = Canvas::get("/api/v1/courses/$courseId/analytics/student_summaries");
        
        // Custom endpoint that returns CSV
        $gradebookCsv = Canvas::get("/api/v1/courses/$courseId/gradebook_export");
        
        // Process non-JSON response
        if (is_string($gradebookCsv)) {
            $gradebookData = $this->parseCsv($gradebookCsv);
        }
        
        return [
            'course' => $courseData,
            'total_students' => count(array_filter($enrollments, fn($e) => $e['type'] === 'StudentEnrollment')),
            'total_assignments' => count($assignments),
            'analytics' => $analytics,
            'gradebook' => $gradebookData ?? []
        ];
    }
    
    private function parseCsv($csvContent) {
        $lines = explode("\n", $csvContent);
        $header = str_getcsv(array_shift($lines));
        
        $data = [];
        foreach ($lines as $line) {
            if (trim($line)) {
                $data[] = array_combine($header, str_getcsv($line));
            }
        }
        
        return $data;
    }
}
```

#### Working with Different Response Types

```php
use CanvasLMS\Canvas;

// JSON response (auto-decoded)
$jsonData = Canvas::get('/api/v1/courses');
// $jsonData is an array

// HTML response (returned as string)
$htmlContent = Canvas::get('/courses/123/pages/syllabus.html');
// $htmlContent is a string containing HTML

// Binary response (file download)
$pdfContent = Canvas::get('/files/456/download');
// $pdfContent is binary data

// CSV response
$csvExport = Canvas::get('/api/v1/courses/123/students/submissions.csv', [
    'query' => ['include' => ['total_scores']]
]);
// $csvExport is a string containing CSV data

// Detect response type
$response = Canvas::get($unknownUrl);

if (is_array($response)) {
    // JSON response
    processJsonData($response);
} elseif (is_string($response)) {
    // Check if it's CSV, HTML, or other text
    if (str_starts_with($response, '<!DOCTYPE') || str_starts_with($response, '<html')) {
        processHtml($response);
    } elseif (strpos($response, ',') !== false && strpos($response, "\n") !== false) {
        processCsv($response);
    } else {
        processBinary($response);
    }
}
```

### Integration with Existing SDK

#### Combining SDK Methods with Raw URLs

```php
use CanvasLMS\Canvas;
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Assignments\Assignment;

// Use SDK for structured operations
$course = Course::find(123);
$assignments = $course->assignments();

// Use raw URLs for custom operations
foreach ($assignments as $assignment) {
    // Custom analytics endpoint not in SDK
    $analytics = Canvas::get("/api/v1/courses/{$course->id}/assignments/{$assignment->id}/analytics");
    
    // Custom submission export
    $exportUrl = "/api/v1/courses/{$course->id}/assignments/{$assignment->id}/submissions/export";
    $exportData = Canvas::post($exportUrl, [
        'format' => 'csv',
        'include_rubric_assessment' => true
    ]);
    
    // Store analytics
    $assignment->custom_analytics = $analytics;
}
```

#### Migration Helper

```php
use CanvasLMS\Canvas;
use CanvasLMS\Config;

class LegacyMigration {
    private $oldClient;
    
    public function __construct($oldClient) {
        $this->oldClient = $oldClient;
    }
    
    /**
     * Migrate from old HTTP client to Canvas facade
     */
    public function migrateApiCall($endpoint, $method = 'GET', $data = null) {
        // Old way
        $oldResponse = $this->oldClient->request($method, $endpoint, [
            'headers' => ['Authorization' => 'Bearer ' . $this->getApiKey()],
            'json' => $data
        ]);
        $oldResult = json_decode($oldResponse->getBody(), true);
        
        // New way with Canvas facade
        Config::setApiKey($this->getApiKey());
        
        switch (strtoupper($method)) {
            case 'GET':
                $newResult = Canvas::get($endpoint);
                break;
            case 'POST':
                $newResult = Canvas::post($endpoint, $data);
                break;
            case 'PUT':
                $newResult = Canvas::put($endpoint, $data);
                break;
            case 'DELETE':
                $newResult = Canvas::delete($endpoint);
                break;
            default:
                $newResult = Canvas::request($endpoint, $method, ['json' => $data]);
        }
        
        // Compare results
        assert($oldResult === $newResult, 'Migration validation failed');
        
        return $newResult;
    }
}
```

For more details on raw URL support, see the [Raw URL Support Guide](Raw-URL-Support-Guide).

## Masquerading (Act As User) Examples

Canvas LMS Kit v1.4.0+ supports masquerading, allowing administrators to perform operations on behalf of other users.

### Basic Masquerading

```php
use CanvasLMS\Config;
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Assignments\Assignment;

class StudentSupportService {
    /**
     * Help a student troubleshoot submission issues
     */
    public function debugSubmissionIssue(int $studentId, int $assignmentId): array {
        // Enable masquerading to see what the student sees
        Config::asUser($studentId);
        
        try {
            $assignment = Assignment::find($assignmentId);
            
            // Check various aspects from the student's perspective
            $report = [
                'student_id' => $studentId,
                'assignment' => [
                    'id' => $assignment->id,
                    'name' => $assignment->name,
                    'visible' => !$assignment->isLocked(),
                    'due_date' => $assignment->dueAt,
                    'submission_types' => $assignment->submissionTypes
                ],
                'submission' => null,
                'can_submit' => false
            ];
            
            // Get the student's submission
            $submission = $assignment->getSubmission($studentId);
            if ($submission) {
                $report['submission'] = [
                    'status' => $submission->workflowState,
                    'submitted_at' => $submission->submittedAt,
                    'late' => $submission->late,
                    'missing' => $submission->missing,
                    'grade' => $submission->grade
                ];
                $report['can_submit'] = !$submission->isLocked();
            }
            
            return $report;
        } finally {
            // Always stop masquerading when done
            Config::stopMasquerading();
        }
    }
}
```

### Permission Testing Across Roles

```php
use CanvasLMS\Config;
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Canvas;

class PermissionAuditor {
    private array $testUsers = [
        'admin' => 1,
        'teacher' => 2,
        'ta' => 3,
        'student' => 4,
        'observer' => 5
    ];
    
    /**
     * Test what each role can see in a course
     */
    public function auditCoursePermissions(int $courseId): array {
        $results = [];
        
        foreach ($this->testUsers as $role => $userId) {
            Config::asUser($userId);
            
            $results[$role] = [
                'user_id' => $userId,
                'can_access' => $this->canAccessCourse($courseId),
                'visible_tabs' => $this->getVisibleTabs($courseId),
                'can_view_grades' => $this->canViewGrades($courseId),
                'can_submit' => $this->canSubmitAssignments($courseId),
                'can_edit' => $this->canEditContent($courseId)
            ];
        }
        
        Config::stopMasquerading();
        return $results;
    }
    
    private function canAccessCourse(int $courseId): bool {
        try {
            Course::find($courseId);
            return true;
        } catch (\Exception $e) {
            return false;
        }
    }
    
    private function getVisibleTabs(int $courseId): array {
        try {
            $course = Course::find($courseId);
            return array_map(fn($tab) => $tab->id, $course->tabs());
        } catch (\Exception $e) {
            return [];
        }
    }
    
    private function canViewGrades(int $courseId): bool {
        try {
            Canvas::get("/api/v1/courses/{$courseId}/gradebook");
            return true;
        } catch (\Exception $e) {
            return false;
        }
    }
    
    private function canSubmitAssignments(int $courseId): bool {
        try {
            $course = Course::find($courseId);
            $assignments = $course->assignments();
            return !empty($assignments);
        } catch (\Exception $e) {
            return false;
        }
    }
    
    private function canEditContent(int $courseId): bool {
        try {
            // Try to access edit endpoint
            Canvas::get("/api/v1/courses/{$courseId}/pages");
            return true;
        } catch (\Exception $e) {
            return false;
        }
    }
}
```

### Batch Operations with Masquerading

```php
use CanvasLMS\Config;
use CanvasLMS\Api\Enrollments\Enrollment;
use CanvasLMS\Api\Users\User;
use CanvasLMS\Canvas;

class BatchEnrollmentProcessor {
    /**
     * Enroll multiple students and configure their preferences
     */
    public function enrollStudentsWithPreferences(
        array $studentIds, 
        int $courseId,
        array $preferences = []
    ): array {
        $results = [];
        
        foreach ($studentIds as $studentId) {
            $results[$studentId] = $this->enrollSingleStudent(
                $studentId, 
                $courseId, 
                $preferences
            );
        }
        
        return $results;
    }
    
    private function enrollSingleStudent(
        int $studentId, 
        int $courseId, 
        array $preferences
    ): array {
        try {
            // First create the enrollment as admin
            $enrollment = Enrollment::create([
                'user_id' => $studentId,
                'course_id' => $courseId,
                'type' => 'StudentEnrollment',
                'enrollment_state' => 'active'
            ]);
            
            // Now masquerade as the student to set their preferences
            Config::asUser($studentId);
            
            // Set notification preferences
            if (isset($preferences['notifications'])) {
                $this->setNotificationPreferences(
                    $courseId, 
                    $preferences['notifications']
                );
            }
            
            // Set dashboard card preferences
            if (isset($preferences['dashboard_position'])) {
                Canvas::put('/api/v1/users/self/dashboard_positions', [
                    "dashboard_positions[course_{$courseId}]" => 
                        $preferences['dashboard_position']
                ]);
            }
            
            // Mark course as favorite
            if ($preferences['favorite'] ?? false) {
                Canvas::post("/api/v1/users/self/favorites/courses/{$courseId}");
            }
            
            Config::stopMasquerading();
            
            return [
                'success' => true,
                'enrollment_id' => $enrollment->id,
                'preferences_set' => true
            ];
            
        } catch (\Exception $e) {
            Config::stopMasquerading();
            
            return [
                'success' => false,
                'error' => $e->getMessage()
            ];
        }
    }
    
    private function setNotificationPreferences(
        int $courseId, 
        array $notifications
    ): void {
        foreach ($notifications as $notificationType => $frequency) {
            Canvas::put(
                "/api/v1/users/self/communication_channels/email/notification_preferences",
                [
                    "notification_preferences[{$notificationType}][frequency]" => $frequency,
                    "notification_preferences[{$notificationType}][course_{$courseId}]" => true
                ]
            );
        }
    }
}
```

### Combined Masquerading and Raw URL Support

```php
use CanvasLMS\Config;
use CanvasLMS\Canvas;
use CanvasLMS\Api\Courses\Course;

class AdvancedAnalytics {
    /**
     * Get analytics data for a student using custom endpoints
     */
    public function getStudentAnalytics(int $studentId, int $courseId): array {
        Config::asUser($studentId);
        
        try {
            // Standard API calls with masquerading
            $course = Course::find($courseId);
            
            // Raw URL calls for custom/beta endpoints
            $pageViews = Canvas::get('/api/v1/users/self/page_views', [
                'query' => [
                    'start_time' => date('c', strtotime('-30 days')),
                    'end_time' => date('c'),
                    'per_page' => 100
                ]
            ]);
            
            // Access analytics endpoints
            $participations = Canvas::get(
                "/api/v1/courses/{$courseId}/analytics/users/{$studentId}/activity"
            );
            
            // Custom institutional endpoints
            $customMetrics = Canvas::get(
                "/api/v1/custom/student_success/metrics", 
                [
                    'query' => [
                        'student_id' => $studentId,
                        'course_id' => $courseId
                    ]
                ]
            );
            
            return [
                'student_id' => $studentId,
                'course' => [
                    'id' => $course->id,
                    'name' => $course->name
                ],
                'page_views' => $pageViews,
                'participations' => $participations,
                'custom_metrics' => $customMetrics,
                'generated_at' => date('c')
            ];
            
        } finally {
            Config::stopMasquerading();
        }
    }
    
    /**
     * Compare analytics between multiple users
     */
    public function compareUserAnalytics(array $userIds, int $courseId): array {
        $analytics = [];
        
        foreach ($userIds as $userId) {
            Config::asUser($userId);
            
            // Get analytics for each user
            $analytics[$userId] = Canvas::get(
                "/api/v1/courses/{$courseId}/analytics/users/{$userId}/assignments"
            );
            
            Config::stopMasquerading();
        }
        
        return $this->processComparison($analytics);
    }
    
    private function processComparison(array $analytics): array {
        // Process and compare the analytics data
        $comparison = [
            'user_count' => count($analytics),
            'statistics' => [],
            'rankings' => []
        ];
        
        // Calculate statistics...
        
        return $comparison;
    }
}
```

### Multi-Tenant Masquerading

```php
use CanvasLMS\Config;
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Users\User;

class MultiTenantSupport {
    private array $instances = [
        'production' => [
            'url' => 'https://canvas.school.edu',
            'key' => 'prod-api-key'
        ],
        'training' => [
            'url' => 'https://training.school.edu',
            'key' => 'training-api-key'
        ]
    ];
    
    /**
     * Sync student view across multiple Canvas instances
     */
    public function syncStudentView(int $studentId, int $courseId): array {
        $results = [];
        
        foreach ($this->instances as $instance => $config) {
            // Configure context
            Config::setContext($instance);
            Config::setBaseUrl($config['url']);
            Config::setApiKey($config['key']);
            
            // Masquerade as student in this context
            Config::asUser($studentId, $instance);
            
            try {
                $course = Course::find($courseId);
                $results[$instance] = [
                    'accessible' => true,
                    'course_name' => $course->name,
                    'enrollment_state' => $this->getEnrollmentState($course, $studentId),
                    'visible_modules' => count($course->modules()),
                    'available_assignments' => count($course->assignments())
                ];
            } catch (\Exception $e) {
                $results[$instance] = [
                    'accessible' => false,
                    'error' => $e->getMessage()
                ];
            }
            
            // Stop masquerading for this context
            Config::stopMasquerading($instance);
        }
        
        // Reset to default context
        Config::setContext('default');
        
        return $results;
    }
    
    private function getEnrollmentState($course, $studentId): ?string {
        try {
            $enrollments = $course->enrollments(['user_id' => $studentId]);
            return $enrollments[0]->enrollmentState ?? null;
        } catch (\Exception $e) {
            return null;
        }
    }
}
```

For more details on masquerading, see the [Masquerading Guide](Masquerading-Guide).
