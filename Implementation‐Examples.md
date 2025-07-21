# Implementation Examples

This page demonstrates how to use the Canvas LMS PHP Package with practical examples following the Active Record pattern, including multi-tenant configuration scenarios.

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
use CanvasLMS\Dto\Courses\CreateCourseDTO;
use CanvasLMS\Dto\Assignments\CreateAssignmentDTO;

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
use CanvasLMS\Dto\Modules\CreateModuleItemDTO;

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

#### Using DTOs for Complex Operations
```php
use CanvasLMS\Dto\Modules\CreateModuleItemDTO;
use CanvasLMS\Dto\Modules\UpdateModuleItemDTO;

// Create with validation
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

// Update using DTO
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

## QuizSubmission Usage Examples

QuizSubmission API manages quiz attempts and submissions in Canvas. It requires both Course and Quiz context for operation.

### Basic QuizSubmission Operations

#### Setting Context and Starting Submissions
```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Quizzes\Quiz;
use CanvasLMS\Api\Quizzes\QuizSubmission;
use CanvasLMS\Dto\Quizzes\CreateQuizSubmissionDTO;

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
use CanvasLMS\Dto\Quizzes\UpdateQuizSubmissionDTO;

// Update submission with manual scoring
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

## Navigation
- [← Back to Home](Home)
- [MVP Progress Tracking →](MVP-Progress-Tracking)