# Raw URL Support Guide

## Overview

The Canvas LMS Kit provides raw URL support through the `Canvas` facade class, enabling direct API calls to arbitrary Canvas URLs. This feature is particularly useful for:

- Following pagination URLs returned by Canvas
- Calling custom or undocumented endpoints
- Processing webhook callbacks with embedded URLs
- Following URLs in API responses (e.g., file downloads)
- Accessing beta or experimental Canvas features
- Working with institution-specific custom endpoints

## Table of Contents

- [Basic Usage](#basic-usage)
- [HTTP Methods](#http-methods)
- [Authentication](#authentication)
- [Response Handling](#response-handling)
- [Security Features](#security-features)
- [Use Cases](#use-cases)
- [Advanced Examples](#advanced-examples)
- [Error Handling](#error-handling)
- [Best Practices](#best-practices)

## Basic Usage

The `Canvas` class provides static methods for making raw API calls:

```php
use CanvasLMS\Canvas;

// Simple GET request
$response = Canvas::get('/api/v1/courses');

// With query parameters
$response = Canvas::get('/api/v1/courses', [
    'query' => [
        'per_page' => 100,
        'include' => ['term', 'teachers']
    ]
]);
```

## HTTP Methods

All standard HTTP methods are supported:

### GET Requests

```php
// Fetch data
$courses = Canvas::get('/api/v1/courses');

// With query parameters
$filtered = Canvas::get('/api/v1/courses', [
    'query' => ['enrollment_state' => 'active']
]);
```

### POST Requests

```php
// Create a resource
$newCourse = Canvas::post('/api/v1/accounts/1/courses', [
    'course' => [
        'name' => 'New Course',
        'course_code' => 'CS101'
    ]
]);

// Simple data (sent as JSON)
$result = Canvas::post('/api/v1/courses/123/custom', [
    'key' => 'value'
]);
```

### PUT Requests

```php
// Update a resource
$updated = Canvas::put('/api/v1/courses/123', [
    'course' => [
        'name' => 'Updated Course Name'
    ]
]);
```

### DELETE Requests

```php
// Delete a resource
$result = Canvas::delete('/api/v1/courses/123/assignments/456');
```

### PATCH Requests

```php
// Partial update
$result = Canvas::patch('/api/v1/courses/123', [
    'course' => [
        'conclude' => true
    ]
]);
```

### Custom HTTP Methods

```php
// Any HTTP method using request()
$result = Canvas::request('/api/v1/courses/123', 'HEAD');
$result = Canvas::request('/api/v1/custom', 'OPTIONS');
```

## Authentication

Authentication is handled automatically based on your configuration:

### API Key Authentication

```php
Config::setApiKey('your-api-key');
Config::setBaseUrl('https://canvas.example.com/');

// Authentication header added automatically
$response = Canvas::get('/api/v1/users/self');
```

### OAuth Authentication

```php
Config::useOAuth();
Config::setOAuthToken('your-oauth-token');

// Bearer token added automatically
$response = Canvas::get('/api/v1/users/self');
```

### Skipping Authentication

For public endpoints that don't require authentication:

```php
$response = Canvas::get('/api/v1/public/courses', [
    'skipAuth' => true
]);
```

## Response Handling

### JSON Responses

JSON responses are automatically decoded to arrays:

```php
$courses = Canvas::get('/api/v1/courses');

// $courses is an array
foreach ($courses as $course) {
    echo $course['name'] . PHP_EOL;
}
```

### Non-JSON Responses

Non-JSON responses are returned as strings:

```php
// Download a file
$fileContent = Canvas::get('https://canvas.example.com/files/123/download');
file_put_contents('download.pdf', $fileContent);

// Get HTML content
$html = Canvas::get('/api/v1/courses/123/front_page.html');
```

### Response Type Detection

The SDK automatically detects the response type based on the `Content-Type` header:

```php
$response = Canvas::get($url);

// If Content-Type: application/json -> returns array
// If Content-Type: text/html -> returns string
// If Content-Type: application/pdf -> returns binary string
```

## Security Features

### Domain Validation

Only requests to the configured Canvas domain are allowed:

```php
Config::setBaseUrl('https://canvas.example.com/');

// ✅ Allowed - same domain
Canvas::get('https://canvas.example.com/api/v1/courses');

// ✅ Allowed - subdomain
Canvas::get('https://test.canvas.example.com/api/v1/courses');

// ❌ Rejected - different domain
Canvas::get('https://evil.com/api/v1/courses');
// Throws: CanvasApiException - Invalid domain
```

### HTTPS Enforcement

HTTPS is required for production environments:

```php
// ❌ Rejected in production
Canvas::get('http://canvas.example.com/api/v1/courses');
// Throws: CanvasApiException - Only HTTPS URLs allowed

// ✅ Allowed for localhost development
Config::setBaseUrl('http://localhost:3000/');
Canvas::get('http://localhost:3000/api/v1/courses');
```

### SSRF Prevention

The SDK validates URLs to prevent Server-Side Request Forgery attacks:

- Domain allowlisting
- Scheme validation (HTTPS only, except localhost)
- No internal network access

## Use Cases

### Following Pagination URLs

Canvas returns full URLs in Link headers for pagination:

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Canvas;

// Get first page with pagination
$result = Course::paginate(['per_page' => 10]);

// Follow pagination URLs
while ($nextUrl = $result->getNextUrl()) {
    $nextPageData = Canvas::get($nextUrl);
    
    // Process next page
    foreach ($nextPageData as $course) {
        echo $course['name'] . PHP_EOL;
    }
    
    // Update result for next iteration
    // Note: You'll need to parse Link headers for subsequent pages
    $result = new PaginatedResponse($response, $httpClient);
}
```

### Custom Endpoints

Access institution-specific or undocumented endpoints:

```php
// Institution-specific analytics endpoint
$analytics = Canvas::get('/api/v1/custom/analytics/usage', [
    'query' => [
        'start_date' => '2024-01-01',
        'end_date' => '2024-12-31'
    ]
]);

// Beta features
// Hypothetical beta endpoint example
$betaFeature = Canvas::get('/api/v1/beta/feature_status', [
    'query' => ['feature' => 'new_gradebook']
]);
```

### Webhook Processing

Process Canvas webhook payloads:

```php
// In your webhook handler
$payload = json_decode($request->getContent(), true);

// Follow resource URL from webhook
if (isset($payload['resource_url'])) {
    $resource = Canvas::get($payload['resource_url']);
    
    // Process the resource
    processResource($resource);
}

// Follow multiple URLs in webhook
foreach ($payload['affected_resources'] as $url) {
    $resource = Canvas::get($url);
    // Process each resource
}
```

### File Downloads

Download files directly from Canvas:

```php
use CanvasLMS\Api\Files\File;

// Get file metadata
$file = File::find(123);

// Download file content using the URL
$content = Canvas::get($file->url);

// Save to disk
file_put_contents($file->filename, $content);

// Or stream large files
$handle = fopen('large-file.zip', 'w');
$response = Canvas::get($file->url, [
    'sink' => $handle  // Guzzle option for streaming
]);
fclose($handle);
```

### Batch Operations

Perform batch operations using Canvas URLs:

```php
// Collect URLs from various sources
$urls = [
    '/api/v1/courses/123',
    '/api/v1/courses/456',
    '/api/v1/courses/789'
];

// Fetch all resources
$courses = [];
foreach ($urls as $url) {
    try {
        $courses[] = Canvas::get($url);
    } catch (CanvasApiException $e) {
        // Handle individual failures
        echo "Failed to fetch: $url\n";
    }
}
```

## Advanced Examples

### Following Redirects

Canvas sometimes returns redirect URLs:

```php
// Canvas might redirect file downloads
$finalContent = Canvas::get('/api/v1/files/123/download', [
    'allow_redirects' => [
        'max' => 5,
        'track_redirects' => true
    ]
]);
```

### Custom Headers

Add custom headers to requests:

```php
$response = Canvas::post('/api/v1/custom/webhook', $data, [
    'headers' => [
        'X-Webhook-Secret' => 'secret-key',
        'X-Custom-Header' => 'value'
    ]
]);
```

### Timeout Configuration

Set custom timeouts for long-running operations:

```php
$response = Canvas::get('/api/v1/courses/123/analytics/activity', [
    'timeout' => 120,  // 120 seconds
    'connect_timeout' => 10
]);
```

### Multipart Requests

The SDK automatically handles multipart encoding for nested data:

```php
// Automatically sent as multipart/form-data
$result = Canvas::post('/api/v1/courses/123/assignments', [
    'assignment' => [
        'name' => 'New Assignment',
        'points_possible' => 100,
        'submission_types' => ['online_text', 'online_upload']
    ]
]);
```

## Integration with Masquerading

The Raw URL support fully integrates with Canvas masquerading (v1.4.0+):

### Basic Masquerading with Raw URLs

```php
use CanvasLMS\Config;
use CanvasLMS\Canvas;

// Enable masquerading
Config::asUser(12345);

// All raw API calls now include as_user_id=12345
$courses = Canvas::get('/api/v1/courses');
$analytics = Canvas::get('/api/v1/users/self/page_views');

// The actual request includes: ?as_user_id=12345
```

### Following Pagination While Masquerading

```php
// Enable masquerading
Config::asUser(12345);

// Get first page of courses as user 12345
$response = Canvas::get('/api/v1/courses', [
    'query' => ['per_page' => 10]
]);

// Extract next page URL from Link header
if (isset($response['headers']['Link'])) {
    $links = parseLinkHeader($response['headers']['Link']);
    if (isset($links['next'])) {
        // This automatically includes as_user_id=12345
        $nextPage = Canvas::get($links['next']);
    }
}

// Stop masquerading
Config::stopMasquerading();
```

### Custom Endpoints with Masquerading

```php
// Masquerade for custom analytics
Config::asUser(456);

// Access custom Canvas endpoints as the user
$customData = Canvas::get('/api/v1/users/self/custom_data/my_app');
$analytics = Canvas::post('/api/v1/analytics/events', [
    'event_type' => 'page_view',
    'page' => '/courses/123'
]);

// Beta features accessed as the masqueraded user
$betaFeature = Canvas::get('/api/v1/beta/new_gradebook/courses/123');
```

### Multi-Context Masquerading

```php
// Configure contexts with different masquerade users
Config::setContext('student_view');
Config::asUser(111, 'student_view');

Config::setContext('ta_view');
Config::asUser(222, 'ta_view');

// Switch contexts for different perspectives
Config::setContext('student_view');
$studentData = Canvas::get('/api/v1/courses/123/assignments');

Config::setContext('ta_view');
$taData = Canvas::get('/api/v1/courses/123/assignments');

// Compare different user perspectives
$differences = array_diff_key($taData, $studentData);
```

## Error Handling

### Basic Error Handling

```php
use CanvasLMS\Exceptions\CanvasApiException;

try {
    $response = Canvas::get('/api/v1/courses/999999');
} catch (CanvasApiException $e) {
    echo "Error: " . $e->getMessage() . "\n";
    echo "Code: " . $e->getCode() . "\n";
    
    // Access Canvas error details
    $errors = $e->getErrors();
    foreach ($errors as $error) {
        echo "Canvas Error: " . $error['message'] . "\n";
    }
}
```

### Handling Specific Error Types

```php
use CanvasLMS\Exceptions\MissingApiKeyException;
use CanvasLMS\Exceptions\MissingBaseUrlException;

try {
    $response = Canvas::get('/api/v1/courses');
} catch (MissingApiKeyException $e) {
    // Configure API key
    Config::setApiKey('your-api-key');
} catch (MissingBaseUrlException $e) {
    // Configure base URL
    Config::setBaseUrl('https://canvas.example.com/');
} catch (CanvasApiException $e) {
    // Handle other Canvas API errors
    handleApiError($e);
}
```

### Rate Limit Handling

The SDK automatically handles rate limiting through middleware:

```php
// Rate limiting is handled automatically
// The SDK will throttle requests when approaching limits

// You can also check headers manually
$response = Canvas::get('/api/v1/courses');
// Check X-Rate-Limit-Remaining header in response
```

## Best Practices

### 1. Use Type-Safe Methods When Available

Prefer the SDK's type-safe methods over raw URLs when possible:

```php
// ✅ Preferred - type-safe, auto-completion, validation
use CanvasLMS\Api\Courses\Course;
$course = Course::find(123);

// ⚠️ Use only when necessary
$course = Canvas::get('/api/v1/courses/123');
```

### 2. Validate URLs from External Sources

When using URLs from webhooks or external sources:

```php
function processWebhookUrl($url) {
    // Validate URL format
    if (!filter_var($url, FILTER_VALIDATE_URL)) {
        throw new InvalidArgumentException('Invalid URL');
    }
    
    // Additional validation if needed
    $parsed = parse_url($url);
    if (!str_contains($parsed['host'], 'instructure.com')) {
        throw new InvalidArgumentException('Not a Canvas URL');
    }
    
    return Canvas::get($url);
}
```

### 3. Handle Response Types Appropriately

Check response types when the content type might vary:

```php
$response = Canvas::get($url);

if (is_array($response)) {
    // Handle JSON response
    processJsonData($response);
} else {
    // Handle non-JSON response
    processBinaryData($response);
}
```

### 4. Use Middleware Features

The raw URL support respects all configured middleware:

```php
// Configure middleware globally
Config::setMiddleware([
    new RateLimitMiddleware(),
    new RetryMiddleware(),
    new LoggingMiddleware($logger)
]);

// All Canvas:: calls will use the middleware
$response = Canvas::get('/api/v1/courses');
```

### 5. Cache Responses When Appropriate

For expensive or frequently accessed endpoints:

```php
class CanvasCache {
    private static $cache = [];
    
    public static function get($url, $ttl = 3600) {
        $key = md5($url);
        
        if (isset(self::$cache[$key]) && 
            self::$cache[$key]['expires'] > time()) {
            return self::$cache[$key]['data'];
        }
        
        $data = Canvas::get($url);
        
        self::$cache[$key] = [
            'data' => $data,
            'expires' => time() + $ttl
        ];
        
        return $data;
    }
}

// Use cached version
$courses = CanvasCache::get('/api/v1/courses');
```

### 6. Log Raw URL Usage

Track raw URL usage for debugging and monitoring:

```php
use Psr\Log\LoggerInterface;

class LoggedCanvas {
    private static LoggerInterface $logger;
    
    public static function get($url, $options = []) {
        self::$logger->info('Raw Canvas API call', [
            'url' => $url,
            'method' => 'GET'
        ]);
        
        try {
            $response = Canvas::get($url, $options);
            self::$logger->info('Successful response');
            return $response;
        } catch (\Exception $e) {
            self::$logger->error('Failed request', [
                'error' => $e->getMessage()
            ]);
            throw $e;
        }
    }
}
```

## Testing

### Unit Testing with Canvas Facade

```php
use PHPUnit\Framework\TestCase;
use CanvasLMS\Canvas;
use CanvasLMS\Interfaces\HttpClientInterface;

class MyCanvasTest extends TestCase {
    public function testRawUrlCall() {
        // Create mock HTTP client
        $mockClient = $this->createMock(HttpClientInterface::class);
        
        // Set up expectations
        $mockResponse = $this->createMock(ResponseInterface::class);
        $mockClient->expects($this->once())
            ->method('rawRequest')
            ->with('/api/v1/courses', 'GET', [])
            ->willReturn($mockResponse);
        
        // Inject mock client
        Canvas::setHttpClient($mockClient);
        
        // Make the call
        $result = Canvas::get('/api/v1/courses');
        
        // Assert expectations
        $this->assertNotNull($result);
        
        // Reset for other tests
        Canvas::setHttpClient(null);
    }
}
```

## Migration Guide

If you're migrating from direct HTTP calls to the Canvas facade:

### Before (Direct HTTP)

```php
$client = new \GuzzleHttp\Client();
$response = $client->request('GET', 'https://canvas.example.com/api/v1/courses', [
    'headers' => [
        'Authorization' => 'Bearer ' . $apiKey
    ]
]);
$courses = json_decode($response->getBody(), true);
```

### After (Canvas Facade)

```php
use CanvasLMS\Canvas;
use CanvasLMS\Config;

Config::setApiKey($apiKey);
Config::setBaseUrl('https://canvas.example.com/');

$courses = Canvas::get('/api/v1/courses');
```

Benefits of migration:
- Automatic authentication
- Consistent error handling
- Built-in rate limiting
- Response parsing
- Security validation
- Middleware support

## Troubleshooting

### Common Issues

**Issue: "URL domain does not match configured Canvas instance"**
```php
// Solution: Ensure the URL matches your configured domain
Config::setBaseUrl('https://correct-domain.instructure.com/');
```

**Issue: "Only HTTPS URLs are allowed"**
```php
// Solution: Use HTTPS URLs in production
// For local development, use localhost
Config::setBaseUrl('http://localhost:3000/'); // OK for localhost
```

**Issue: "Missing API key"**
```php
// Solution: Configure authentication before making calls
Config::setApiKey('your-api-key');
// OR
Config::useOAuth();
Config::setOAuthToken('your-token');
```

## See Also

- [Pagination API Guide](Pagination-API-Guide)
- [OAuth 2.0 Authentication Guide](OAuth-2.0-Authentication-Guide)
- [Middleware Configuration](Middleware-Configuration)
- [Context Management Guide](Context-Management-Guide)
- [Canvas API Documentation](https://canvas.instructure.com/doc/api/)