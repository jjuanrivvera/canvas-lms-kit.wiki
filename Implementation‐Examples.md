# Implementation Examples

This page demonstrates how to use the Canvas LMS PHP Package with practical examples following the Active Record pattern.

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

## Navigation
- [← Back to Home](Home)
- [MVP Progress Tracking →](MVP-Progress-Tracking)