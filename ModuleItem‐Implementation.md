# ModuleItem Implementation Guide

The ModuleItem API class provides comprehensive support for managing individual content items within Canvas LMS modules. This implementation follows the Active Record pattern and includes advanced features like dual dependency management, Canvas-specific operations, and comprehensive validation.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Basic Usage](#basic-usage)
- [Advanced Features](#advanced-features)
- [Canvas Module Item Types](#canvas-module-item-types)
- [Completion Requirements](#completion-requirements)
- [Security Features](#security-features)
- [Testing](#testing)
- [API Reference](#api-reference)

## Overview

The ModuleItem class (`src/Api/Modules/ModuleItem.php`) manages individual content items within Canvas modules. Unlike other API classes, ModuleItem requires both Course and Module context due to Canvas API requirements.

### Architecture Highlights

- **Dual Dependency Pattern**: Requires both Course and Module context
- **Active Record Pattern**: Static and instance methods for data operations
- **Comprehensive DTOs**: Separate Create and Update DTOs with validation
- **Canvas-Specific Operations**: `markAsRead()`, `markAsDone()`, `markAsNotDone()`
- **Security Enhancements**: URL validation, type validation, input sanitization

## Key Features

### ✅ **Core Functionality**
- Full CRUD operations (Create, Read, Update, Delete)
- Support for all 8 Canvas module item types
- Canvas-specific operations for student interactions
- Pagination support with `fetchAllPaginated()`
- Course and Module context management

### ✅ **Advanced Features**
- Completion requirement configuration
- External tool iframe settings
- Position management for ordering
- Canvas multipart format handling
- Comprehensive error handling

### ✅ **Security & Validation**
- URL format validation for external URLs
- Module item type validation
- Input sanitization and type checking
- Proper exception handling with logging

## Basic Usage

### Setup and Context

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Modules\Module;
use CanvasLMS\Api\Modules\ModuleItem;

// Set the required context
$course = Course::find(123);
$module = Module::find(456);

ModuleItem::setCourse($course);
ModuleItem::setModule($module);
```

### Creating Module Items

```php
// Create an assignment module item
$assignmentItem = ModuleItem::create([
    'title' => 'Introduction Assignment',
    'type' => 'Assignment',
    'content_id' => 789,
    'position' => 1
]);

// Create using DTO
use CanvasLMS\Dto\Modules\CreateModuleItemDTO;

$dto = new CreateModuleItemDTO([
    'title' => 'Course Reading',
    'type' => 'Page',
    'page_url' => 'course-introduction'
]);

$pageItem = ModuleItem::create($dto);
```

### Reading Module Items

```php
// Find a specific item
$item = ModuleItem::find(123);

// Get all items in the module
$allItems = ModuleItem::fetchAll();

// Get paginated results
$paginatedItems = ModuleItem::fetchAllPaginated();

// Fetch all pages at once
$allItemsFromAllPages = ModuleItem::fetchAllPages();
```

### Updating Module Items

```php
// Using instance method
$item = ModuleItem::find(123);
$item->setTitle('Updated Title');
$item->setPosition(2);
$item->save();

// Using static method with array
ModuleItem::update(123, [
    'title' => 'New Title',
    'position' => 3
]);

// Using DTO
use CanvasLMS\Dto\Modules\UpdateModuleItemDTO;

$updateDto = new UpdateModuleItemDTO([
    'title' => 'Final Title',
    'indent' => 1
]);

ModuleItem::update(123, $updateDto);
```

### Canvas-Specific Operations

```php
$item = ModuleItem::find(123);

// Mark as read (fulfills must_view requirement)
$item->markAsRead();

// Mark as done (manual completion)
$item->markAsDone();

// Remove manual completion
$item->markAsNotDone();
```

## Advanced Features

### External Tool Configuration

```php
// Create external tool with iframe settings
$externalTool = ModuleItem::create([
    'title' => 'Learning Tool',
    'type' => 'ExternalTool',
    'external_url' => 'https://example.com/tool',
    'new_tab' => false,
    'iframe' => [
        'width' => 800,
        'height' => 600
    ]
]);
```

### Completion Requirements

```php
// Create item with completion requirement
$item = ModuleItem::create([
    'title' => 'Required Assignment',
    'type' => 'Assignment',
    'content_id' => 456,
    'completion_requirement' => [
        'type' => 'min_score',
        'min_score' => 80
    ]
]);
```

### Pagination Handling

```php
// Get paginated response
$response = ModuleItem::fetchAllPaginated(['per_page' => 10]);

foreach ($response->getData() as $item) {
    echo "Item: " . $item->getTitle() . "\n";
}

// Check for more pages
if ($response->hasNext()) {
    $nextPage = ModuleItem::fetchPage($response->getNext());
}
```

## Canvas Module Item Types

The ModuleItem class supports all 8 Canvas module item types:

### 1. **File** 
```php
ModuleItem::create([
    'title' => 'Course Syllabus',
    'type' => 'File',
    'content_id' => 123, // File ID from Canvas
    'position' => 1
]);
```

### 2. **Page**
```php
ModuleItem::create([
    'title' => 'Introduction Page',
    'type' => 'Page',
    'page_url' => 'introduction-to-course',
    'position' => 2
]);
```

### 3. **Discussion**
```php
ModuleItem::create([
    'title' => 'Discussion Forum',
    'type' => 'Discussion',
    'content_id' => 456, // Discussion topic ID
    'position' => 3
]);
```

### 4. **Assignment**
```php
ModuleItem::create([
    'title' => 'Weekly Assignment',
    'type' => 'Assignment',
    'content_id' => 789, // Assignment ID
    'position' => 4
]);
```

### 5. **Quiz**
```php
ModuleItem::create([
    'title' => 'Chapter Quiz',
    'type' => 'Quiz',
    'content_id' => 101, // Quiz ID
    'position' => 5
]);
```

### 6. **SubHeader**
```php
ModuleItem::create([
    'title' => 'Week 2: Advanced Topics',
    'type' => 'SubHeader',
    'position' => 6
]);
```

### 7. **ExternalUrl**
```php
ModuleItem::create([
    'title' => 'External Resource',
    'type' => 'ExternalUrl',
    'external_url' => 'https://example.com/resource',
    'new_tab' => true,
    'position' => 7
]);
```

### 8. **ExternalTool**
```php
ModuleItem::create([
    'title' => 'Interactive Tool',
    'type' => 'ExternalTool',
    'external_url' => 'https://tool.example.com',
    'new_tab' => false,
    'iframe' => ['width' => 800, 'height' => 600],
    'position' => 8
]);
```

## Completion Requirements

Canvas supports several completion requirement types:

### 1. **must_view** (All content types)
```php
'completion_requirement' => [
    'type' => 'must_view'
]
```

### 2. **must_contribute** (Assignment, Discussion, Page)
```php
'completion_requirement' => [
    'type' => 'must_contribute'
]
```

### 3. **must_submit** (Assignment, Quiz)
```php
'completion_requirement' => [
    'type' => 'must_submit'
]
```

### 4. **min_score** (Assignment, Quiz)
```php
'completion_requirement' => [
    'type' => 'min_score',
    'min_score' => 80
]
```

### 5. **must_mark_done** (Assignment, Page)
```php
'completion_requirement' => [
    'type' => 'must_mark_done'
]
```

## Security Features

### URL Validation
```php
// This will throw InvalidArgumentException
try {
    $item = ModuleItem::create([
        'type' => 'ExternalUrl',
        'external_url' => 'not-a-valid-url'
    ]);
} catch (InvalidArgumentException $e) {
    echo "Invalid URL: " . $e->getMessage();
}
```

### Type Validation
```php
// This will throw InvalidArgumentException
try {
    $item = ModuleItem::create([
        'type' => 'InvalidType'
    ]);
} catch (InvalidArgumentException $e) {
    echo "Invalid type: " . $e->getMessage();
}
```

### Error Handling
```php
try {
    $item = ModuleItem::find(999999);
} catch (CanvasLMS\Exceptions\CanvasApiException $e) {
    error_log('ModuleItem operation failed: ' . $e->getMessage());
    // Handle gracefully
}
```

## Testing

The ModuleItem implementation includes comprehensive test coverage:

### Test Statistics
- **API Tests**: 23 tests covering all CRUD operations
- **DTO Tests**: 38 tests including validation scenarios
- **Total Coverage**: 61 tests with 227 assertions
- **Security Tests**: URL validation, type validation, error handling

### Running Tests
```bash
# Run all ModuleItem tests
docker compose exec php ./vendor/bin/phpunit tests/Api/Modules/ModuleItemTest.php

# Run DTO tests
docker compose exec php ./vendor/bin/phpunit tests/Dto/Modules/

# Run with coverage
docker compose exec php ./vendor/bin/phpunit --coverage-html coverage/
```

## API Reference

### Static Methods

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `setCourse()` | `Course $course` | `void` | Set course context |
| `setModule()` | `Module $module` | `void` | Set module context |
| `create()` | `array\|CreateModuleItemDTO` | `ModuleItem` | Create new item |
| `find()` | `int $id` | `ModuleItem` | Find by ID |
| `fetchAll()` | `array $params = []` | `ModuleItem[]` | Get all items |
| `fetchAllPaginated()` | `array $params = []` | `PaginatedResponse` | Get paginated |
| `fetchAllPages()` | `array $params = []` | `ModuleItem[]` | Get all pages |
| `update()` | `int $id, array\|UpdateModuleItemDTO` | `ModuleItem` | Update item |

### Instance Methods

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `save()` | - | `bool` | Save changes |
| `delete()` | - | `bool` | Delete item |
| `markAsRead()` | - | `bool` | Mark as read |
| `markAsDone()` | - | `bool` | Mark as done |
| `markAsNotDone()` | - | `bool` | Remove completion |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | `int` | Canvas item ID |
| `title` | `string` | Item title |
| `type` | `string` | Item type |
| `contentId` | `int\|null` | Content ID |
| `pageUrl` | `string\|null` | Page URL |
| `externalUrl` | `string\|null` | External URL |
| `position` | `int\|null` | Display position |
| `indent` | `int\|null` | Indentation level |
| `newTab` | `bool\|null` | Open in new tab |
| `completionRequirement` | `array\|null` | Completion rules |
| `iframe` | `array\|null` | Iframe config |

## Navigation
- [← Implementation Examples](Implementation-Examples)
- [Contributing Guidelines →](Contributing-Guidelines)