# Canvas LMS PHP Package

**Purpose:** Give PHP developers a smooth way to interact with Canvas LMS API

## Technologies
- PHP 8.1+
- Docker
- PHPUnit
- PHPStan (Level 6)
- PSR-12 Coding Standards

## Key Features
- **Context-Aware Configuration** - Support for multiple Canvas instances with isolated contexts
- **Environment Auto-Detection** - Automatic configuration from CANVAS_* environment variables
- **Active Record Pattern** - Intuitive object-oriented API for Canvas resources
- **Multi-Tenant Support** - Seamless switching between different Canvas environments
- **Comprehensive Testing** - Full test coverage with PHPUnit and context isolation

## Quick Start

### Installation
```bash
composer require jjuanrivvera/canvas-lms-kit
```

### Configuration

#### Basic Configuration
```php
<?php
use CanvasLmsKit\Config;

Config::setApiKey('your-canvas-api-key');
Config::setBaseUrl('https://your-canvas-instance.com/api/v1');
Config::setAccountId(1); // Your Canvas account ID
```

#### Environment-Based Configuration
```php
// Set environment variables:
// CANVAS_API_KEY=your-api-key
// CANVAS_BASE_URL=https://canvas.instructure.com
// CANVAS_ACCOUNT_ID=1

Config::autoDetect(); // Automatically loads from environment
```

#### Multi-Tenant Configuration
```php
// Configure multiple Canvas instances
Config::setContext('production');
Config::setApiKey('prod-api-key');
Config::setBaseUrl('https://prod.instructure.com');

Config::setContext('staging');
Config::setApiKey('staging-api-key');  
Config::setBaseUrl('https://staging.instructure.com');

// Switch between contexts
Config::setContext('production');
$course = Course::find(123); // Uses production config
```

### Basic Usage
```php
use CanvasLmsKit\Api\Courses\Course;

// Create a course
$course = Course::create([
    'name' => 'Introduction to PHP',
    'course_code' => 'PHP101'
]);

// Find a course
$course = Course::find(123);

// Update a course
$course->name = 'Advanced PHP';
$course->save();
```

## Minimum Viable Product (MVP) Resources

The package provides PHP classes for managing these Canvas LMS resources:

### ✅ **Completed Resources (7/10)**

1. **Courses** - Course creation and management
2. **Modules** - Course content organization  
3. **Module Items** - Individual content items within modules
4. **Users** - User management and enrollment
5. **Assignments** - Assignment handling and grading
6. **Tabs** - Course navigation tabs
7. **Quizzes** - Quiz creation and management

### 📋 **Planned Resources (3/10)**

8. **Admins** - Administrative user management
9. **Pages** - Course content pages
10. **Roles** - User role management

## Key Links
- **Repository:** https://github.com/jjuanrivvera/canvas-lms-kit
- **Documentation:** https://jjuanrivvera.github.io/canvas-lms-kit/
- **Project Board:** [GitHub Projects](https://github.com/jjuanrivvera/canvas-lms-kit/projects)

## Navigation
- [Implementation Examples](Implementation-Examples)
- [MVP Progress Tracking](MVP-Progress-Tracking)
- [Contributing Guidelines](Contributing-Guidelines)
- [Architecture Overview](Architecture-Overview)