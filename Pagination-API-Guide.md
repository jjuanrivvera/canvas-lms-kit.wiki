# Pagination API Guide

## Overview

Canvas LMS Kit provides a simplified, intuitive pagination API with three clear methods that cover all pagination needs:

- `get()` - Fetch first page only (fast, memory efficient)
- `all()` - Fetch ALL items across all pages automatically
- `paginate()` - Get results with pagination metadata

## API Standardization

The pagination API is standardized across all resources with three consistent methods:

### Core Pagination Methods
- `get()` - Returns first page only
- `all()` - Returns ALL items across all pages
- `paginate()` - Returns paginated response with metadata

### Relationship Methods Behavior
**Important**: All relationship methods return complete datasets (all pages):

```php
$course = Course::find(123);

// These methods return ALL items (all pages):
$enrollments = $course->enrollments();     // ALL enrollments
$assignments = $course->assignments();     // ALL assignments
$modules = $course->modules();            // ALL modules
$sections = $course->sections();          // ALL sections
```

This ensures you always get complete data when accessing relationships.

## The Three Methods

### 1. `get()` - First Page Only

Use when you need a quick sample of data or implementing your own pagination UI.

```php
use CanvasLMS\Api\Courses\Course;

// Get first page with default limit (usually 10-100 items)
$courses = Course::get();

// Specify items per page
$courses = Course::get(['per_page' => 50]);

// Add filters
$activeCourses = Course::get([
    'per_page' => 25,
    'enrollment_state' => 'active'
]);
```

**When to use:**
- Dashboard displays showing recent items
- Quick data checks
- Memory-constrained environments
- Custom pagination implementations

### 2. `all()` - All Pages Automatically

Fetches all items across all pages. Canvas LMS Kit handles the pagination transparently.

```php
use CanvasLMS\Api\Users\User;

// Get ALL users (handles pagination automatically)
$allUsers = User::all();

// With filters - still gets all matching items
$allStudents = User::all([
    'enrollment_type' => 'student',
    'enrollment_state' => 'active'
]);
```

**When to use:**
- Data exports
- Batch processing
- Reports requiring complete data
- When you need every item

**Performance Note:** The `all()` method efficiently streams results using Canvas's Link header pagination. It fetches pages sequentially to avoid memory issues.

### 3. `paginate()` - With Metadata

Returns a `PaginationResult` object containing data plus pagination metadata.

```php
use CanvasLMS\Api\Assignments\Assignment;

// Get paginated results
$result = Assignment::paginate(['per_page' => 20]);

// Access the data
foreach ($result->getData() as $assignment) {
    echo $assignment->name . "\n";
}

// Access pagination metadata
echo "Page {$result->getCurrentPage()} of {$result->getTotalPages()}\n";
echo "Total items: {$result->getTotalCount()}\n";
echo "Items per page: {$result->getPerPage()}\n";

// Check for more pages
if ($result->hasNextPage()) {
    $nextPage = $result->getNextPage();
}

if ($result->hasPreviousPage()) {
    $prevPage = $result->getPreviousPage();
}
```

**When to use:**
- Building pagination UI components
- When you need to display page counts
- Implementing "Load More" functionality
- API responses that include pagination info

## Method Summary

### Quick Reference

| Method | Returns | Use Case |
|--------|---------|----------|
| `get()` | First page only | Quick data samples, dashboards |
| `all()` | All pages automatically | Data exports, complete processing |
| `paginate()` | PaginationResult with metadata | User interfaces, APIs |

### Usage Examples

```php
// Get first page for quick access
$firstPage = Course::get();                // Returns first page

// Get all items when you need complete data
$allCourses = Course::all();               // Returns all items

// Get paginated response with metadata
$paginated = Course::paginate();           // Returns PaginationResult

// Get specific page with metadata
$page2 = Course::paginate(['page' => 2]);  // Page 2 with metadata
```

## Practical Examples

### Building a Paginated Table

```php
use CanvasLMS\Api\Enrollments\Enrollment;

class EnrollmentTable
{
    public function render($page = 1, $perPage = 25)
    {
        $result = Enrollment::paginate([
            'page' => $page,
            'per_page' => $perPage,
            'state' => ['active']
        ]);
        
        // Render table rows
        foreach ($result->getData() as $enrollment) {
            echo "<tr>";
            echo "<td>{$enrollment->user_name}</td>";
            echo "<td>{$enrollment->course_name}</td>";
            echo "<td>{$enrollment->enrollment_state}</td>";
            echo "</tr>";
        }
        
        // Render pagination controls
        $this->renderPagination($result);
    }
    
    private function renderPagination($result)
    {
        $currentPage = $result->getCurrentPage();
        $totalPages = $result->getTotalPages();
        
        // Previous button
        if ($result->hasPreviousPage()) {
            echo "<a href='?page=" . ($currentPage - 1) . "'>Previous</a>";
        }
        
        // Page numbers
        for ($i = 1; $i <= $totalPages; $i++) {
            $active = $i === $currentPage ? 'active' : '';
            echo "<a class='{$active}' href='?page={$i}'>{$i}</a>";
        }
        
        // Next button
        if ($result->hasNextPage()) {
            echo "<a href='?page=" . ($currentPage + 1) . "'>Next</a>";
        }
    }
}
```

### Exporting All Data

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Users\User;

class DataExporter
{
    public function exportAllCourses($filename)
    {
        $csv = fopen($filename, 'w');
        
        // Write header
        fputcsv($csv, ['ID', 'Name', 'Code', 'State', 'Start Date', 'End Date']);
        
        // Get ALL courses efficiently
        $courses = Course::all();
        
        foreach ($courses as $course) {
            fputcsv($csv, [
                $course->id,
                $course->name,
                $course->course_code,
                $course->workflow_state,
                $course->start_at,
                $course->end_at
            ]);
        }
        
        fclose($csv);
        
        echo "Exported " . count($courses) . " courses to {$filename}\n";
    }
}
```

### Processing in Batches

```php
use CanvasLMS\Api\Submissions\Submission;

class GradingProcessor
{
    public function processAllSubmissions($assignmentId)
    {
        // Get all submissions efficiently
        $submissions = Submission::all([
            'assignment_id' => $assignmentId,
            'include' => ['user', 'submission_comments']
        ]);
        
        $processed = 0;
        $errors = [];
        
        foreach ($submissions as $submission) {
            try {
                $this->gradeSubmission($submission);
                $processed++;
                
                // Show progress every 10 items
                if ($processed % 10 === 0) {
                    echo "Processed {$processed} submissions...\n";
                }
            } catch (\Exception $e) {
                $errors[] = [
                    'submission_id' => $submission->id,
                    'error' => $e->getMessage()
                ];
            }
        }
        
        echo "Completed: {$processed} submissions processed\n";
        
        if (!empty($errors)) {
            echo "Errors: " . count($errors) . " submissions failed\n";
        }
    }
}
```

### Implementing "Load More" Button

```php
use CanvasLMS\Api\DiscussionTopics\DiscussionTopic;

class DiscussionFeed
{
    private $currentPage = 1;
    private $perPage = 10;
    
    public function loadMore()
    {
        $result = DiscussionTopic::paginate([
            'page' => $this->currentPage,
            'per_page' => $this->perPage,
            'order_by' => 'recent_activity'
        ]);
        
        $discussions = $result->getData();
        $hasMore = $result->hasNextPage();
        
        // Increment for next load
        if ($hasMore) {
            $this->currentPage++;
        }
        
        return [
            'discussions' => $discussions,
            'hasMore' => $hasMore,
            'totalLoaded' => ($this->currentPage - 1) * $this->perPage + count($discussions)
        ];
    }
}
```

## Performance Considerations

### Memory Usage

- **`get()`**: Minimal memory - only one page in memory
- **`all()`**: Higher memory - all items loaded into array
- **`paginate()`**: Minimal memory - only current page + metadata

### API Calls

- **`get()`**: 1 API call
- **`all()`**: N API calls (where N = total pages)
- **`paginate()`**: 1 API call per page requested

### Best Practices

1. **Use `get()` for**:
   - Dashboards showing recent items
   - Testing and development
   - Memory-constrained environments

2. **Use `all()` for**:
   - Data exports
   - Batch processing
   - Reports requiring complete datasets

3. **Use `paginate()` for**:
   - User interfaces with pagination
   - APIs that need to return pagination info
   - Progressive data loading

## Context-Aware Resources

Some resources automatically set context information when using pagination methods:

```php
use CanvasLMS\Api\Files\File;
use CanvasLMS\Api\ExternalTools\ExternalTool;

// Files default to user context
$files = File::get();    // Returns user's files with context set
$allFiles = File::all();  // All user's files with context set

// External Tools default to account context  
$tools = ExternalTool::get();   // Returns account tools with context set
$allTools = ExternalTool::all(); // All account tools with context set
```

## Relationship Methods and Pagination

**IMPORTANT:** Relationship methods on model instances (like `$course->assignments()`) return **ALL PAGES** for data completeness:

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Assignments\Assignment;

$course = Course::find(123);

// ✅ These return ALL items (all pages automatically fetched)
$assignments = $course->assignments();     // ALL assignments
$modules = $course->modules();            // ALL modules
$enrollments = $course->enrollments();    // ALL enrollments (could be thousands!)
$discussions = $course->discussionTopics(); // ALL discussions

// For memory efficiency with large datasets, use pagination directly:
Assignment::setCourse($course);
$paginated = Assignment::paginate(['per_page' => 50]);

// Process in batches
while ($paginated) {
    foreach ($paginated->getData() as $assignment) {
        // Process assignment
    }
    $paginated = $paginated->hasNextPage() ? $paginated->getNextPage() : null;
}
```

### Performance Considerations for Large Datasets

When working with resources that could have thousands of items:

```php
$course = Course::find(123);

// ⚠️ Be careful with these on large courses:
$enrollments = $course->enrollments(); // Could be 5000+ students!
$files = $course->files();            // Could be thousands of files!

// ✅ Better approach for large datasets:
Enrollment::setCourse($course);
$paginatedEnrollments = Enrollment::paginate(['per_page' => 100]);

// Process enrollments in memory-efficient batches
while ($paginatedEnrollments) {
    foreach ($paginatedEnrollments->getData() as $enrollment) {
        // Process enrollment
    }
    $paginatedEnrollments = $paginatedEnrollments->hasNextPage()
        ? $paginatedEnrollments->getNextPage()
        : null;
}
```

**Note:** The SDK includes built-in rate limiting and retry logic, so fetching all pages is safe from an API perspective. The main consideration is memory usage for very large datasets.

## Error Handling

All pagination methods include proper error handling:

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Exceptions\CanvasApiException;

try {
    $courses = Course::all();
} catch (CanvasApiException $e) {
    // Handle Canvas API errors
    echo "API Error: " . $e->getMessage();
    
    if ($e->getCode() === 401) {
        // Handle authentication error
    } elseif ($e->getCode() === 429) {
        // Handle rate limiting
    }
}
```

## Summary

The new pagination API in Canvas LMS Kit simplifies data retrieval with three clear, purposeful methods:

- **`get()`** - Quick, efficient first page retrieval
- **`all()`** - Complete data retrieval with automatic pagination
- **`paginate()`** - Full pagination control with metadata

Choose the right method for your use case and enjoy the simplified, intuitive API!