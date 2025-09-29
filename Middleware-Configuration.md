# Middleware Configuration

The Canvas LMS PHP SDK includes a powerful middleware system that provides automatic protection for all API calls. This guide covers the middleware configuration options and usage patterns.

## Overview

The SDK includes four built-in middleware components that work together to ensure reliable API communication:

1. **RetryMiddleware** - Automatically retries failed requests with exponential backoff
2. **RateLimitMiddleware** - Handles Canvas API rate limits using a leaky bucket algorithm
3. **LoggingMiddleware** - Logs requests and responses for debugging
4. **CacheMiddleware** - Caches API responses to reduce load (must be explicitly enabled)

## Default Behavior (Zero Configuration)

Out of the box, the SDK automatically applies sensible middleware defaults:

```php
use CanvasLMS\Api\Courses\Course;

// No setup needed - automatic protection!
$course = Course::find(123); // Automatically retried and rate limited
```

Default settings:
- **Retry**: 3 attempts with exponential backoff (1s, 2s, 4s delays)
- **Rate Limiting**: Respects Canvas rate limits, waits up to 30 seconds
- **Logging**: Enabled when a PSR-3 logger is configured

## Global Configuration

Configure middleware globally for all API calls:

```php
use CanvasLMS\Config;

Config::setMiddleware([
    'retry' => [
        'max_attempts' => 5,
        'delay' => 2000,           // Initial delay in milliseconds
        'multiplier' => 2,         // Exponential backoff multiplier
        'jitter' => true,          // Add randomness to prevent thundering herd
        'retry_on_status' => [500, 502, 503, 504, 403],
        'retry_on_timeout' => true,
    ],
    'rate_limit' => [
        'enabled' => true,
        'bucket_size' => 3000,     // Canvas default bucket size
        'leak_rate' => 50,         // Units leaked per second
        'min_remaining' => 100,    // Start throttling threshold
        'wait_on_limit' => true,   // Wait vs fail when limited
        'max_wait_time' => 60,     // Maximum seconds to wait
    ],
    'logging' => [
        'enabled' => true,
        'log_requests' => true,
        'log_responses' => true,
        'log_errors' => true,
        'log_timing' => true,
        'log_level' => 'info',
        'sanitize_fields' => ['password', 'token', 'api_key'],
        'max_body_length' => 1000,
    ],
]);
```

## Per-Context Configuration

Different middleware settings for different Canvas instances:

```php
// Production - Conservative settings
Config::setContext('production');
Config::setApiKey('prod-key');
Config::setBaseUrl('https://canvas.company.com');
Config::setMiddleware([
    'retry' => ['max_attempts' => 3, 'delay' => 1000],
    'rate_limit' => ['wait_on_limit' => true, 'max_wait_time' => 30],
    'logging' => ['enabled' => true, 'log_level' => 'warning'],
]);

// Development - Aggressive retry, detailed logging
Config::setContext('development');
Config::setApiKey('dev-key');
Config::setBaseUrl('https://dev.canvas.local');
Config::setMiddleware([
    'retry' => ['max_attempts' => 10, 'delay' => 100],
    'rate_limit' => ['enabled' => false],
    'logging' => ['enabled' => true, 'log_level' => 'debug'],
]);

// Test - Fail fast for CI/CD
Config::setContext('test');
Config::setApiKey('test-key');
Config::setBaseUrl('https://test.canvas.local');
Config::setMiddleware([
    'retry' => ['max_attempts' => 1],
    'rate_limit' => ['wait_on_limit' => false],
]);
```

## Middleware Details

### Retry Middleware

Handles transient failures with intelligent retry logic:

#### Configuration Options
- `max_attempts` (int): Maximum retry attempts (default: 3)
- `delay` (int): Initial delay in milliseconds (default: 1000)
- `multiplier` (float): Backoff multiplier (default: 2.0)
- `jitter` (bool): Add randomness to delays (default: true)
- `retry_on_status` (array): HTTP status codes to retry (default: [500, 502, 503, 504, 403])
- `retry_on_timeout` (bool): Retry on timeout errors (default: true)

#### Retry Strategy
- Exponential backoff: delay × multiplier^(attempt-1)
- Jitter adds ±25% randomness to prevent thundering herd
- Special handling for Canvas 403 rate limit errors
- Preserves original exception for debugging

### Rate Limit Middleware

Implements Canvas's leaky bucket algorithm:

#### Configuration Options
- `enabled` (bool): Enable/disable rate limiting (default: true)
- `bucket_size` (int): Maximum bucket capacity (default: 3000)
- `leak_rate` (float): Units leaked per second (default: 50)
- `min_remaining` (int): Throttle when below this threshold (default: 100)
- `wait_on_limit` (bool): Wait vs throw exception (default: true)
- `max_wait_time` (int): Maximum seconds to wait (default: 30)

#### How It Works
1. Pre-charges 50 units (Canvas default) before request
2. Tracks actual cost from `X-Request-Cost` header
3. Monitors `X-Rate-Limit-Remaining` header
4. Automatically throttles when approaching limits
5. Supports multiple buckets for different API tokens

### Logging Middleware

Provides comprehensive request/response logging:

#### Configuration Options
- `enabled` (bool): Enable/disable logging (default: true when logger provided)
- `log_requests` (bool): Log outgoing requests (default: true)
- `log_responses` (bool): Log incoming responses (default: true)
- `log_errors` (bool): Log errors (default: true)
- `log_timing` (bool): Log request duration (default: true)
- `log_level` (string): PSR-3 log level (default: 'info')
- `sanitize_fields` (array): Fields to redact (default: ['password', 'token', 'api_key'])
- `max_body_length` (int): Truncate large bodies (default: 1000)

#### Security Features
- Automatic sanitization of sensitive data
- Truncates large request/response bodies
- Redacts authorization headers
- Safe error message formatting

### Cache Middleware

The CacheMiddleware provides PSR-6/PSR-16 compliant caching for GET requests. It is **not enabled by default** and must be configured explicitly.

```php
use CanvasLMS\Cache\Adapters\InMemoryAdapter;
use CanvasLMS\Cache\Adapters\FileSystemAdapter;
use CanvasLMS\Cache\Adapters\APCuAdapter;

Config::setMiddleware([
    'cache' => [
        'adapter' => new FileSystemAdapter('/tmp/canvas-cache'),
        'ttl' => 3600,  // Default TTL in seconds
    ]
]);
```

#### Available Adapters

1. **InMemoryAdapter** - Caches within the current request only
   ```php
   'adapter' => new InMemoryAdapter()
   ```

2. **FileSystemAdapter** - Persists cache to disk
   ```php
   'adapter' => new FileSystemAdapter('/path/to/cache')
   ```

3. **APCuAdapter** - Uses shared memory (requires APCu extension)
   ```php
   'adapter' => new APCuAdapter()
   ```

#### TTL Strategy

The SDK applies intelligent TTL based on resource type:
- **Static resources** (accounts, roles, terms): 3600 seconds (1 hour)
- **Semi-static resources** (users, enrollments, sections): 900 seconds (15 minutes)
- **Dynamic resources** (assignments, modules, pages): 300 seconds (5 minutes)
- **Real-time resources** (grades, submissions, quiz submissions): 60 seconds or no cache

#### Per-Request Cache Control

```php
// Override TTL for specific request
$courses = Course::get(['cache_ttl' => 7200]); // 2 hour cache

// Disable cache for specific request
$grades = Grade::get(['cache' => false]); // Skip cache
```

## Common Configuration Patterns

### Batch Operations

Disable rate limiting for batch imports:

```php
Config::setMiddleware([
    'rate_limit' => ['enabled' => false],
    'retry' => ['max_attempts' => 5], // More retries for reliability
]);

// Perform batch operations
foreach ($items as $item) {
    Course::create($item);
}

// Restore normal settings
Config::setMiddleware([
    'rate_limit' => ['enabled' => true],
    'retry' => ['max_attempts' => 3],
]);
```

### Debugging Configuration

Enhanced logging for troubleshooting:

```php
Config::setMiddleware([
    'logging' => [
        'enabled' => true,
        'log_level' => 'debug',
        'log_timing' => true,
        'max_body_length' => 5000, // See more of the response
    ],
    'retry' => [
        'max_attempts' => 1, // No retries while debugging
    ],
]);
```

### High-Traffic Configuration

Optimized for high-volume API usage:

```php
Config::setMiddleware([
    'retry' => [
        'max_attempts' => 2,      // Fail faster
        'delay' => 500,           // Shorter initial delay
    ],
    'rate_limit' => [
        'min_remaining' => 500,   // More conservative threshold
        'wait_on_limit' => false, // Fail immediately when rate limited
    ],
    'logging' => [
        'enabled' => false,       // Disable logging for performance
    ],
]);
```

### Resilient Configuration

Maximum reliability for critical operations:

```php
Config::setMiddleware([
    'retry' => [
        'max_attempts' => 10,
        'delay' => 2000,
        'multiplier' => 1.5,      // Gentler backoff curve
        'retry_on_timeout' => true,
    ],
    'rate_limit' => [
        'wait_on_limit' => true,
        'max_wait_time' => 300,   // Wait up to 5 minutes
        'min_remaining' => 200,   // Very conservative
    ],
    'logging' => [
        'enabled' => true,
        'log_errors' => true,
        'log_level' => 'error',   // Only log problems
    ],
]);
```

## Disabling Middleware

### Disable Specific Middleware

```php
// Disable rate limiting only
Config::setMiddleware([
    'rate_limit' => ['enabled' => false],
]);

// Effectively disable retry (set to 1 attempt)
Config::setMiddleware([
    'retry' => ['max_attempts' => 1],
]);

// Disable logging
Config::setMiddleware([
    'logging' => ['enabled' => false],
]);
```

### Disable All Middleware

```php
// Not recommended for production!
Config::setMiddleware([
    'retry' => ['max_attempts' => 1],
    'rate_limit' => ['enabled' => false],
    'logging' => ['enabled' => false],
]);
```

## Custom Logger Integration

Use any PSR-3 compatible logger:

```php
use Monolog\Logger;
use Monolog\Handler\StreamHandler;

// Create logger
$logger = new Logger('canvas-api');
$logger->pushHandler(new StreamHandler('logs/canvas.log', Logger::INFO));

// Configure with custom logger
$httpClient = new HttpClient(null, $logger);

// Or globally via dependency injection
AbstractBaseApi::setApiClient($httpClient);
```

## Troubleshooting

### Rate Limit Issues

If experiencing rate limit errors:

1. Check your bucket size and leak rate match your Canvas instance
2. Increase `min_remaining` threshold for earlier throttling
3. Enable `wait_on_limit` to automatically wait
4. Consider implementing request queuing for batch operations

### Retry Storms

If retries are causing issues:

1. Reduce `max_attempts` for faster failure
2. Increase `delay` and `multiplier` for gentler backoff
3. Remove 403 from `retry_on_status` if rate limits should fail fast
4. Disable `retry_on_timeout` for time-sensitive operations

### Logging Performance

If logging impacts performance:

1. Increase `log_level` to reduce volume
2. Disable `log_requests` and `log_responses`
3. Reduce `max_body_length` to truncate earlier
4. Use asynchronous log handlers

## Best Practices

1. **Use defaults for most cases** - They're battle-tested and work well
2. **Configure per-environment** - Different settings for dev/staging/prod
3. **Monitor your limits** - Watch X-Rate-Limit-Remaining in responses
4. **Test failure scenarios** - Ensure your app handles middleware exceptions
5. **Log in development** - But consider performance in production
6. **Adjust gradually** - Start with defaults and tune based on metrics

## Navigation
- [← Implementation Examples](Implementation‐Examples)
- [Home →](Home)