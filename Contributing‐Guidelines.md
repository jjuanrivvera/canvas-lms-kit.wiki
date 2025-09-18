# Contributing Guidelines

We welcome contributions to the Canvas LMS PHP Package! This guide will help you get started with contributing to the project.

## Development Setup

### Prerequisites
- PHP 8.1 or higher
- Composer
- Git
- A Canvas LMS instance for testing (optional but recommended)

### Getting Started

1. **Fork and Clone**
```bash
git clone https://github.com/YOUR_USERNAME/canvas-lms-kit.git
cd canvas-lms-kit
```

2. **Install Dependencies**
```bash
composer install
```

3. **Set Up Development Environment**
```bash
# Copy environment file (if exists)
cp .env.example .env

# Configure your Canvas API credentials for testing
# Edit .env with your Canvas instance details
```

4. **Verify Setup**
```bash
composer check    # Run all checks (coding standards, static analysis, tests)
```

## Development Commands

Our project uses Composer scripts for development tasks:

```bash
composer install       # Install dependencies
composer check         # Run all checks (coding standards, static analysis, tests)
composer test          # Run PHPUnit tests with testdox output
composer cs            # Check PSR-12 coding standards
composer cs-fix        # Fix PSR-12 coding standard violations automatically
composer phpstan       # Run PHPStan static analysis (level 6)
```

### Running Specific Tests
```bash
# Run specific test file
./vendor/bin/phpunit tests/Api/Courses/CourseTest.php

# Run specific test method
./vendor/bin/phpunit --filter testMethodName

# Run tests with coverage
./vendor/bin/phpunit --coverage-html coverage/
```

## Code Standards

### Coding Standards
- **PSR-12** coding standard is enforced (via PHP-CS-Fixer)
- **PHPStan Level 6** static analysis is required
- **PHP 8.1+** features are encouraged (typed properties, union types, etc.)
- **Strict types** declaration required in all PHP files (`declare(strict_types=1);`)
- All public methods must have **PHPDoc comments**
- Use **typed properties** and method parameters where possible

### Code Quality Checks
Before submitting a pull request, ensure all checks pass:

```bash
composer check
```

This runs:
- PSR-12 coding standard checks
- PHPStan static analysis
- PHPUnit test suite

### Fixing Code Standards
```bash
composer cs-fix    # Automatically fix most PSR-12 violations
```

## Architecture Guidelines

### Active Record Pattern
All API classes must follow the Active Record pattern:

```php
class NewResource extends AbstractBaseApi
{
    // Static methods for class-level operations
    public static function create(array $data): ?self
    public static function find(int $id): ?self
    public static function fetchAll(array $params = []): array
    public static function update(int $id, array $data): ?self
    public static function delete(int $id): bool

    // Instance methods for object-level operations
    public function save(): bool
    public function delete(): bool
    
    // Getter/setter methods for properties
    public function getName(): ?string
    public function setName(string $name): self
}
```

### Data Transfer Objects (DTOs)
Create separate DTOs for API operations:

```php
// src/Dto/NewResource/CreateNewResourceDTO.php
class CreateNewResourceDTO extends AbstractBaseDto
{
    public function __construct(array $data = [])
    {
        parent::__construct($data);
    }
    
    // Transform data for Canvas API
    public function toArray(): array
    {
        return [
            'new_resource[name]' => $this->name,
            'new_resource[description]' => $this->description,
            // ... other fields
        ];
    }
}
```

### File Organization
```
src/
├── Api/
│   └── NewResource/
│       ├── NewResource.php           # Main API class
│       └── NewResourceInterface.php  # Interface (if needed)
├── Dto/
│   └── NewResource/
│       ├── CreateNewResourceDTO.php
│       └── UpdateNewResourceDTO.php
└── Exceptions/
    └── NewResourceException.php      # Custom exceptions (if needed)

tests/
├── Api/
│   └── NewResource/
│       └── NewResourceTest.php       # Comprehensive test coverage
└── Dto/
    └── NewResource/
        ├── CreateNewResourceDTOTest.php
        └── UpdateNewResourceDTOTest.php
```

## Writing Tests

### Test Structure with Context Isolation
```php
<?php

namespace CanvasLmsKit\Tests\Api\NewResource;

use CanvasLmsKit\Api\NewResource\NewResource;
use CanvasLmsKit\Http\HttpClientInterface;
use CanvasLmsKit\Config;
use PHPUnit\Framework\TestCase;

class NewResourceTest extends TestCase
{
    private HttpClientInterface $httpClient;
    private string $originalContext;
    
    protected function setUp(): void
    {
        parent::setUp();
        
        // Save original context
        $this->originalContext = Config::getContext();
        
        // Set up isolated test context
        $testContext = 'test-' . uniqid();
        Config::setContext($testContext);
        Config::setApiKey('test-api-key');
        Config::setBaseUrl('https://test.canvas.local');
        Config::setAccountId(999);
        
        // Setup mock HTTP client
        $this->httpClient = $this->createMock(HttpClientInterface::class);
    }
    
    protected function tearDown(): void
    {
        // Clean up test context
        Config::resetContext(Config::getContext());
        
        // Restore original context
        Config::setContext($this->originalContext);
        
        parent::tearDown();
    }
    
    public function testCreate(): void
    {
        // Test creation logic
        $this->httpClient->expects($this->once())
            ->method('post')
            ->willReturn(['id' => 123, 'name' => 'Test']);
            
        $result = NewResource::create(['name' => 'Test']);
        
        $this->assertInstanceOf(NewResource::class, $result);
        $this->assertEquals('Test', $result->getName());
    }
    
    // ... more test methods
}
```

### Multi-Tenant Testing Patterns
```php
public function testMultiTenantResourceCreation(): void
{
    // Configure first tenant
    Config::setContext('tenant1');
    Config::setApiKey('tenant1-key');
    Config::setBaseUrl('https://tenant1.canvas.com');
    
    // Configure second tenant
    Config::setContext('tenant2');
    Config::setApiKey('tenant2-key');
    Config::setBaseUrl('https://tenant2.canvas.com');
    
    // Mock responses for each tenant
    $this->httpClient->expects($this->exactly(2))
        ->method('post')
        ->willReturnCallback(function ($url, $data) {
            // Return different responses based on current context
            if (Config::getApiKey() === 'tenant1-key') {
                return ['id' => 100, 'name' => 'Tenant 1 Resource'];
            } else {
                return ['id' => 200, 'name' => 'Tenant 2 Resource'];
            }
        });
    
    // Test resource creation for each tenant
    Config::setContext('tenant1');
    $resource1 = NewResource::create(['name' => 'Test Resource']);
    
    Config::setContext('tenant2');
    $resource2 = NewResource::create(['name' => 'Test Resource']);
    
    // Verify tenant isolation
    $this->assertEquals(100, $resource1->getId());
    $this->assertEquals(200, $resource2->getId());
}
```

### Test Requirements
- **Unit tests** for all public methods
- **Context isolation** using unique test contexts to prevent test interference
- **Mock HTTP client** for API tests using `$this->createMock(HttpClientInterface::class)`
- **Test edge cases** and error conditions
- **Verify API request format** matches Canvas LMS API expectations
- **Test DTOs** separately from API classes
- **Multi-tenant testing** when applicable
- **Environment variable cleanup** to avoid test pollution

### Testing Best Practices

#### Context Management
Always use unique contexts for test isolation:

```php
protected function setUp(): void
{
    parent::setUp();
    
    // Use unique context name to avoid conflicts
    $contextName = 'test-' . uniqid();
    Config::setContext($contextName);
    
    // Set minimal required configuration
    Config::setApiKey('test-key');
    Config::setBaseUrl('https://test.canvas.local');
}

protected function tearDown(): void
{
    // Always clean up test contexts
    Config::resetContext(Config::getContext());
    parent::tearDown();
}
```

#### Environment Variable Testing
When testing environment-based configuration:

```php
public function testEnvironmentConfiguration(): void
{
    // Clean environment before test
    $originalEnv = $_ENV;
    unset($_ENV['CANVAS_API_KEY'], $_ENV['CANVAS_BASE_URL'], $_ENV['CANVAS_ACCOUNT_ID']);
    
    // Set test environment variables
    $_ENV['CANVAS_API_KEY'] = 'test-env-key';
    $_ENV['CANVAS_BASE_URL'] = 'https://test-env.canvas.local';
    $_ENV['CANVAS_ACCOUNT_ID'] = '123';
    
    // Test auto-detection
    Config::autoDetect('test-env');
    
    $this->assertEquals('test-env-key', Config::getApiKey('test-env'));
    $this->assertEquals('https://test-env.canvas.local/', Config::getBaseUrl('test-env'));
    
    // Restore original environment
    $_ENV = $originalEnv;
    
    // Clean up test context
    Config::resetContext('test-env');
}
```

#### Integration Testing with Contexts
For testing that requires multiple Canvas instances:

```php
class MultiTenantIntegrationTest extends TestCase
{
    protected function setUp(): void
    {
        parent::setUp();
        
        // Set up multiple test contexts
        foreach (['university1', 'university2'] as $context) {
            Config::setContext($context);
            Config::setApiKey($context . '-test-key');
            Config::setBaseUrl('https://' . $context . '.test.local');
            Config::setAccountId(100 + array_search($context, ['university1', 'university2']));
        }
    }
    
    protected function tearDown(): void
    {
        // Clean up all test contexts
        foreach (['university1', 'university2'] as $context) {
            Config::resetContext($context);
        }
        
        parent::tearDown();
    }
}
```

## Commit Guidelines

### Commit Message Format
Use conventional commit format with clear, descriptive messages:

```
feat: Add user registration form with password validation
fix: Resolve authentication timeout in SSOController  
refactor: Improve database connection handling
test: Add comprehensive tests for Course API
docs: Update installation instructions in README
```

### Commit Types
- `feat`: New features
- `fix`: Bug fixes
- `refactor`: Code improvements without functional changes
- `test`: Adding or updating tests
- `docs`: Documentation updates
- `style`: Code style changes (formatting, etc.)
- `perf`: Performance improvements

### Important Rules
- **NEVER mention AI collaboration** in commit messages or PR descriptions
- **NEVER include AI-generated signatures** like "Generated with Claude" or "Co-Authored-By: Claude"
- Focus on **what the code does**, not how it was created
- Write clear, descriptive messages that explain the changes
- Keep commits focused on a single logical change

## Pull Request Process

### Before Submitting
1. **Fork** the repository to your GitHub account
2. **Create a feature branch** from `main`
```bash
git checkout -b feature/add-new-resource-api
```

3. **Implement your changes** following our architecture patterns
4. **Add comprehensive tests** for new functionality
5. **Ensure all checks pass**
```bash
composer check
```

6. **Update documentation** if needed (README, wiki, PHPDoc comments)

### Submitting Your PR

1. **Push to your fork**
```bash
git push origin feature/add-new-resource-api
```

2. **Create Pull Request** with:
   - **Clear title** describing the change
   - **Detailed description** explaining what was implemented
   - **Reference any issues** being addressed
   - **Include testing information**

### PR Template
```markdown
## Description
Brief description of changes made.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] All existing tests pass
- [ ] New tests added for new functionality
- [ ] Manual testing completed

## Checklist
- [ ] Code follows PSR-12 standards
- [ ] PHPStan level 6 analysis passes
- [ ] All tests pass
- [ ] Documentation updated if needed
- [ ] No breaking changes (or clearly documented)
```

## Review Process

### What We Look For
- **Code quality**: Following established patterns and standards
- **Test coverage**: Comprehensive tests for new functionality
- **Documentation**: Clear PHPDoc comments and updated docs
- **Performance**: Efficient API usage and memory management
- **Security**: Proper input validation and API key handling

### Review Timeline
- Initial review within 2-3 business days
- Feedback provided for any requested changes
- Approval once all requirements are met

## Getting Help

### Resources
- **Repository**: https://github.com/jjuanrivvera/canvas-lms-kit
- **Documentation**: https://jjuanrivvera.github.io/canvas-lms-kit/
- **Canvas LMS API Docs**: https://canvas.instructure.com/doc/api/

### Communication
- **Issues**: Create GitHub issues for bugs or feature requests
- **Discussions**: Use GitHub Discussions for questions
- **Email**: Contact maintainer at jjuanrivvera@gmail.com

### Contributing Areas

We especially welcome contributions in:

1. **Completing New API Resources**: Adding support for additional Canvas APIs
2. **Improving Test Coverage**: Adding more comprehensive tests
3. **Documentation**: Examples, tutorials, API documentation
4. **Performance Optimization**: Improving API response handling
5. **Error Handling**: Better exception handling and user feedback

Thank you for contributing to the Canvas LMS PHP Package! Your contributions help make Canvas LMS integration easier for PHP developers everywhere.