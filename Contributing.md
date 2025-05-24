# Contributing to Transat 2.0 Backend

## 🤝 Welcome Contributors

Thank you for your interest in contributing to Transat 2.0 Backend! This Go-based API server powers the campus application for IMT Atlantique students, and we welcome contributions from developers of all skill levels.

## 👥 Development Team

### Core Team

- **Yohann** ([@yohann69](https://github.com/yohann69)) - Lead Backend Developer
- **Lucie** ([@luclu7](https://github.com/luclu7)) - Full-Stack Developer
- **Enzo** ([@HeineZo](https://github.com/HeineZo)) - Developer
- **Max** ([@maxbodin](https://github.com/maxbodin)) - Developer
- **Zephyr** ([@zephyr-dassouli](https://github.com/zephyr-dassouli)) - Original Developer

### Organization

**Plug'IMT** is a student-created association at IMT Atlantique, independent from the school itself. Our mission is to enhance the campus experience through technology.

## 🚀 Getting Started

### Prerequisites

Before contributing, ensure you have:

1. **Go Development Environment**: Go 1.23+ installed
2. **PostgreSQL**: Version 12+ for database development
3. **Git**: For version control
4. **Code Editor**: VS Code recommended with Go extension
5. **API Testing Tool**: Postman, Thunder Client, or curl

### Setup Process

1. **Fork the Repository**
   ```bash
   # Fork on GitHub, then clone your fork
   git clone https://github.com/YOUR_USERNAME/Transat_2.0_Backend.git
   cd Transat_2.0_Backend
   ```

2. **Install Dependencies**
   ```bash
   go mod download
   go mod verify
   ```

3. **Environment Configuration**
   ```bash
   cp .env.example .env
   # Configure your local environment variables
   nano .env
   ```

4. **Database Setup**
   ```bash
   # Create PostgreSQL database
   createdb transat_dev
   
   # Run migrations (automatic on startup)
   go run main.go
   ```

5. **Start Development Server**
   ```bash
   go run main.go
   ```

6. **Verify Setup**
   ```bash
   curl http://localhost:8080/status
   # Should return: "API is up and running"
   ```

## 📋 Development Guidelines

### Code Standards

#### Go Code Style
Follow standard Go conventions and best practices:

```go
// ✅ Good: Proper naming and structure
type UserService struct {
    db           *sql.DB
    emailService EmailService
}

func (s *UserService) GetUserByEmail(email string) (*User, error) {
    if email == "" {
        return nil, errors.New("email cannot be empty")
    }
    
    query := `SELECT id, email, first_name, last_name FROM users WHERE email = $1`
    var user User
    err := s.db.QueryRow(query, email).Scan(&user.ID, &user.Email, &user.FirstName, &user.LastName)
    if err != nil {
        return nil, fmt.Errorf("failed to get user: %w", err)
    }
    
    return &user, nil
}

// ❌ Avoid: Poor naming and structure
func getuser(e string) interface{} {
    // Implementation
}
```

#### Error Handling
```go
// ✅ Good: Descriptive error handling
func (h *RestaurantHandler) GetMenu(c *fiber.Ctx) error {
    date := c.Query("date")
    if date == "" {
        date = time.Now().Format("2006-01-02")
    }
    
    menu, err := h.service.GetDailyMenu(date)
    if err != nil {
        sentry.CaptureException(err)
        return c.Status(500).JSON(fiber.Map{
            "success": false,
            "error":   "Failed to retrieve menu",
        })
    }
    
    return c.JSON(fiber.Map{
        "success": true,
        "data":    menu,
    })
}
```

#### Database Patterns
```go
// ✅ Good: Parameterized queries and proper error handling
func CreateUser(db *sql.DB, user *User) error {
    query := `
        INSERT INTO newf (email, password, first_name, last_name, campus)
        VALUES ($1, $2, $3, $4, $5)
        RETURNING id_newf
    `
    
    err := db.QueryRow(
        query, 
        user.Email, 
        user.PasswordHash, 
        user.FirstName, 
        user.LastName, 
        user.Campus,
    ).Scan(&user.ID)
    
    if err != nil {
        return fmt.Errorf("failed to create user: %w", err)
    }
    
    return nil
}
```

### API Design Standards

#### RESTful Endpoints
```go
// ✅ Good: RESTful route design
func SetupUserRoutes(api fiber.Router, db *sql.DB, notificationService *services.NotificationService) {
    users := api.Group("/users")
    
    // GET /api/users/me - Get current user
    users.Get("/me", middlewares.JWTMiddleware(), getUserProfile)
    
    // PUT /api/users/me - Update current user
    users.Put("/me", middlewares.JWTMiddleware(), updateUserProfile)
    
    // GET /api/users/:id - Get user by ID (admin only)
    users.Get("/:id", middlewares.JWTMiddleware(), middlewares.RequireRole("admin"), getUserByID)
}
```

#### Response Format
```go
// ✅ Good: Consistent response format
type APIResponse struct {
    Success bool        `json:"success"`
    Message string      `json:"message,omitempty"`
    Data    interface{} `json:"data,omitempty"`
    Error   *APIError   `json:"error,omitempty"`
    Meta    *Meta       `json:"meta,omitempty"`
}

type APIError struct {
    Code    string            `json:"code"`
    Message string            `json:"message"`
    Details map[string]string `json:"details,omitempty"`
}

type Meta struct {
    Timestamp time.Time `json:"timestamp"`
    RequestID string    `json:"requestId"`
}
```

### Security Guidelines

#### Input Validation
```go
// ✅ Good: Comprehensive input validation
type CreateUserRequest struct {
    Email     string `json:"email" validate:"required,email"`
    Password  string `json:"password" validate:"required,min=8"`
    FirstName string `json:"firstName" validate:"required,min=2,max=50"`
    LastName  string `json:"lastName" validate:"required,min=2,max=50"`
    Campus    string `json:"campus" validate:"required,oneof=NANTES BREST RENNES"`
}

func (h *AuthHandler) RegisterUser(c *fiber.Ctx) error {
    var req CreateUserRequest
    if err := c.BodyParser(&req); err != nil {
        return c.Status(400).JSON(fiber.Map{
            "success": false,
            "error":   "Invalid request format",
        })
    }
    
    if err := validate.Struct(&req); err != nil {
        return c.Status(422).JSON(fiber.Map{
            "success": false,
            "error":   "Validation failed",
            "details": formatValidationErrors(err),
        })
    }
    
    // Continue with user creation...
}
```

#### Authentication Middleware
```go
// ✅ Good: Secure authentication middleware usage
func (h *RestaurantHandler) UpdateMenu(c *fiber.Ctx) error {
    // JWT middleware ensures authentication
    userRole := c.Locals("user_role").(string)
    
    // Check authorization
    if userRole != "admin" && userRole != "staff" {
        return c.Status(403).JSON(fiber.Map{
            "success": false,
            "error":   "Insufficient permissions",
        })
    }
    
    // Continue with menu update...
}
```

### Testing Standards

#### Unit Tests
```go
// ✅ Good: Comprehensive unit test
func TestUserService_GetUserByEmail(t *testing.T) {
    db, mock, err := sqlmock.New()
    require.NoError(t, err)
    defer db.Close()
    
    service := &UserService{db: db}
    
    tests := []struct {
        name          string
        email         string
        mockSetup     func()
        expectedUser  *User
        expectedError string
    }{
        {
            name:  "valid email returns user",
            email: "test@imt-atlantique.fr",
            mockSetup: func() {
                rows := sqlmock.NewRows([]string{"id", "email", "first_name", "last_name"}).
                    AddRow("123", "test@imt-atlantique.fr", "John", "Doe")
                mock.ExpectQuery("SELECT (.+) FROM users WHERE email = \\$1").
                    WithArgs("test@imt-atlantique.fr").
                    WillReturnRows(rows)
            },
            expectedUser: &User{
                ID:        "123",
                Email:     "test@imt-atlantique.fr",
                FirstName: "John",
                LastName:  "Doe",
            },
        },
        {
            name:          "empty email returns error",
            email:         "",
            mockSetup:     func() {},
            expectedError: "email cannot be empty",
        },
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            tt.mockSetup()
            
            user, err := service.GetUserByEmail(tt.email)
            
            if tt.expectedError != "" {
                assert.Error(t, err)
                assert.Contains(t, err.Error(), tt.expectedError)
                assert.Nil(t, user)
            } else {
                assert.NoError(t, err)
                assert.Equal(t, tt.expectedUser, user)
            }
            
            assert.NoError(t, mock.ExpectationsWereMet())
        })
    }
}
```

#### Integration Tests
```go
// ✅ Good: API integration test
func TestAuthHandler_Login(t *testing.T) {
    app := setupTestApp()
    
    // Create test user
    testUser := createTestUser(t)
    defer cleanupTestUser(t, testUser.Email)
    
    tests := []struct {
        name           string
        requestBody    map[string]string
        expectedStatus int
        expectedFields []string
    }{
        {
            name: "valid credentials return token",
            requestBody: map[string]string{
                "email":    testUser.Email,
                "password": "testpassword123",
            },
            expectedStatus: 200,
            expectedFields: []string{"success", "data.token", "data.user"},
        },
        {
            name: "invalid credentials return error",
            requestBody: map[string]string{
                "email":    testUser.Email,
                "password": "wrongpassword",
            },
            expectedStatus: 401,
            expectedFields: []string{"success", "error"},
        },
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            body, _ := json.Marshal(tt.requestBody)
            req := httptest.NewRequest("POST", "/api/auth/login", bytes.NewReader(body))
            req.Header.Set("Content-Type", "application/json")
            
            resp, err := app.Test(req)
            require.NoError(t, err)
            defer resp.Body.Close()
            
            assert.Equal(t, tt.expectedStatus, resp.StatusCode)
            
            var response map[string]interface{}
            json.NewDecoder(resp.Body).Decode(&response)
            
            for _, field := range tt.expectedFields {
                assert.Contains(t, response, field)
            }
        })
    }
}
```

## 🔄 Development Workflow

### Branch Strategy

#### Branch Naming Convention
```bash
# Feature development
feature/restaurant-menu-caching
feature/websocket-notifications

# Bug fixes
fix/authentication-token-refresh
fix/database-connection-leak

# Performance improvements
perf/query-optimization
perf/memory-usage-reduction

# Documentation updates
docs/api-endpoints
docs/database-schema
```

### Commit Guidelines

#### Commit Message Format
```
type(scope): description

[optional body]

[optional footer]
```

#### Examples
```bash
feat(auth): add password reset functionality

Implement password reset flow with email verification:
- Add reset token generation
- Create email template for reset links
- Add validation for token expiration

Closes #123

fix(restaurant): resolve menu translation caching issue

The menu translations were not being cached properly,
causing performance issues during peak hours.

perf(db): optimize user query with proper indexing

Add composite index on (email, campus) to improve
login performance by 40%.

docs(api): update authentication endpoint documentation

Add examples for token refresh and password reset endpoints.
```

### Pull Request Process

#### Before Submitting
1. **Code Quality**
   ```bash
   # Format code
   go fmt ./...
   
   # Run linter
   golangci-lint run
   
   # Run tests
   go test ./...
   
   # Check for vulnerabilities
   govulncheck ./...
   ```

2. **Database Changes**
   ```bash
   # Create migration if needed
   goose -dir db/migrations create migration_name sql
   
   # Test migration up and down
   goose -dir db/migrations postgres "connection_string" up
   goose -dir db/migrations postgres "connection_string" down
   ```

#### Pull Request Template
```markdown
## Description
Brief description of changes made.

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)  
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Performance improvement
- [ ] Documentation update

## Database Changes
- [ ] No database changes
- [ ] New migration added
- [ ] Existing migration modified

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed
- [ ] Performance testing completed (if applicable)

## Security Considerations
- [ ] No security impact
- [ ] Security review completed
- [ ] New security measures implemented

## API Changes
- [ ] No API changes
- [ ] Backward compatible API changes
- [ ] Breaking API changes (requires frontend update)

## Documentation
- [ ] Code comments updated
- [ ] API documentation updated
- [ ] Wiki documentation updated

## Checklist
- [ ] Code follows Go style guidelines
- [ ] Self-review completed
- [ ] Code is properly commented
- [ ] Tests pass locally
- [ ] No new linter warnings
- [ ] Database migrations tested
```

## 🐛 Bug Reporting

### Issue Template
```markdown
## Bug Description
Clear and concise description of the bug.

## API Endpoint
- **Method**: GET/POST/PUT/DELETE
- **URL**: `/api/endpoint`
- **Headers**: Authorization, Content-Type, etc.

## Request/Response
**Request:**
```json
{
  "example": "request body"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": "expected data"
}
```

**Actual Response:**
```json
{
  "success": false,
  "error": "actual error"
}
```

## Environment
- **Go Version**: 1.23.0
- **Database**: PostgreSQL 15.0
- **OS**: macOS/Linux/Windows
- **Deployment**: Local/Staging/Production

## Logs
```
Include relevant log entries here
```

## Steps to Reproduce
1. Step one
2. Step two
3. Step three

## Additional Context
Any other context about the problem.
```

## ✨ Feature Requests

### Feature Request Template
```markdown
## Feature Description
Clear description of the proposed feature.

## Business Case
Why is this feature needed? What problem does it solve?

## API Design
Proposed endpoint design:

```
POST /api/new-endpoint
{
  "parameter": "value"
}
```

Response:
```json
{
  "success": true,
  "data": {
    "result": "value"
  }
}
```

## Database Impact
- [ ] No database changes needed
- [ ] New tables required
- [ ] Existing tables modification needed

## Security Considerations
- Authentication required: Yes/No
- Authorization level: Student/Staff/Admin
- Data sensitivity: Low/Medium/High

## Implementation Notes
Technical details or constraints to consider.

## Testing Requirements
- Unit tests needed
- Integration tests needed
- Performance testing needed

## Documentation Updates
- API documentation
- Database schema
- User guides
```

## 📚 Documentation Standards

### Code Documentation
```go
// ✅ Good: Comprehensive function documentation
// GetDailyMenu retrieves the restaurant menu for a specific date.
// It accepts a date in YYYY-MM-DD format and returns translated menu items
// based on the user's language preference.
//
// Parameters:
//   - date: Menu date in YYYY-MM-DD format (defaults to today if empty)
//   - language: Language code for translations (en, fr, es, etc.)
//
// Returns:
//   - *DailyMenu: The menu for the specified date
//   - error: Error if date is invalid or menu cannot be retrieved
//
// Example:
//   menu, err := service.GetDailyMenu("2024-01-15", "fr")
//   if err != nil {
//       return nil, fmt.Errorf("failed to get menu: %w", err)
//   }
func (s *RestaurantService) GetDailyMenu(date, language string) (*DailyMenu, error) {
    // Implementation
}
```

### API Documentation
Document all endpoints with:
- Purpose and behavior
- Request/response examples
- Error codes and meanings
- Authentication requirements
- Rate limiting information

## 🏆 Recognition

### Contributor Recognition
- Contributors listed in repository README
- Special mentions in release notes
- Optional blog post features
- Conference presentation opportunities

### Contribution Types
- **Code Contributions**: New features, bug fixes, optimizations
- **Testing**: Unit tests, integration tests, manual testing
- **Documentation**: API docs, code comments, wiki updates
- **Security**: Vulnerability reports, security improvements
- **Performance**: Optimization, profiling, benchmarking

## 📞 Communication

### Discord Server
Join our Discord for real-time communication:
- `#backend-dev`: Backend development discussions
- `#database`: Database design and queries
- `#security`: Security-related discussions
- `#general`: General questions and help

### GitHub Discussions
Use GitHub Discussions for:
- Architecture decisions
- Feature proposals
- Best practices sharing
- Technical Q&A

## 🙏 Thank You

Every contribution helps make Transat better for the IMT Atlantique community. Whether you're fixing a typo, optimizing a query, or implementing a major feature, your work is valued and appreciated!

---

**Questions?** Feel free to reach out to the team through GitHub issues or Discord. We're here to help! 