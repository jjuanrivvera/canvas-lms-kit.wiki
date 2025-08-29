# Canvas Masquerading (Act As User) Guide

## Overview

Canvas LMS Kit v1.4.0+ supports Canvas's masquerading functionality, allowing administrators to perform API operations on behalf of other users. This feature is essential for administrative operations, support workflows, permission testing, and batch processing.

**Note:** Currently, only global masquerading is fully implemented. Instance-level masquerading (e.g., `Course::asUser(123)`) is defined in the base class but not yet integrated with the API methods.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Basic Usage](#basic-usage)
- [Advanced Features](#advanced-features)
- [Multi-Context Support](#multi-context-support)
- [Security Considerations](#security-considerations)
- [Common Use Cases](#common-use-cases)
- [Integration with Other Features](#integration-with-other-features)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)

## Prerequisites

### Required Permissions

The authenticated user (API key holder) must have one of the following Canvas permissions:
- `become_user` permission (typically granted to administrators)
- Site admin role
- Account-level admin role with masquerading enabled

### Version Requirements

- Canvas LMS Kit: v1.4.0 or higher
- PHP: 8.1 or higher
- Canvas API: Any version (masquerading is a core Canvas feature)

## Basic Usage

### Enabling Masquerading

```php
use CanvasLMS\Config;

// Enable masquerading as user with ID 12345
Config::asUser(12345);

// All subsequent API calls will include as_user_id=12345 parameter
```

### Making API Calls While Masquerading

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Assignments\Assignment;
use CanvasLMS\Api\Users\User;

// Enable masquerading
Config::asUser(12345);

// All these calls are performed as user 12345
$courses = Course::all();                    // Get courses visible to user 12345
$user = User::find(12345);                   // Get user 12345's profile
$submissions = Assignment::find(789)->submissions(); // Get submissions as seen by user 12345

// The actual HTTP requests include: ?as_user_id=12345
```

### Disabling Masquerading

```php
// Stop masquerading and return to normal authentication
Config::stopMasquerading();

// Subsequent calls are performed as the authenticated user (API key holder)
$adminCourses = Course::all(); // Admin's view of courses
```

### Checking Masquerading Status

```php
// Check if masquerading is currently active
if (Config::isMasquerading()) {
    $userId = Config::getMasqueradeUserId();
    echo "Currently masquerading as user: {$userId}";
} else {
    echo "Operating as authenticated user";
}
```

## Advanced Features

### Temporary Masquerading

For one-off operations without affecting global state:

```php
// Store current state
$originalUserId = Config::getMasqueradeUserId();

try {
    // Temporarily masquerade
    Config::asUser(456);
    $result = Course::find(123)->enrollments();
} finally {
    // Restore original state
    if ($originalUserId) {
        Config::asUser($originalUserId);
    } else {
        Config::stopMasquerading();
    }
}
```

### Masquerading with Callbacks

Create a helper function for scoped masquerading:

```php
function withMasquerading(int $userId, callable $callback): mixed {
    $original = Config::getMasqueradeUserId();
    
    try {
        Config::asUser($userId);
        return $callback();
    } finally {
        $original ? Config::asUser($original) : Config::stopMasquerading();
    }
}

// Usage
$submissions = withMasquerading(12345, function() {
    return Assignment::find(100)->submissions();
});
```

## Multi-Context Support

### Context-Specific Masquerading

In multi-tenant environments, set different masquerade users per context:

```php
// Configure production context
Config::setContext('production');
Config::setBaseUrl('https://prod.instructure.com');
Config::setApiKey('prod-key');
Config::asUser(111, 'production');

// Configure staging context
Config::setContext('staging');
Config::setBaseUrl('https://staging.instructure.com');
Config::setApiKey('staging-key');
Config::asUser(222, 'staging');

// Switch between contexts
Config::setContext('production');
$prodCourses = Course::all(); // Masqueraded as user 111

Config::setContext('staging');
$stagingCourses = Course::all(); // Masqueraded as user 222
```

### Context Isolation

Masquerading settings are isolated per context:

```php
// Production masquerading
Config::asUser(333, 'production');

// Staging without masquerading
Config::setContext('staging');
echo Config::isMasquerading(); // false

// Production still has masquerading
Config::setContext('production');
echo Config::isMasquerading(); // true
echo Config::getMasqueradeUserId(); // 333
```

## Security Considerations

### Permission Validation

Canvas automatically validates masquerading permissions:

```php
try {
    Config::asUser(12345);
    $result = Course::find(123);
} catch (CanvasApiException $e) {
    if ($e->getCode() === 401 || $e->getCode() === 403) {
        echo "Insufficient permissions to masquerade as this user";
    }
}
```

### Audit Logging

Implement audit logging for compliance:

```php
use Monolog\Logger;
use Monolog\Handler\StreamHandler;

// Configure logger
$logger = new Logger('masquerading');
$logger->pushHandler(new StreamHandler('logs/masquerading.log'));
Config::setLogger($logger);

// Enable masquerading with automatic logging
Config::asUser(12345); // Logs: "Masquerading enabled for user ID 12345"

// Your operations are automatically logged with masquerade context
Course::find(123); // Logs include masquerade_user_id in context

// Stop masquerading
Config::stopMasquerading(); // Logs: "Masquerading disabled"
```

### Preventing Accidental Masquerading

Always verify masquerading status in sensitive operations:

```php
class AdminService {
    public function performAdminAction() {
        // Ensure we're NOT masquerading for admin actions
        if (Config::isMasquerading()) {
            throw new SecurityException("Admin actions cannot be performed while masquerading");
        }
        
        // Perform admin-only operations
    }
    
    public function helpUser(int $userId, callable $action) {
        // Explicitly masquerade for user support
        Config::asUser($userId);
        
        try {
            return $action();
        } finally {
            Config::stopMasquerading();
        }
    }
}
```

## Common Use Cases

### Support Operations

Help students with assignment submissions:

```php
class SupportService {
    public function investigateSubmissionIssue(int $studentId, int $assignmentId) {
        // Masquerade as the student
        Config::asUser($studentId);
        
        try {
            // See exactly what the student sees
            $assignment = Assignment::find($assignmentId);
            $submission = $assignment->getSubmission($studentId);
            
            // Check various aspects
            $canSubmit = !$submission->isLocked();
            $hasAccess = $assignment->isPublished();
            $deadline = $assignment->dueAt;
            
            return [
                'can_submit' => $canSubmit,
                'has_access' => $hasAccess,
                'submission_status' => $submission->workflowState,
                'deadline' => $deadline,
                'late' => $submission->isLate()
            ];
        } finally {
            Config::stopMasquerading();
        }
    }
}
```

### Permission Testing

Test feature visibility across different roles:

```php
class PermissionTester {
    private array $testUsers = [
        'admin' => 1,
        'teacher' => 2,
        'ta' => 3,
        'student' => 4,
        'observer' => 5
    ];
    
    public function testFeatureVisibility(int $courseId): array {
        $results = [];
        
        foreach ($this->testUsers as $role => $userId) {
            Config::asUser($userId);
            
            try {
                $course = Course::find($courseId);
                $results[$role] = [
                    'can_view' => true,
                    'modules' => count($course->modules()),
                    'assignments' => count($course->assignments()),
                    'files' => count($course->files()),
                    'grades_visible' => $this->canViewGrades($course)
                ];
            } catch (CanvasApiException $e) {
                $results[$role] = [
                    'can_view' => false,
                    'error' => $e->getMessage()
                ];
            }
        }
        
        Config::stopMasquerading();
        return $results;
    }
    
    private function canViewGrades(Course $course): bool {
        try {
            $course->grades();
            return true;
        } catch (\Exception $e) {
            return false;
        }
    }
}
```

### Batch Operations

Process actions for multiple users:

```php
class BatchEnrollmentService {
    public function enrollStudentsWithPreferences(array $students, int $courseId) {
        $results = [];
        
        foreach ($students as $student) {
            // Masquerade as each student
            Config::asUser($student['id']);
            
            try {
                // Create enrollment as the student would
                $enrollment = Enrollment::create([
                    'user_id' => $student['id'],
                    'course_id' => $courseId,
                    'type' => 'StudentEnrollment',
                    'enrollment_state' => 'active'
                ]);
                
                // Set student's personal preferences
                $this->setNotificationPreferences($student['notifications']);
                $this->setDashboardPosition($courseId, $student['position']);
                
                $results[$student['id']] = 'success';
            } catch (\Exception $e) {
                $results[$student['id']] = 'failed: ' . $e->getMessage();
            }
        }
        
        Config::stopMasquerading();
        return $results;
    }
}
```

### Debugging Student Issues

Comprehensive debugging helper:

```php
class StudentDebugger {
    public function debugStudentAccess(int $studentId, int $courseId): array {
        $report = [
            'timestamp' => date('Y-m-d H:i:s'),
            'student_id' => $studentId,
            'course_id' => $courseId
        ];
        
        // First get admin view
        $report['admin_view'] = $this->getAdminView($courseId);
        
        // Then get student view
        Config::asUser($studentId);
        
        try {
            $course = Course::find($courseId);
            
            $report['student_view'] = [
                'can_access_course' => true,
                'course_name' => $course->name,
                'enrollment' => $this->getEnrollmentStatus($course, $studentId),
                'visible_modules' => $this->getVisibleModules($course),
                'available_assignments' => $this->getAvailableAssignments($course),
                'restrictions' => $this->getRestrictions($course)
            ];
        } catch (CanvasApiException $e) {
            $report['student_view'] = [
                'can_access_course' => false,
                'error' => $e->getMessage(),
                'error_code' => $e->getCode()
            ];
        } finally {
            Config::stopMasquerading();
        }
        
        // Compare views
        $report['discrepancies'] = $this->compareViews(
            $report['admin_view'], 
            $report['student_view']
        );
        
        return $report;
    }
}
```

## Integration with Other Features

### With Raw URL Support

Combine masquerading with raw URL calls:

```php
use CanvasLMS\Canvas;

// Enable masquerading
Config::asUser(12345);

// Raw API calls also include as_user_id
$customEndpoint = Canvas::get('/api/v1/users/self/custom_data');
$analytics = Canvas::get('/api/v1/courses/123/analytics/student_summaries');

// Following pagination with masquerading
$firstPage = Course::paginate();
while ($nextUrl = $firstPage->getNextUrl()) {
    // This request includes as_user_id=12345
    $nextData = Canvas::get($nextUrl);
    // Process data as seen by user 12345
}
```

### With OAuth Authentication

Masquerading works seamlessly with OAuth:

```php
// Configure OAuth
Config::setAuthMode('oauth');
Config::setOAuthToken($token);

// Enable masquerading
Config::asUser(789);

// OAuth + Masquerading: Bearer token + as_user_id parameter
$courses = Course::all();
```

### With Middleware

Masquerading parameters are added before middleware processing:

```php
use CanvasLMS\Middleware\RateLimitMiddleware;
use CanvasLMS\Middleware\RetryMiddleware;

// Configure middleware
Config::setMiddleware([
    new RateLimitMiddleware(),
    new RetryMiddleware(maxRetries: 3)
]);

// Enable masquerading
Config::asUser(456);

// The as_user_id parameter is added to the request
// Then middleware is applied (rate limiting, retries, etc.)
$result = Course::all();
```

## Troubleshooting

### Common Issues and Solutions

#### Permission Denied Errors

```php
// Problem: 401 or 403 errors when masquerading
try {
    Config::asUser(12345);
    $result = Course::all();
} catch (CanvasApiException $e) {
    if ($e->getCode() === 401) {
        echo "Authentication failed - check API key";
    } elseif ($e->getCode() === 403) {
        echo "User lacks become_user permission";
        // Verify permissions in Canvas Admin
    }
}
```

#### Masquerading Not Working

```php
// Verify masquerading is active
if (!Config::isMasquerading()) {
    echo "Masquerading not enabled!";
}

// Check the actual HTTP request being made
Config::setLogger($logger);
Config::asUser(123);
Course::all(); // Check logs for as_user_id parameter
```

#### Context Switching Issues

```php
// Problem: Masquerading lost after context switch
Config::setContext('production');
Config::asUser(111); // Set for production

Config::setContext('staging'); // Switches to staging
// Masquerading NOT active here (different context)

// Solution: Set masquerading per context
Config::asUser(222, 'staging');
```

## Best Practices

### 1. Always Clean Up

```php
class MasqueradingService {
    private ?int $originalUser = null;
    
    public function startMasquerading(int $userId): void {
        $this->originalUser = Config::getMasqueradeUserId();
        Config::asUser($userId);
    }
    
    public function stopMasquerading(): void {
        if ($this->originalUser) {
            Config::asUser($this->originalUser);
        } else {
            Config::stopMasquerading();
        }
        $this->originalUser = null;
    }
}
```

### 2. Use Try-Finally Blocks

```php
Config::asUser(123);
try {
    // Your operations
    $result = $this->performOperations();
} finally {
    Config::stopMasquerading(); // Always executed
}
```

### 3. Log Everything

```php
class AuditedMasquerading {
    private LoggerInterface $logger;
    
    public function performAsUser(int $userId, callable $operation): mixed {
        $adminId = Config::getOAuthUserId() ?? 'api-key-user';
        
        $this->logger->info('Masquerading started', [
            'admin_id' => $adminId,
            'target_user_id' => $userId,
            'timestamp' => time()
        ]);
        
        Config::asUser($userId);
        
        try {
            $result = $operation();
            $this->logger->info('Masquerading completed successfully');
            return $result;
        } catch (\Exception $e) {
            $this->logger->error('Masquerading operation failed', [
                'error' => $e->getMessage()
            ]);
            throw $e;
        } finally {
            Config::stopMasquerading();
        }
    }
}
```

### 4. Validate Before Masquerading

```php
class SafeMasquerading {
    public function validateAndMasquerade(int $userId): void {
        // Verify user exists
        try {
            $user = User::find($userId);
        } catch (CanvasApiException $e) {
            throw new \InvalidArgumentException("User {$userId} not found");
        }
        
        // Check if already masquerading
        if (Config::isMasquerading()) {
            $current = Config::getMasqueradeUserId();
            throw new \RuntimeException("Already masquerading as user {$current}");
        }
        
        // Enable masquerading
        Config::asUser($userId);
    }
}
```

### 5. Document Masquerading Usage

```php
/**
 * Get student's view of course content
 * 
 * @param int $studentId The student to masquerade as
 * @param int $courseId The course to inspect
 * @return array Student's visible content
 * 
 * @masquerades-as $studentId
 * @requires-permission become_user
 */
public function getStudentCourseView(int $studentId, int $courseId): array {
    Config::asUser($studentId);
    // ... implementation
}
```

## Related Documentation

- [Canvas API - Masquerading](https://canvas.instructure.com/doc/api/file.masquerading.html)
- [OAuth 2.0 Authentication Guide](OAuth-2.0-Authentication-Guide.md)
- [Context Management Guide](Context-Management-Guide.md)
- [Raw URL Support Guide](Raw-URL-Support-Guide.md)
- [Common Workflows](Common-Workflows.md)

## Version History

- v1.4.0: Initial masquerading support with full multi-context capabilities