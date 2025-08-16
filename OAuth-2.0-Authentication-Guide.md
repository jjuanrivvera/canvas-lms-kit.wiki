# OAuth 2.0 Authentication Guide

## Table of Contents
- [Overview](#overview)
- [Why Use OAuth 2.0?](#why-use-oauth-20)
- [Prerequisites](#prerequisites)
- [Canvas OAuth Application Setup](#canvas-oauth-application-setup)
- [Basic OAuth Flow](#basic-oauth-flow)
- [Advanced Configuration](#advanced-configuration)
- [Token Management](#token-management)
- [Environment Variables](#environment-variables)
- [Multi-Context OAuth](#multi-context-oauth)
- [Security Best Practices](#security-best-practices)
- [Error Handling](#error-handling)
- [Migration from API Keys](#migration-from-api-keys)
- [Troubleshooting](#troubleshooting)
- [API Reference](#api-reference)

## Overview

Canvas LMS Kit now provides comprehensive OAuth 2.0 support, enabling user-specific authentication with Canvas LMS. This implementation follows the OAuth 2.0 authorization code flow as specified by Canvas and includes automatic token refresh, multi-context support, and seamless integration with the existing SDK architecture.

### Key Features

- ✅ **Complete OAuth 2.0 Flow** - Authorization, token exchange, refresh, and revocation
- ✅ **Automatic Token Refresh** - Tokens refresh automatically before expiration
- ✅ **Multi-Context Support** - Different OAuth apps for different Canvas instances
- ✅ **Environment Variable Support** - 12-factor app compliant configuration
- ✅ **Backward Compatible** - Existing API key authentication still works
- ✅ **Session Token Support** - Access Canvas web features not available via API
- ✅ **Middleware Integration** - Automatic retry on 401 with refreshed token

## Why Use OAuth 2.0?

### API Keys vs OAuth 2.0

| Feature | API Key | OAuth 2.0 |
|---------|---------|-----------|
| **User Context** | Single user (key owner) | Any Canvas user |
| **Permissions** | Fixed (key owner's permissions) | User-specific permissions |
| **Token Expiry** | Never expires | 1-hour expiry (auto-refresh) |
| **User Consent** | Not required | Explicit user consent |
| **Revocation** | Manual | User or app can revoke |
| **Security** | Long-lived token | Short-lived with refresh |
| **Use Case** | Server-to-server | User-facing applications |

### When to Use OAuth 2.0

Use OAuth when you need:
- User-specific data access
- User consent for data access
- Enhanced security with short-lived tokens
- Integration with Canvas permission system
- Multi-user application support
- Canvas LTI tool integration

## Prerequisites

### 1. Canvas Developer Key

You need a Canvas developer key (OAuth application) configured in your Canvas instance:

1. **Navigate to Admin → Developer Keys**
2. **Click "+ Developer Key" → "+ API Key"**
3. **Configure your application:**
   - **Key Name**: Your application name
   - **Redirect URI**: `https://yourapp.com/oauth/callback`
   - **Key Settings**: Configure scopes if needed
   - **Enforcement**: Set to "ON" when ready

### 2. Required Information

After creating the developer key, you'll have:
- **Client ID**: Displayed in the Details column
- **Client Secret**: Click "Show Key" to reveal
- **Redirect URI**: The URL you configured

## Canvas OAuth Application Setup

### Step-by-Step Canvas Configuration

1. **Access Developer Keys**
   ```
   Canvas Admin → Developer Keys → + Developer Key → + API Key
   ```

2. **Basic Configuration**
   ```yaml
   Key Name: "My Canvas Application"
   Owner Email: "admin@example.com"
   Redirect URIs: 
     - https://myapp.com/oauth/callback
     - https://localhost:8000/oauth/callback  # For development
   ```

3. **Scopes Configuration** (Optional)
   
   Canvas supports granular scopes for API access:
   ```yaml
   # Example scopes
   - url:GET|/api/v1/courses
   - url:GET|/api/v1/users/:user_id/courses
   - url:POST|/api/v1/courses/:course_id/assignments
   ```

4. **Tool Configuration** (For LTI Tools)
   ```yaml
   LTI Advantage Settings:
     - Target Link URI: https://myapp.com/lti/launch
     - OpenID Connect Initiation URL: https://myapp.com/lti/login
     - Public JWK URL: https://myapp.com/.well-known/jwks.json
   ```

5. **Enable the Key**
   - Set **State** to "ON"
   - Copy the **Client ID** (numeric value)
   - Click **Show Key** to get the **Client Secret**

## Basic OAuth Flow

### Complete Implementation Example

```php
<?php
require 'vendor/autoload.php';

use CanvasLMS\Config;
use CanvasLMS\Auth\OAuth;
use CanvasLMS\Api\Courses\Course;

// 1. Configure OAuth Application
Config::setOAuthClientId('10000000000001');  // Your Canvas client ID
Config::setOAuthClientSecret('abcdef123456...'); // Your Canvas client secret
Config::setOAuthRedirectUri('https://myapp.com/oauth/callback');
Config::setBaseUrl('https://canvas.instructure.com');

// 2. Authorization Request (login.php)
session_start();
$state = bin2hex(random_bytes(16));
$_SESSION['oauth_state'] = $state;

$authUrl = OAuth::getAuthorizationUrl([
    'state' => $state,
    'scope' => 'url:GET|/api/v1/courses url:GET|/api/v1/users/*'
]);

header('Location: ' . $authUrl);
exit;
```

### Callback Handler

```php
// 3. Handle OAuth Callback (oauth/callback.php)
session_start();

// Verify state for CSRF protection
if (!isset($_GET['state']) || $_GET['state'] !== $_SESSION['oauth_state']) {
    die('Invalid state parameter');
}

// Check for errors from Canvas
if (isset($_GET['error'])) {
    die('Authorization failed: ' . $_GET['error_description']);
}

try {
    // Exchange authorization code for tokens
    $tokenData = OAuth::exchangeCode($_GET['code']);
    
    // Store tokens securely (example using session)
    $_SESSION['oauth_token'] = $tokenData['access_token'];
    $_SESSION['oauth_refresh_token'] = $tokenData['refresh_token'];
    $_SESSION['oauth_expires_at'] = time() + $tokenData['expires_in'];
    $_SESSION['canvas_user'] = $tokenData['user'];
    
    // Switch to OAuth authentication mode
    Config::useOAuth();
    
    // Redirect to application
    header('Location: /dashboard');
    exit;
    
} catch (\Exception $e) {
    die('Token exchange failed: ' . $e->getMessage());
}
```

### Using OAuth in Your Application

```php
// 4. Use OAuth Tokens (dashboard.php)
session_start();

// Restore tokens from session
Config::setOAuthToken($_SESSION['oauth_token']);
Config::setOAuthRefreshToken($_SESSION['oauth_refresh_token']);
Config::setOAuthExpiresAt($_SESSION['oauth_expires_at']);
Config::useOAuth();

// SDK automatically handles token refresh!
try {
    $courses = Course::fetchAll();
    
    foreach ($courses as $course) {
        echo "Course: {$course->name}<br>";
    }
    
    // Check if token was refreshed
    if (Config::getOAuthToken() !== $_SESSION['oauth_token']) {
        // Update stored tokens
        $_SESSION['oauth_token'] = Config::getOAuthToken();
        $_SESSION['oauth_expires_at'] = Config::getOAuthExpiresAt();
    }
    
} catch (MissingOAuthTokenException $e) {
    // Token expired and refresh failed
    header('Location: /login');
    exit;
}
```

## Advanced Configuration

### OAuth with Custom Scopes

Canvas supports URL-based scopes for granular permissions:

```php
$authUrl = OAuth::getAuthorizationUrl([
    'state' => $state,
    'scope' => implode(' ', [
        'url:GET|/api/v1/courses',
        'url:GET|/api/v1/users/:user_id/profile',
        'url:POST|/api/v1/courses/:course_id/assignments',
        'url:PUT|/api/v1/courses/:course_id/assignments/:id',
        'url:DELETE|/api/v1/courses/:course_id/assignments/:id'
    ])
]);
```

### Force Re-authentication

```php
$authUrl = OAuth::getAuthorizationUrl([
    'state' => $state,
    'force_login' => '1',  // Force user to re-enter credentials
    'unique_id' => 'user@example.com'  // Pre-fill username
]);
```

### Purpose Parameter (User-Friendly Token Description)

```php
$authUrl = OAuth::getAuthorizationUrl([
    'state' => $state,
    'purpose' => 'Grade Management Tool - Spring 2024'  // Shown to user
]);
```

## Token Management

### Automatic Token Refresh

The SDK automatically refreshes expired tokens:

```php
// Configure tokens
Config::setOAuthToken($accessToken);
Config::setOAuthRefreshToken($refreshToken);
Config::setOAuthExpiresAt($expiresAt);
Config::useOAuth();

// SDK checks expiration before each request
$courses = Course::fetchAll(); // Token refreshed automatically if needed
```

### Manual Token Refresh

```php
try {
    $newTokenData = OAuth::refreshToken();
    
    // Update stored tokens
    $accessToken = $newTokenData['access_token'];
    $expiresAt = time() + $newTokenData['expires_in'];
    
    // Note: Canvas does NOT return a new refresh token
    
} catch (OAuthRefreshFailedException $e) {
    // Refresh failed - user needs to re-authenticate
    header('Location: /login');
}
```

### Token Revocation

```php
// Revoke current access token
OAuth::revokeToken();

// Revoke and end all Canvas web sessions
$result = OAuth::revokeToken(true);

// Handle SSO logout if configured
if (isset($result['forward_url'])) {
    header('Location: ' . $result['forward_url']);
}
```

### Session Tokens (Web Features)

Access Canvas web features not available via API:

```php
// Get a session URL for web-only features
$sessionUrl = OAuth::getSessionToken('/courses/123/quizzes/456');

// Redirect user or embed in iframe
header('Location: ' . $sessionUrl);
```

## Environment Variables

### Configuration via Environment

Perfect for Docker, Kubernetes, and cloud deployments:

```bash
# .env file or environment variables
CANVAS_BASE_URL=https://canvas.instructure.com
CANVAS_OAUTH_CLIENT_ID=10000000000001
CANVAS_OAUTH_CLIENT_SECRET=abcdef123456...
CANVAS_OAUTH_REDIRECT_URI=https://myapp.com/oauth/callback
CANVAS_AUTH_MODE=oauth

# Optional: Existing tokens (for resuming sessions)
CANVAS_OAUTH_TOKEN=existing_access_token
CANVAS_OAUTH_REFRESH_TOKEN=existing_refresh_token
```

```php
// Automatically detect and configure
Config::autoDetectFromEnvironment();

// Ready to use with OAuth!
$courses = Course::fetchAll();
```

### Docker Compose Example

```yaml
version: '3.8'
services:
  app:
    image: myapp:latest
    environment:
      CANVAS_BASE_URL: ${CANVAS_BASE_URL}
      CANVAS_OAUTH_CLIENT_ID: ${CANVAS_OAUTH_CLIENT_ID}
      CANVAS_OAUTH_CLIENT_SECRET: ${CANVAS_OAUTH_CLIENT_SECRET}
      CANVAS_OAUTH_REDIRECT_URI: https://myapp.com/oauth/callback
      CANVAS_AUTH_MODE: oauth
```

## Multi-Context OAuth

### Different OAuth Apps per Canvas Instance

```php
// Production Canvas with OAuth
Config::setContext('production');
Config::setBaseUrl('https://canvas.instructure.com', 'production');
Config::setOAuthClientId('10000000000001', 'production');
Config::setOAuthClientSecret('prod_secret', 'production');
Config::useOAuth('production');

// Test Canvas with API Key
Config::setContext('test');
Config::setBaseUrl('https://test.instructure.com', 'test');
Config::setApiKey('test_api_key', 'test');
Config::useApiKey('test');

// Switch contexts as needed
Config::setContext('production');
$prodCourses = Course::fetchAll(); // Uses OAuth

Config::setContext('test');
$testCourses = Course::fetchAll(); // Uses API key
```

### Per-Tenant OAuth Configuration

```php
class CanvasService {
    public function configureForTenant(string $tenantId, array $config): void {
        Config::setContext($tenantId);
        Config::setBaseUrl($config['canvas_url'], $tenantId);
        
        if ($config['auth_type'] === 'oauth') {
            Config::setOAuthClientId($config['client_id'], $tenantId);
            Config::setOAuthClientSecret($config['client_secret'], $tenantId);
            Config::setOAuthRedirectUri($config['redirect_uri'], $tenantId);
            Config::useOAuth($tenantId);
        } else {
            Config::setApiKey($config['api_key'], $tenantId);
            Config::useApiKey($tenantId);
        }
    }
    
    public function getCoursesForTenant(string $tenantId): array {
        Config::setContext($tenantId);
        return Course::fetchAll();
    }
}
```

## Security Best Practices

### 1. State Parameter (CSRF Protection)

Always use a state parameter to prevent CSRF attacks:

```php
// Generate cryptographically secure state
$state = bin2hex(random_bytes(32));
$_SESSION['oauth_state'] = $state;

$authUrl = OAuth::getAuthorizationUrl(['state' => $state]);

// Verify on callback
if ($_GET['state'] !== $_SESSION['oauth_state']) {
    throw new SecurityException('Invalid state - possible CSRF attack');
}
```

### 2. Secure Token Storage

Never store tokens in:
- ❌ Cookies (unless encrypted and httpOnly)
- ❌ Local storage (XSS vulnerable)
- ❌ URL parameters
- ❌ Client-side JavaScript

Recommended storage:
- ✅ Server-side sessions
- ✅ Encrypted database
- ✅ Secure key management service (AWS KMS, HashiCorp Vault)

```php
// Example: Encrypted database storage
class TokenStorage {
    private $encryptionKey;
    
    public function store(int $userId, array $tokenData): void {
        $encrypted = openssl_encrypt(
            json_encode($tokenData),
            'AES-256-CBC',
            $this->encryptionKey,
            0,
            $iv = openssl_random_pseudo_bytes(16)
        );
        
        $this->db->insert('oauth_tokens', [
            'user_id' => $userId,
            'encrypted_data' => base64_encode($iv . $encrypted),
            'expires_at' => date('Y-m-d H:i:s', $tokenData['expires_at'])
        ]);
    }
    
    public function retrieve(int $userId): ?array {
        $row = $this->db->fetchOne(
            'SELECT * FROM oauth_tokens WHERE user_id = ? AND expires_at > NOW()',
            [$userId]
        );
        
        if (!$row) {
            return null;
        }
        
        $data = base64_decode($row['encrypted_data']);
        $iv = substr($data, 0, 16);
        $encrypted = substr($data, 16);
        
        $decrypted = openssl_decrypt(
            $encrypted,
            'AES-256-CBC',
            $this->encryptionKey,
            0,
            $iv
        );
        
        return json_decode($decrypted, true);
    }
}
```

### 3. HTTPS Only

Always use HTTPS in production:

```php
// Force HTTPS in production
if ($_SERVER['REQUEST_SCHEME'] !== 'https' && $_ENV['APP_ENV'] === 'production') {
    header('Location: https://' . $_SERVER['HTTP_HOST'] . $_SERVER['REQUEST_URI']);
    exit;
}
```

### 4. Token Scope Minimization

Request only the scopes you need:

```php
// Bad: Requesting all permissions
$scope = '*';

// Good: Specific scopes only
$scope = 'url:GET|/api/v1/courses url:GET|/api/v1/users/self/profile';
```

### 5. Regular Token Rotation

Implement token rotation for enhanced security:

```php
class TokenRotation {
    public function shouldRotate(int $expiresAt): bool {
        // Rotate if token is older than 30 minutes
        return (time() - ($expiresAt - 3600)) > 1800;
    }
    
    public function rotateIfNeeded(string $refreshToken): void {
        if ($this->shouldRotate(Config::getOAuthExpiresAt())) {
            OAuth::refreshToken();
            $this->storeNewTokens();
        }
    }
}
```

## Error Handling

### OAuth-Specific Exceptions

```php
use CanvasLMS\Exceptions\MissingOAuthTokenException;
use CanvasLMS\Exceptions\OAuthTokenExpiredException;
use CanvasLMS\Exceptions\OAuthRefreshFailedException;

try {
    $courses = Course::fetchAll();
    
} catch (MissingOAuthTokenException $e) {
    // No token configured
    header('Location: /login');
    exit;
    
} catch (OAuthTokenExpiredException $e) {
    // Token expired and couldn't be refreshed
    header('Location: /login?reason=expired');
    exit;
    
} catch (OAuthRefreshFailedException $e) {
    // Refresh token is invalid
    error_log('Token refresh failed: ' . $e->getMessage());
    header('Location: /login?reason=refresh_failed');
    exit;
}
```

### Canvas OAuth Error Responses

Handle Canvas-specific OAuth errors:

```php
// Authorization errors
if (isset($_GET['error'])) {
    switch ($_GET['error']) {
        case 'access_denied':
            // User denied authorization
            $message = 'You denied access to Canvas';
            break;
            
        case 'invalid_scope':
            // Requested invalid scopes
            $message = 'Invalid permissions requested';
            break;
            
        case 'invalid_request':
            // Malformed request
            $message = 'Invalid authorization request';
            break;
            
        default:
            $message = $_GET['error_description'] ?? 'Authorization failed';
    }
    
    // Handle error appropriately
    $_SESSION['error'] = $message;
    header('Location: /login');
    exit;
}
```

### Middleware Error Handling

The OAuth2RefreshMiddleware automatically handles 401 responses:

```php
// Configure middleware
Config::setMiddleware([
    'oauth2_refresh' => [
        'auto_refresh' => true,    // Refresh before expiry
        'retry_on_401' => true      // Retry failed requests
    ]
]);

// Middleware handles token refresh transparently
$courses = Course::fetchAll(); // Automatic retry if 401
```

## Migration from API Keys

### Gradual Migration Strategy

```php
class AuthenticationService {
    private bool $oauthEnabled;
    
    public function __construct() {
        // Feature flag for gradual rollout
        $this->oauthEnabled = $_ENV['OAUTH_ENABLED'] === 'true';
    }
    
    public function authenticate(): void {
        if ($this->oauthEnabled && !$this->hasValidApiKey()) {
            // New users: OAuth only
            $this->redirectToOAuth();
        } elseif ($this->hasValidApiKey()) {
            // Existing users: Continue with API key
            Config::setApiKey($this->getApiKey());
            Config::useApiKey();
        } else {
            // Fallback
            $this->redirectToLogin();
        }
    }
    
    private function migrateUserToOAuth(User $user): void {
        // Show migration prompt
        if ($user->shouldMigrateToOAuth()) {
            $_SESSION['show_oauth_migration'] = true;
        }
    }
}
```

### Backward Compatibility

```php
// Support both authentication methods
class CanvasClient {
    public function setup(array $config): void {
        Config::setBaseUrl($config['base_url']);
        
        if (!empty($config['oauth_token'])) {
            // OAuth configuration
            Config::setOAuthToken($config['oauth_token']);
            Config::setOAuthRefreshToken($config['oauth_refresh_token']);
            Config::useOAuth();
        } elseif (!empty($config['api_key'])) {
            // API key configuration (backward compatible)
            Config::setApiKey($config['api_key']);
            Config::useApiKey();
        } else {
            throw new \Exception('No authentication configured');
        }
    }
}
```

## Troubleshooting

### Common Issues and Solutions

#### 1. "Invalid client" Error

**Problem**: Canvas returns "invalid_client" error during token exchange.

**Solution**:
```php
// Verify client credentials
echo "Client ID: " . Config::getOAuthClientId() . "\n";
echo "Has Secret: " . (Config::getOAuthClientSecret() ? 'Yes' : 'No') . "\n";

// Ensure credentials match Canvas exactly
// Client ID should be numeric (e.g., "10000000000001")
// Client Secret should be the full string from Canvas
```

#### 2. "Invalid redirect_uri" Error

**Problem**: Redirect URI doesn't match Canvas configuration.

**Solution**:
```php
// Ensure exact match including protocol, port, and path
$redirectUri = 'https://myapp.com/oauth/callback'; // Must match Canvas exactly

// For development with multiple redirect URIs
$redirectUri = $_ENV['APP_ENV'] === 'production' 
    ? 'https://myapp.com/oauth/callback'
    : 'https://localhost:8000/oauth/callback';
```

#### 3. Token Refresh Fails

**Problem**: Refresh token returns 401 or invalid_grant.

**Solution**:
```php
try {
    OAuth::refreshToken();
} catch (OAuthRefreshFailedException $e) {
    // Refresh token may be expired or revoked
    // User must re-authenticate
    
    // Clear invalid tokens
    Config::clearOAuthTokens();
    
    // Redirect to login
    header('Location: /login');
}
```

#### 4. Scope Errors

**Problem**: API calls fail with 401 despite valid token.

**Solution**:
```php
// Check token scopes
$scopes = Config::getOAuthScopes();
echo "Token scopes: " . implode(', ', $scopes ?? []) . "\n";

// Request necessary scopes during authorization
$authUrl = OAuth::getAuthorizationUrl([
    'scope' => 'url:GET|/api/v1/courses url:POST|/api/v1/courses/:course_id/assignments'
]);
```

#### 5. Clock Skew Issues

**Problem**: Token appears expired immediately.

**Solution**:
```php
// Add buffer for clock skew
Config::setOAuthExpiresAt(time() + $tokenData['expires_in'] - 60); // 1-minute buffer

// Or sync server time with NTP
// sudo ntpdate -s time.nist.gov
```

### Debug Mode

Enable detailed logging for troubleshooting:

```php
// Enable debug logging
Config::setMiddleware([
    'logging' => [
        'logger' => $logger, // PSR-3 logger
        'log_level' => 'debug'
    ]
]);

// Log OAuth operations
$logger->debug('OAuth authorization URL', ['url' => $authUrl]);
$logger->debug('Token exchange', ['code' => substr($_GET['code'], 0, 10) . '...']);
$logger->debug('Token refresh', ['expires_at' => Config::getOAuthExpiresAt()]);
```

## API Reference

### OAuth Class Methods

#### `OAuth::getAuthorizationUrl(array $params = []): string`

Generate authorization URL for OAuth flow.

**Parameters:**
- `state` (string, recommended): CSRF protection token
- `scope` (string, optional): Space-separated Canvas API scopes
- `purpose` (string, optional): User-friendly token description
- `force_login` (string, optional): "1" to force re-authentication
- `unique_id` (string, optional): Pre-populate username field

**Returns:** Authorization URL to redirect user to

**Example:**
```php
$url = OAuth::getAuthorizationUrl([
    'state' => 'random-state-string',
    'scope' => 'url:GET|/api/v1/courses'
]);
```

#### `OAuth::exchangeCode(string $code, array $options = []): array`

Exchange authorization code for access token.

**Parameters:**
- `code` (string): Authorization code from Canvas callback
- `options` (array, optional):
  - `replace_tokens`: "1" to replace existing tokens

**Returns:** Array with access_token, refresh_token, expires_in, user

**Example:**
```php
$tokenData = OAuth::exchangeCode($_GET['code']);
```

#### `OAuth::refreshToken(): array`

Refresh the access token using refresh token.

**Returns:** Array with new access_token and expires_in

**Note:** Canvas does NOT return a new refresh token

**Example:**
```php
try {
    $newTokenData = OAuth::refreshToken();
} catch (OAuthRefreshFailedException $e) {
    // Handle refresh failure
}
```

#### `OAuth::revokeToken(bool $expireSessions = false): array`

Revoke the current access token.

**Parameters:**
- `expireSessions` (bool): End all Canvas web sessions

**Returns:** Array that may contain forward_url for SSO logout

**Example:**
```php
$result = OAuth::revokeToken(true);
if (isset($result['forward_url'])) {
    header('Location: ' . $result['forward_url']);
}
```

#### `OAuth::getSessionToken(?string $returnTo = null): string`

Get session URL for Canvas web features.

**Parameters:**
- `returnTo` (string, optional): Canvas path to navigate to

**Returns:** Session URL

**Example:**
```php
$sessionUrl = OAuth::getSessionToken('/courses/123/quizzes/456');
```

### Config OAuth Methods

#### Authentication Mode

```php
Config::useOAuth(?string $context = null): void
Config::useApiKey(?string $context = null): void
Config::getAuthMode(?string $context = null): string
```

#### OAuth Configuration

```php
Config::setOAuthClientId(string $clientId, ?string $context = null): void
Config::setOAuthClientSecret(string $clientSecret, ?string $context = null): void
Config::setOAuthRedirectUri(string $redirectUri, ?string $context = null): void
```

#### Token Management

```php
Config::setOAuthToken(string $token, ?string $context = null): void
Config::setOAuthRefreshToken(string $refreshToken, ?string $context = null): void
Config::setOAuthExpiresAt(int $expiresAt, ?string $context = null): void
Config::isOAuthTokenExpired(?string $context = null): bool
Config::clearOAuthTokens(?string $context = null): void
```

#### User Information

```php
Config::setOAuthUserId(int $userId, ?string $context = null): void
Config::setOAuthUserName(string $userName, ?string $context = null): void
Config::setOAuthScopes(array $scopes, ?string $context = null): void
```

### OAuth Exceptions

```php
use CanvasLMS\Exceptions\MissingOAuthTokenException;
use CanvasLMS\Exceptions\OAuthTokenExpiredException;
use CanvasLMS\Exceptions\OAuthRefreshFailedException;
```

## Complete Working Example

### Full OAuth Implementation

```php
<?php
// File: app/CanvasOAuthService.php

namespace App\Services;

use CanvasLMS\Config;
use CanvasLMS\Auth\OAuth;
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Users\User;
use CanvasLMS\Exceptions\OAuthRefreshFailedException;

class CanvasOAuthService
{
    private $tokenStorage;
    
    public function __construct(TokenStorage $tokenStorage)
    {
        $this->tokenStorage = $tokenStorage;
        $this->configure();
    }
    
    private function configure(): void
    {
        Config::setBaseUrl($_ENV['CANVAS_BASE_URL']);
        Config::setOAuthClientId($_ENV['CANVAS_OAUTH_CLIENT_ID']);
        Config::setOAuthClientSecret($_ENV['CANVAS_OAUTH_CLIENT_SECRET']);
        Config::setOAuthRedirectUri($_ENV['CANVAS_OAUTH_REDIRECT_URI']);
    }
    
    public function getAuthorizationUrl(string $state): string
    {
        return OAuth::getAuthorizationUrl([
            'state' => $state,
            'scope' => $this->getRequiredScopes(),
            'purpose' => 'Course Management System'
        ]);
    }
    
    public function handleCallback(string $code, int $userId): void
    {
        // Exchange code for tokens
        $tokenData = OAuth::exchangeCode($code);
        
        // Store tokens securely
        $this->tokenStorage->store($userId, [
            'access_token' => $tokenData['access_token'],
            'refresh_token' => $tokenData['refresh_token'],
            'expires_at' => time() + $tokenData['expires_in'],
            'canvas_user_id' => $tokenData['user']['id'],
            'canvas_user_name' => $tokenData['user']['name']
        ]);
        
        // Configure SDK with tokens
        $this->loadUserTokens($userId);
    }
    
    public function loadUserTokens(int $userId): bool
    {
        $tokens = $this->tokenStorage->retrieve($userId);
        
        if (!$tokens) {
            return false;
        }
        
        Config::setOAuthToken($tokens['access_token']);
        Config::setOAuthRefreshToken($tokens['refresh_token']);
        Config::setOAuthExpiresAt($tokens['expires_at']);
        Config::useOAuth();
        
        return true;
    }
    
    public function getUserCourses(int $userId): array
    {
        if (!$this->loadUserTokens($userId)) {
            throw new \Exception('User not authenticated');
        }
        
        try {
            $courses = Course::fetchAll();
            
            // Check if token was refreshed
            $this->updateTokensIfRefreshed($userId);
            
            return $courses;
            
        } catch (OAuthRefreshFailedException $e) {
            // Token refresh failed - user needs to re-authenticate
            $this->tokenStorage->delete($userId);
            throw new \Exception('Please re-authenticate with Canvas');
        }
    }
    
    public function getUserProfile(int $userId): User
    {
        if (!$this->loadUserTokens($userId)) {
            throw new \Exception('User not authenticated');
        }
        
        $user = User::find('self');
        $this->updateTokensIfRefreshed($userId);
        
        return $user;
    }
    
    public function revokeAccess(int $userId): void
    {
        if ($this->loadUserTokens($userId)) {
            OAuth::revokeToken(true);
        }
        
        $this->tokenStorage->delete($userId);
        Config::clearOAuthTokens();
    }
    
    private function updateTokensIfRefreshed(int $userId): void
    {
        $stored = $this->tokenStorage->retrieve($userId);
        
        if (Config::getOAuthToken() !== $stored['access_token']) {
            // Token was refreshed, update storage
            $this->tokenStorage->update($userId, [
                'access_token' => Config::getOAuthToken(),
                'expires_at' => Config::getOAuthExpiresAt()
            ]);
        }
    }
    
    private function getRequiredScopes(): string
    {
        return implode(' ', [
            'url:GET|/api/v1/courses',
            'url:GET|/api/v1/users/*',
            'url:POST|/api/v1/courses/:course_id/assignments',
            'url:PUT|/api/v1/courses/:course_id/assignments/:id',
            'url:DELETE|/api/v1/courses/:course_id/assignments/:id'
        ]);
    }
}
```

### Controller Implementation

```php
<?php
// File: app/Controllers/CanvasController.php

namespace App\Controllers;

use App\Services\CanvasOAuthService;
use Illuminate\Http\Request;

class CanvasController extends Controller
{
    private $canvasService;
    
    public function __construct(CanvasOAuthService $canvasService)
    {
        $this->canvasService = $canvasService;
    }
    
    public function login(Request $request)
    {
        $state = bin2hex(random_bytes(32));
        $request->session()->put('oauth_state', $state);
        
        $authUrl = $this->canvasService->getAuthorizationUrl($state);
        
        return redirect($authUrl);
    }
    
    public function callback(Request $request)
    {
        // Verify state
        if ($request->get('state') !== $request->session()->get('oauth_state')) {
            return redirect('/')->with('error', 'Invalid state parameter');
        }
        
        // Check for errors
        if ($request->has('error')) {
            return redirect('/')->with('error', $request->get('error_description'));
        }
        
        try {
            $this->canvasService->handleCallback(
                $request->get('code'),
                auth()->id()
            );
            
            return redirect('/dashboard')->with('success', 'Connected to Canvas!');
            
        } catch (\Exception $e) {
            return redirect('/')->with('error', $e->getMessage());
        }
    }
    
    public function courses()
    {
        try {
            $courses = $this->canvasService->getUserCourses(auth()->id());
            
            return view('courses', compact('courses'));
            
        } catch (\Exception $e) {
            return redirect('/canvas/login')->with('error', $e->getMessage());
        }
    }
    
    public function disconnect()
    {
        $this->canvasService->revokeAccess(auth()->id());
        
        return redirect('/')->with('success', 'Disconnected from Canvas');
    }
}
```

## Conclusion

The Canvas LMS Kit OAuth 2.0 implementation provides a secure, robust, and user-friendly way to authenticate with Canvas. With automatic token refresh, multi-context support, and comprehensive error handling, it's production-ready for any Canvas integration.

### Key Takeaways

1. **Security First** - Always use HTTPS, state parameters, and secure token storage
2. **User Experience** - Automatic token refresh ensures seamless operation
3. **Flexibility** - Support both OAuth and API keys for different use cases
4. **Scalability** - Multi-context support for SaaS applications
5. **Reliability** - Comprehensive error handling and retry mechanisms

### Next Steps

- Review the [Canvas OAuth Documentation](https://canvas.instructure.com/doc/api/file.oauth.html)
- Implement token storage for your application
- Configure Canvas developer keys
- Test the OAuth flow in development
- Deploy with confidence!

### Support

For issues or questions about OAuth implementation:
- Open an issue on [GitHub](https://github.com/jjuanrivvera/canvas-lms-kit/issues)
- Check the [Wiki](https://github.com/jjuanrivvera/canvas-lms-kit/wiki) for more guides
- Review the [Canvas API Documentation](https://canvas.instructure.com/doc/api/)

---

*Last updated: November 2024 | Canvas LMS Kit v2.x*