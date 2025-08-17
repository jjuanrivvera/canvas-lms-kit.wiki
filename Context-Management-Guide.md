# Context Management Guide

This guide explains how Canvas LMS Kit handles resources that exist in multiple contexts (Account, Course, Group, User) and the Account-as-Default convention.

## Understanding Canvas Contexts

In Canvas LMS, many resources can exist at different levels:
- **Account level**: Institution-wide resources
- **Course level**: Resources specific to a course
- **Group level**: Resources for student groups
- **User level**: Resources specific to individual users

## Account-as-Default Convention

Canvas LMS Kit follows the **Account-as-Default** convention for multi-context resources. This means:

1. **Direct API calls default to Account context** using `Config::getAccountId()`
2. **Context-specific access** is provided through instance methods on the respective context classes
3. **Consistent behavior** across all multi-context resources

### Why Account-as-Default?

- **Respects Canvas hierarchy**: Account is the parent context in Canvas
- **Consistency**: All multi-context resources behave the same way
- **Clean separation**: Each context class manages its own resources
- **Backward compatibility**: Existing code continues to work

## Usage Examples

### Content Migrations

Content Migrations can exist in Account, Course, Group, and User contexts:

```php
use CanvasLMS\Api\ContentMigrations\ContentMigration;
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Groups\Group;
use CanvasLMS\Api\Users\User;

// Account context (default) - uses Config::getAccountId()
$migrations = ContentMigration::get();     // First page
$allMigrations = ContentMigration::all();  // All migrations
$migration = ContentMigration::find(123);
$newMigration = ContentMigration::createInAccount([
    'migration_type' => 'course_copy_importer',
    'settings' => ['source_course_id' => 456]
]);

// Course context - via Course instance
$course = Course::find(789);
$courseMigrations = $course->contentMigrations();
$courseMigration = $course->contentMigration(123);
$newCourseMigration = $course->createContentMigration([
    'migration_type' => 'common_cartridge_importer',
    'settings' => ['file_url' => 'https://example.com/course.imscc']
]);

// Group context - via Group instance
$group = Group::find(456);
$groupMigrations = $group->contentMigrations();
$groupMigration = $group->contentMigration(123);
$newGroupMigration = $group->createContentMigration([
    'migration_type' => 'zip_file_importer',
    'settings' => ['file_url' => 'https://example.com/content.zip']
]);

// User context - via User instance
$user = User::find(789);
$userMigrations = $user->contentMigrations();
$userMigration = $user->contentMigration(123);
$newUserMigration = $user->createContentMigration([
    'migration_type' => 'qti_converter',
    'settings' => ['file_url' => 'https://example.com/quiz.zip']
]);
```

### Groups

Groups can exist in Account, Course, and User contexts:

```php
use CanvasLMS\Api\Groups\Group;
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Users\User;

// Account context (default) - uses Config::getAccountId()
$groups = Group::get();         // First page
$allGroups = Group::all();      // All groups
$group = Group::find(123);
$newGroup = Group::create([
    'name' => 'Study Group Alpha',
    'description' => 'Weekly study sessions'
]);

// Course context - via Course instance
$course = Course::find(456);
$courseGroups = $course->getGroups();
$courseGroup = $course->createGroup([
    'name' => 'Project Team 1',
    'max_membership' => 5
]);

// User context - via User instance
$user = User::find(789);
$userGroups = $user->groups();  // Special: supports 'self' pattern
$currentUser = User::self();
$myGroups = $currentUser->groups();
```

### Rubrics

Rubrics can exist in Account and Course contexts:

```php
use CanvasLMS\Api\Rubrics\Rubric;
use CanvasLMS\Api\Courses\Course;

// Account context (default) - uses Config::getAccountId()
$rubrics = Rubric::get();       // First page
$allRubrics = Rubric::all();    // All rubrics
$rubric = Rubric::find(123);
$newRubric = Rubric::create([
    'title' => 'Essay Grading Rubric',
    'criteria' => [...]
]);

// Course context - via Course instance
$course = Course::find(456);
$courseRubrics = $course->getRubrics();
$courseRubric = $course->createRubric([
    'title' => 'Lab Report Rubric',
    'criteria' => [...]
]);
```

### External Tools

External Tools can exist in Account and Course contexts:

```php
use CanvasLMS\Api\ExternalTools\ExternalTool;
use CanvasLMS\Api\Courses\Course;

// Account context (default) - uses Config::getAccountId()
$tools = ExternalTool::get();   // First page
$allTools = ExternalTool::all(); // All tools
$tool = ExternalTool::find(123);
$newTool = ExternalTool::create([
    'name' => 'Campus LTI Tool',
    'consumer_key' => 'key123',
    'shared_secret' => 'secret456',
    'url' => 'https://lti.example.com/launch'
]);

// Course context - via Course instance
$course = Course::find(789);
$courseTools = $course->getExternalTools();
$courseTool = $course->createExternalTool([
    'name' => 'Course Video Tool',
    'consumer_key' => 'video_key',
    'shared_secret' => 'video_secret',
    'url' => 'https://video.example.com/lti'
]);
```

## Multi-Context Resources Reference

| Resource | Account | Course | Group | User | Notes |
|----------|---------|---------|--------|------|-------|
| Content Migrations | ✅ | ✅ | ✅ | ✅ | Full multi-context support |
| Groups | ✅ | ✅ | ❌ | ✅ | User context supports 'self' |
| Rubrics | ✅ | ✅ | ❌ | ❌ | Account and Course only |
| External Tools | ✅ | ✅ | ❌ | ❌ | Account and Course only |
| Calendar Events | ✅ | ✅ | ❌ | ✅ | Multiple context support |
| Files | ✅ | ✅ | ✅ | ✅ | Full multi-context support |
| Discussion Topics | ❌ | ✅ | ✅ | ❌ | Course and Group only |

## Direct Context Access

When you need to work with a specific context directly, you can use the context-aware static methods:

```php
// Content Migrations - direct context access
$courseMigrations = ContentMigration::fetchByContext('courses', 456);
$groupMigrations = ContentMigration::fetchByContext('groups', 789);
$userMigrations = ContentMigration::fetchByContext('users', 123);

// Create in specific context
$migration = ContentMigration::create('courses', 456, [
    'migration_type' => 'course_copy_importer',
    'settings' => ['source_course_id' => 789]
]);
```

## Best Practices

### 1. Use Instance Methods for Context-Specific Operations

```php
// ✅ Preferred: Use course instance
$course = Course::find(123);
$rubrics = $course->getRubrics();

// ❌ Less intuitive: Direct context access
$rubrics = Rubric::fetchByContext('courses', 123);
```

### 2. Account Context for Administrative Operations

```php
// ✅ Good: Account-level operations for admin tasks
$allGroups = Group::all();        // All groups in the account
$allRubrics = Rubric::all();      // All rubrics in the account
```

### 3. Configure Account ID Early

```php
// In your bootstrap or configuration file
Config::setApiKey('your-api-key');
Config::setBaseUrl('https://canvas.instructure.com');
Config::setAccountId(1);  // Set your default account ID
```

### 4. Use Type Hints for Clarity

```php
use CanvasLMS\Api\ContentMigrations\ContentMigration;
use CanvasLMS\Api\Courses\Course;

public function importCourseContent(Course $course, string $filePath): ContentMigration
{
    return $course->importCommonCartridge($filePath);
}
```

## Course-Scoped Resources (Require Context)

Some resources in Canvas are strictly course-scoped and require setting the course context before use:

### Resources Requiring setCourse()

These APIs require you to set the course context first:

```php
use CanvasLMS\Api\Pages\Page;
use CanvasLMS\Api\Quizzes\Quiz;
use CanvasLMS\Api\Modules\Module;
use CanvasLMS\Api\DiscussionTopics\DiscussionTopic;
use CanvasLMS\Api\Courses\Course;

// Get your course
$course = Course::find(123);

// Set context for each API you want to use
Page::setCourse($course);
Quiz::setCourse($course);
Module::setCourse($course);
DiscussionTopic::setCourse($course);

// Now you can use the APIs
$pages = Page::get();            // First page
$allPages = Page::all();         // All pages
$quizzes = Quiz::get();          // First page
$modules = Module::all();        // All modules
$discussions = DiscussionTopic::get(); // First page
```

### Alternative: Use Course Instance Methods

Instead of setting context, you can use course instance methods (preferred):

```php
$course = Course::find(123);

// Preferred approach - no need to set context
$pages = $course->pages();
$quizzes = $course->quizzes();
$modules = $course->modules();
$discussions = $course->discussionTopics();
```

### Common Error and Solution

```php
// ❌ This will throw an exception
Page::get();  // Error: Course context not set

// ✅ Solution 1: Set course context first
Page::setCourse($course);
$pages = Page::get();     // First page
$allPages = Page::all();  // All pages

// ✅ Solution 2: Use course instance method (preferred)
$pages = $course->pages();
```

## Important Notes from QA Testing

### 1. ModuleItem Namespace
The correct namespace for ModuleItem is:
```php
use CanvasLMS\Api\Modules\ModuleItem;  // ✅ Correct
// NOT: use CanvasLMS\Api\ModuleItems\ModuleItem;  // ❌ Wrong
```

### 2. Save Method Return Type
Currently, the `save()` method returns an array instead of self. This is a known issue:
```php
// Current behavior (will be fixed)
$course->name = 'Updated';
$result = $course->save();  // Returns array

// Workaround: Refetch after save
$course->save();
$course = Course::find($course->id);
```

### 3. User Self Pattern
The User API supports a special self() pattern:
```php
$currentUser = User::self();
$profile = $currentUser->getProfile();
$activities = $currentUser->getActivityStream();
$groups = $currentUser->groups();
```

## Summary

The Account-as-Default convention provides:
- **Consistency**: All multi-context resources behave the same way
- **Clarity**: Context is always explicit through the calling instance
- **Flexibility**: Direct context access still available when needed
- **Canvas alignment**: Follows Canvas LMS's natural hierarchy
- **Course-scoped resources**: Require setCourse() or use course instance methods

By following these patterns, your code will be more maintainable, intuitive, and aligned with Canvas LMS's architecture.