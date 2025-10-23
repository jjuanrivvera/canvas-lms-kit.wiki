# Canvas LMS PHP SDK

**Purpose:** Give PHP developers a smooth way to interact with Canvas LMS API

## Technologies
- PHP 8.1+ with strict_types
- Docker
- PHPUnit
- PHPStan (Level 6)
- PSR-12 Coding Standards
- PHP-CS-Fixer (automatic code formatting)
- Guzzle HTTP Client

## Key Features
- **Zero-Configuration Middleware** - Automatic retry and rate limiting out of the box
- **Context-Aware Configuration** - Support for multiple Canvas instances with isolated contexts
- **Environment Auto-Detection** - Automatic configuration from CANVAS_* environment variables
- **Active Record Pattern** - Intuitive object-oriented API for Canvas resources
- **Multi-Tenant Support** - Seamless switching between different Canvas environments
- **Masquerading Support** - Act as other users for admin and support operations
- **Raw URL Support** - Direct API calls to custom or undocumented Canvas endpoints
- **Comprehensive Logging** - PSR-3 compatible logging with activity tracking and security
- **Comprehensive Testing** - 2300+ tests with full coverage
- **Type Safety** - Full PHP 8.1+ type declarations with strict_types enforcement
- **Code Quality** - PHP-CS-Fixer integration for automatic PSR-12 compliance

## Quick Start

### Installation
```bash
composer require jjuanrivvera/canvas-lms-kit:^1.6.1
```

### Configuration

#### Basic Configuration
```php
<?php
use CanvasLMS\Config;

Config::setApiKey('your-canvas-api-key');
Config::setBaseUrl('https://your-canvas-instance.com');
Config::setAccountId(1); // Your Canvas account ID
```

#### Automatic Middleware Protection
```php
// No configuration needed - retry and rate limiting work automatically!
$course = Course::find(123); // Protected against failures and rate limits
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
Config::setMiddleware([
    'retry' => ['max_attempts' => 3],
    'rate_limit' => ['wait_on_limit' => true]
]);

Config::setContext('staging');
Config::setApiKey('staging-api-key');  
Config::setBaseUrl('https://staging.instructure.com');
Config::setMiddleware([
    'retry' => ['max_attempts' => 5],
    'rate_limit' => ['enabled' => false]
]);

// Switch between contexts
Config::setContext('production');
$course = Course::find(123); // Uses production config
```

### Basic Usage
```php
use CanvasLMS\Api\Courses\Course;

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

## Supported Canvas APIs

The SDK currently supports **45 Canvas API resources**:

### Core Course Management
- **Courses** - Full CRUD operations
- **Modules** - Content organization
- **Module Items** - Individual content items
- **Sections** - Course sections
- **Tabs** - Course navigation
- **Pages** - Wiki pages

### User & Enrollment
- **Users** - User management with self() pattern support
- **Enrollments** - Course enrollments
- **Admins** - Administrative roles
- **Accounts** - Account management

### Assessment & Grading
- **Assignments** - Assignment management
- **Quizzes** - Quiz creation
- **Quiz Submissions** - Student attempts
- **Submissions** - Assignment submissions
- **Submission Comments** - Feedback
- **Rubrics** - Grading criteria and assessment
- **Rubric Associations** - Link rubrics to assignments
- **Rubric Assessments** - Grade with rubrics
- **Gradebook History** - Grade change audit trail

### Learning Outcomes
- **Outcomes** - Learning objectives and competencies
- **Outcome Groups** - Hierarchical outcome organization
- **Outcome Results** - Student mastery tracking
- **Outcome Imports** - Bulk import from CSV

### Communication & Collaboration
- **Discussion Topics** - Forums and discussions
- **Announcements** - Course announcements extending DiscussionTopics
- **Groups** - Student groups and collaboration
- **Group Categories** - Organize and manage groups
- **Group Memberships** - Group member management
- **Conferences** - Web conferencing integration
- **Conversations** - Internal messaging system

### Tools & Integration
- **Files** - File uploads
- **External Tools** - LTI integrations
- **Feature Flags** - Toggle Canvas features
- **Module Assignment Overrides** - Custom dates
- **Calendar Events** - Event management
- **Appointment Groups** - Scheduling
- **Progress** - Async operation tracking
- **Content Migrations** - Import/export course content
- **Migration Issues** - Handle import problems
- **Course Reports** - Asynchronous report generation
- **Developer Keys** - OAuth API key management
- **Login API** - Multi-context authentication
- **Analytics** - Learning analytics data
- **Bookmarks** - User bookmark management
- **Brand Configs** - Theme management
- **MediaObjects** - Media files and captions

## Key Links
- **Repository:** https://github.com/jjuanrivvera/canvas-lms-kit
- **API Documentation:** https://jjuanrivvera.github.io/canvas-lms-kit/
- **Wiki Documentation:** https://github.com/jjuanrivvera/canvas-lms-kit/wiki
- **Issue Tracker:** [GitHub Issues](https://github.com/jjuanrivvera/canvas-lms-kit/issues)

## Navigation
- [Masquerading Guide](Masquerading-Guide) 🆕
- [Raw URL Support Guide](Raw-URL-Support-Guide)
- [Logging System Guide](Logging-System-Guide)
- [Pagination API Guide](Pagination-API-Guide) 
- [OAuth 2.0 Authentication Guide](OAuth-2.0-Authentication-Guide)
- [Implementation Examples](Implementation‐Examples)
- [Context Management Guide](Context-Management-Guide)
- [Middleware Configuration](Middleware-Configuration)
- [Architecture Overview](Architecture‐Overview)
- [Common Workflows](Common-Workflows)
- [Contributing Guidelines](Contributing‐Guidelines)