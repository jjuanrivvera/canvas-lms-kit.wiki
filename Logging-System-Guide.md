# Logging System Guide

Canvas LMS Kit provides comprehensive logging capabilities to help you debug issues, monitor performance, and audit API operations. This guide covers all logging features introduced in v1.3.0.

## Table of Contents
- [Overview](#overview)
- [PSR-3 Logger Configuration](#psr-3-logger-configuration)
- [Activity Logging Trait](#activity-logging-trait)
- [Automatic Sensitive Data Sanitization](#automatic-sensitive-data-sanitization)
- [OAuth Token Logging](#oauth-token-logging)
- [Performance Monitoring](#performance-monitoring)
- [File Upload Progress Logging](#file-upload-progress-logging)
- [Pagination Metrics](#pagination-metrics)
- [Multi-Tenant Context Logging](#multi-tenant-context-logging)
- [Logger Integration Examples](#logger-integration-examples)
- [Best Practices](#best-practices)

## Overview

The Canvas LMS Kit logging system provides:

- **PSR-3 Compatibility**: Works with any PSR-3 compliant logger (Monolog, Symfony, Laravel, etc.)
- **Activity Logging**: Standardized logging for all API operations using `ActivityLoggingTrait`
- **Performance Tracking**: Automatic timing and performance metrics
- **Security**: Automatic sanitization of sensitive data in logs
- **Context Awareness**: Multi-tenant logging with isolated contexts
- **OAuth Integration**: Specialized logging for OAuth operations

## PSR-3 Logger Configuration

### Basic Logger Setup

```php
use CanvasLMS\Config;
use Psr\Log\LoggerInterface;

// Set any PSR-3 compatible logger
Config::setLogger($logger);
```

### Monolog Integration

```php
use Monolog\Logger;
use Monolog\Handler\StreamHandler;
use Monolog\Handler\RotatingFileHandler;
use Monolog\Formatter\JsonFormatter;

// Create a Monolog logger
$logger = new Logger('canvas-lms-kit');

// Add file handler
$fileHandler = new StreamHandler('logs/canvas-api.log', Logger::INFO);
$fileHandler->setFormatter(new JsonFormatter());
$logger->pushHandler($fileHandler);

// Add rotating file handler for production
$rotatingHandler = new RotatingFileHandler('logs/canvas-api.log', 7, Logger::INFO);
$logger->pushHandler($rotatingHandler);

// Configure Canvas SDK
Config::setLogger($logger);
```

### Laravel Integration

```php
use Illuminate\Support\Facades\Log;

// Use Laravel's logger
Config::setLogger(Log::channel('canvas'));
```

### Symfony Integration

```php
use Symfony\Component\DependencyInjection\ContainerInterface;

// Inject Symfony logger
Config::setLogger($container->get('logger'));
```

### Custom Logger

```php
class CustomLogger implements LoggerInterface
{
    public function info($message, array $context = []): void
    {
        // Custom logging implementation
        file_put_contents('custom.log', sprintf(
            "[%s] %s %s\n",
            date('Y-m-d H:i:s'),
            $message,
            json_encode($context)
        ), FILE_APPEND);
    }
    
    // Implement other PSR-3 methods...
}

Config::setLogger(new CustomLogger());
```

## Activity Logging Trait

The `ActivityLoggingTrait` provides standardized logging for all API operations.

### Automatic Usage

All API classes automatically use the Activity Logging Trait:

```php
use CanvasLMS\Api\Courses\Course;

// This operation is automatically logged
$course = Course::find(123);
```

**Log Output:**
```json
{
  "level": "info",
  "message": "Canvas API operation completed",
  "context": {
    "operation": "find",
    "class": "Course",
    "duration_ms": 245,
    "status": "success",
    "course_id": 123
  }
}
```

### Performance Logging

Operations are automatically categorized by performance:

```php
// Fast operation (< 1 second)
$course = Course::find(123);

// Moderate operation (1-5 seconds)
$courses = Course::fetchAll();

// Slow operation (> 5 seconds)
$allData = Course::all(); // Large dataset
```

**Log Output for Slow Operations:**
```json
{
  "level": "warning",
  "message": "Slow Canvas API operation detected",
  "context": {
    "operation": "all",
    "class": "Course",
    "duration_ms": 7500,
    "performance_category": "slow"
  }
}
```

### Error Logging

Failed operations are automatically logged:

```php
try {
    $course = Course::find(99999); // Non-existent course
} catch (Exception $e) {
    // Error is automatically logged
}
```

**Log Output:**
```json
{
  "level": "error",
  "message": "Canvas API operation failed",
  "context": {
    "operation": "find",
    "class": "Course",
    "error": "Course not found",
    "course_id": 99999,
    "duration_ms": 150
  }
}
```

## Automatic Sensitive Data Sanitization

The logging system automatically sanitizes sensitive fields to prevent credential exposure.

### Default Sanitized Fields

- `password`
- `api_key`
- `access_token`
- `refresh_token`
- `client_secret`
- `authorization`

### Custom Sanitization

```php
use CanvasLMS\Traits\ActivityLoggingTrait;

class MyApiClass
{
    use ActivityLoggingTrait;
    
    protected function sanitizeContext(array $context): array
    {
        $sensitiveFields = [
            'password', 'api_key', 'access_token', 'refresh_token',
            'client_secret', 'authorization', 'ssn', 'credit_card'
        ];
        
        return $this->sanitizeSensitiveFields($context, $sensitiveFields);
    }
}
```

### Sanitization Example

**Before Sanitization:**
```php
$context = [
    'user_data' => [
        'name' => 'John Doe',
        'password' => 'secret123',
        'api_key' => 'sk_live_abcd1234'
    ]
];
```

**After Sanitization:**
```json
{
  "user_data": {
    "name": "John Doe",
    "password": "[REDACTED]",
    "api_key": "[REDACTED]"
  }
}
```

## OAuth Token Logging

OAuth operations have specialized logging with enhanced security:

```php
use CanvasLMS\Auth\OAuth;

// OAuth operations are automatically logged
$tokens = OAuth::exchangeCode('authorization_code', 'client_id', 'client_secret');
```

**Log Output:**
```json
{
  "level": "info",
  "message": "OAuth operation completed",
  "context": {
    "operation": "token_exchange",
    "client_id": "your_client_id",
    "grant_type": "authorization_code",
    "duration_ms": 892,
    "status": "success",
    "access_token": "[REDACTED]",
    "refresh_token": "[REDACTED]"
  }
}
```

### OAuth Error Logging

```php
try {
    $tokens = OAuth::refreshToken('invalid_refresh_token');
} catch (Exception $e) {
    // OAuth errors are logged with security context
}
```

**Log Output:**
```json
{
  "level": "error",
  "message": "OAuth operation failed",
  "context": {
    "operation": "token_refresh",
    "error": "invalid_grant",
    "error_description": "The provided authorization grant is invalid",
    "duration_ms": 456
  }
}
```

## Performance Monitoring

### Timing Categories

Operations are automatically categorized:

- **Fast** (< 1 second): `info` level
- **Moderate** (1-5 seconds): `info` level with performance note  
- **Slow** (> 5 seconds): `warning` level

```php
// Configure performance thresholds (optional)
Config::setMiddleware([
    'logging' => [
        'performance_thresholds' => [
            'fast' => 1000,     // < 1 second
            'moderate' => 5000, // 1-5 seconds
            'slow' => 5000      // > 5 seconds
        ]
    ]
]);
```

### Performance Alerts

```php
use CanvasLMS\Api\Courses\Course;

// This triggers a performance warning if > 5 seconds
$courses = Course::all(); // Large dataset operation
```

## File Upload Progress Logging

The 3-step Canvas file upload process is fully logged:

```php
use CanvasLMS\Api\Files\File;

$file = File::upload('/path/to/file.pdf', [
    'name' => 'Assignment Instructions',
    'parent_folder_id' => 123
]);
```

**Log Output:**
```json
[
  {
    "level": "info",
    "message": "File upload step initiated",
    "context": {
      "step": 1,
      "operation": "request_upload_token",
      "filename": "file.pdf",
      "size_bytes": 2048576
    }
  },
  {
    "level": "info", 
    "message": "File upload step completed",
    "context": {
      "step": 2,
      "operation": "upload_to_s3",
      "filename": "file.pdf",
      "duration_ms": 1250
    }
  },
  {
    "level": "info",
    "message": "File upload completed successfully",
    "context": {
      "step": 3,
      "operation": "confirm_upload",
      "file_id": 456789,
      "total_duration_ms": 2100
    }
  }
]
```

## Pagination Metrics

Pagination operations are logged with performance metrics:

```php
use CanvasLMS\Api\Courses\Course;

// Paginated requests are logged
$result = Course::paginate(['per_page' => 50]);
```

**Log Output:**
```json
{
  "level": "info",
  "message": "Pagination operation completed",
  "context": {
    "operation": "paginate",
    "class": "Course",
    "page_size": 50,
    "total_pages": 12,
    "total_items": 573,
    "current_page": 1,
    "duration_ms": 340
  }
}
```

### Auto-fetch All Pages Logging

```php
// Fetching all pages is logged with progress
$allCourses = Course::all();
```

**Log Output:**
```json
[
  {
    "level": "info",
    "message": "Auto-pagination started",
    "context": {
      "operation": "fetch_all_pages",
      "class": "Course",
      "estimated_pages": 12
    }
  },
  {
    "level": "info",
    "message": "Auto-pagination progress",
    "context": {
      "pages_fetched": 5,
      "total_pages": 12,
      "progress_percent": 41.7,
      "duration_ms": 2100
    }
  },
  {
    "level": "info",
    "message": "Auto-pagination completed",
    "context": {
      "total_pages_fetched": 12,
      "total_items": 573,
      "total_duration_ms": 5200
    }
  }
]
```

## Multi-Tenant Context Logging

Context-aware logging for multi-tenant applications:

```php
// Production context
Config::setContext('production');
Config::setLogger($prodLogger);

$course = Course::find(123);
// Logs include context: "production"

// Staging context  
Config::setContext('staging');
Config::setLogger($stagingLogger);

$course = Course::find(123);
// Logs include context: "staging"
```

**Log Output with Context:**
```json
{
  "level": "info",
  "message": "Canvas API operation completed",
  "context": {
    "canvas_context": "production",
    "operation": "find",
    "class": "Course",
    "course_id": 123,
    "base_url": "https://prod.instructure.com"
  }
}
```

## Logger Integration Examples

### Production Setup with Monolog

```php
use Monolog\Logger;
use Monolog\Handler\RotatingFileHandler;
use Monolog\Handler\SlackWebhookHandler;
use Monolog\Formatter\JsonFormatter;
use Monolog\Processor\IntrospectionProcessor;

// Create production logger
$logger = new Logger('canvas-production');

// Add rotating file handler
$fileHandler = new RotatingFileHandler('logs/canvas-api.log', 30, Logger::INFO);
$fileHandler->setFormatter(new JsonFormatter());
$logger->pushHandler($fileHandler);

// Add Slack alerts for errors
$slackHandler = new SlackWebhookHandler($webhookUrl, '#alerts', 'Canvas-Bot', Logger::ERROR);
$logger->pushHandler($slackHandler);

// Add context processors
$logger->pushProcessor(new IntrospectionProcessor());

// Configure SDK
Config::setLogger($logger);
```

### Development Setup

```php
use Monolog\Logger;
use Monolog\Handler\StreamHandler;
use Monolog\Handler\BrowserConsoleHandler;

// Create development logger
$logger = new Logger('canvas-dev');

// Log to console and file
$logger->pushHandler(new StreamHandler('php://stdout', Logger::DEBUG));
$logger->pushHandler(new BrowserConsoleHandler(Logger::DEBUG));

Config::setLogger($logger);
```

### Testing Setup

```php
use Monolog\Logger;
use Monolog\Handler\TestHandler;

// Create test logger
$logger = new Logger('canvas-test');
$testHandler = new TestHandler();
$logger->pushHandler($testHandler);

Config::setLogger($logger);

// Run tests...

// Assert logs
$this->assertTrue($testHandler->hasInfoThatContains('Canvas API operation completed'));
```

## Best Practices

### 1. Use Appropriate Log Levels

```php
// ✅ Good: Use appropriate levels
$logger->info('Normal operation completed');
$logger->warning('Slow operation detected');
$logger->error('Operation failed');
$logger->debug('Detailed debugging information');

// ❌ Bad: Using wrong levels
$logger->error('Normal operation completed'); // Too severe
$logger->debug('Critical failure occurred'); // Too low
```

### 2. Structured Logging

```php
// ✅ Good: Structured context
$logger->info('Course created', [
    'course_id' => $course->getId(),
    'course_name' => $course->getName(),
    'created_by' => $user->getId(),
    'duration_ms' => $duration
]);

// ❌ Bad: Unstructured message
$logger->info("Course {$course->getName()} created by user {$user->getId()}");
```

### 3. Sensitive Data Handling

```php
// ✅ Good: Sanitize sensitive data
$context = $this->sanitizeContext([
    'user_id' => 123,
    'password' => 'secret', // Will be redacted
    'email' => 'user@example.com'
]);

// ❌ Bad: Logging raw sensitive data
$logger->info('User login', [
    'password' => $plainPassword, // Security risk!
    'api_key' => $apiKey // Security risk!
]);
```

### 4. Performance Monitoring

```php
// ✅ Good: Monitor performance-critical operations
$startTime = microtime(true);

try {
    $result = Course::fetchAll();
    $this->logActivity('fetch_all', 'success', ['duration_ms' => $duration]);
} catch (Exception $e) {
    $this->logActivity('fetch_all', 'error', ['error' => $e->getMessage()]);
}

// ❌ Bad: No performance tracking
$result = Course::fetchAll(); // No visibility into performance
```

### 5. Multi-Tenant Context

```php
// ✅ Good: Include context in multi-tenant setups
Config::setContext('client-abc');
$logger->info('Operation started', [
    'tenant' => 'client-abc',
    'operation' => 'sync_courses'
]);

// ❌ Bad: No tenant identification
$logger->info('Operation started'); // Can't identify which tenant
```

### 6. Error Context

```php
// ✅ Good: Rich error context
try {
    $course = Course::find($id);
} catch (CanvasApiException $e) {
    $logger->error('Course lookup failed', [
        'course_id' => $id,
        'error_code' => $e->getCode(),
        'error_message' => $e->getMessage(),
        'request_id' => $e->getRequestId(),
        'user_id' => $currentUser->getId()
    ]);
}

// ❌ Bad: Minimal error context
try {
    $course = Course::find($id);
} catch (Exception $e) {
    $logger->error($e->getMessage()); // Not enough context
}
```

### 7. Log Rotation and Retention

```php
// ✅ Good: Rotate logs to prevent disk space issues
$rotatingHandler = new RotatingFileHandler(
    'logs/canvas-api.log',
    30,        // Keep 30 days
    Logger::INFO
);

// ❌ Bad: Single file grows indefinitely
$handler = new StreamHandler('logs/canvas-api.log'); // Will grow forever
```

---

## Related Documentation

- [Middleware Configuration](Middleware-Configuration)
- [OAuth 2.0 Authentication Guide](OAuth-2.0-Authentication-Guide)
- [Architecture Overview](Architecture-Overview)
- [Implementation Examples](Implementation-Examples)