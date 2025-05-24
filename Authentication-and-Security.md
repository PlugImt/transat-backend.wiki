# Authentication & Security

## 🔐 Security Overview

Transat 2.0 Backend implements a comprehensive security strategy designed to protect user data and ensure secure access to campus services. The security architecture includes JWT authentication, extensive middleware protection, and industry-standard security practices.

## 🎫 JWT Authentication System

### Token-Based Authentication
The backend uses JSON Web Tokens (JWT) for stateless authentication, providing scalable and secure user sessions.

#### JWT Configuration
```go
// JWT Token Structure
type Claims struct {
    UserID   string `json:"user_id"`
    Email    string `json:"email"`
    Role     string `json:"role"`
    IssuedAt int64  `json:"iat"`
    ExpiresAt int64 `json:"exp"`
    jwt.RegisteredClaims
}
```

#### Token Generation
```go
func GenerateJWT(userID, email, role string) (string, error) {
    expirationTime := time.Now().Add(24 * time.Hour)
    
    claims := &Claims{
        UserID:   userID,
        Email:    email,
        Role:     role,
        IssuedAt: time.Now().Unix(),
        ExpiresAt: expirationTime.Unix(),
        RegisteredClaims: jwt.RegisteredClaims{
            ExpiresAt: jwt.NewNumericDate(expirationTime),
        },
    }
    
    token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
    return token.SignedString(jwtSecret)
}
```

#### Token Validation Middleware
```go
func JWTMiddleware() fiber.Handler {
    return func(c *fiber.Ctx) error {
        authHeader := c.Get("Authorization")
        
        if authHeader == "" {
            return c.Status(401).JSON(fiber.Map{
                "success": false,
                "error": "Authorization header required",
            })
        }
        
        tokenString := strings.Replace(authHeader, "Bearer ", "", 1)
        
        claims := &Claims{}
        token, err := jwt.ParseWithClaims(tokenString, claims, func(token *jwt.Token) (interface{}, error) {
            return jwtSecret, nil
        })
        
        if err != nil || !token.Valid {
            return c.Status(401).JSON(fiber.Map{
                "success": false,
                "error": "Invalid token",
            })
        }
        
        // Store user info in context
        c.Locals("user_id", claims.UserID)
        c.Locals("user_email", claims.Email)
        c.Locals("user_role", claims.Role)
        
        return c.Next()
    }
}
```

### Password Security

#### bcrypt Hashing
```go
import "golang.org/x/crypto/bcrypt"

func HashPassword(password string) (string, error) {
    bytes, err := bcrypt.GenerateFromPassword([]byte(password), 14)
    return string(bytes), err
}

func CheckPasswordHash(password, hash string) bool {
    err := bcrypt.CompareHashAndPassword([]byte(hash), []byte(password))
    return err == nil
}
```

#### Password Requirements
- **Minimum Length**: 8 characters
- **Complexity**: Mixed case, numbers, special characters
- **History**: Prevent reuse of last 5 passwords
- **Expiration**: Optional 90-day expiration for admin accounts

## 🛡️ Comprehensive Middleware Stack

### Security Headers Middleware
Implements essential security headers for all responses.

```go
func SecurityHeadersMiddleware() fiber.Handler {
    return func(c *fiber.Ctx) error {
        // Prevent clickjacking
        c.Set("X-Frame-Options", "DENY")
        
        // Prevent MIME type sniffing
        c.Set("X-Content-Type-Options", "nosniff")
        
        // XSS Protection
        c.Set("X-XSS-Protection", "1; mode=block")
        
        // HSTS for HTTPS
        if c.Protocol() == "https" {
            c.Set("Strict-Transport-Security", "max-age=31536000; includeSubDomains")
        }
        
        // Content Security Policy
        c.Set("Content-Security-Policy", "default-src 'self'")
        
        // Referrer Policy
        c.Set("Referrer-Policy", "strict-origin-when-cross-origin")
        
        return c.Next()
    }
}
```

### Rate Limiting Middleware
Prevents API abuse and brute force attacks.

```go
func GeneralRateLimiter() fiber.Handler {
    return limiter.New(limiter.Config{
        Max:               1000,              // 1000 requests
        Expiration:        1 * time.Hour,    // per hour
        KeyGenerator: func(c *fiber.Ctx) string {
            return c.IP() // Rate limit by IP
        },
        LimitReached: func(c *fiber.Ctx) error {
            return c.Status(429).JSON(fiber.Map{
                "success": false,
                "error": "Rate limit exceeded",
                "retry_after": "3600",
            })
        },
    })
}

func AuthRateLimiter() fiber.Handler {
    return limiter.New(limiter.Config{
        Max:               10,                // 10 attempts
        Expiration:        15 * time.Minute, // per 15 minutes
        KeyGenerator: func(c *fiber.Ctx) string {
            return c.IP()
        },
        LimitReached: func(c *fiber.Ctx) error {
            return c.Status(429).JSON(fiber.Map{
                "success": false,
                "error": "Too many login attempts",
                "retry_after": "900",
            })
        },
    })
}
```

### SQL Injection Protection
Validates and sanitizes all database inputs.

```go
func SQLInjectionProtectionMiddleware() fiber.Handler {
    return func(c *fiber.Ctx) error {
        // SQL injection patterns
        sqlPatterns := []string{
            `(?i)(union\s+select)`,
            `(?i)(select\s+.*\s+from)`,
            `(?i)(insert\s+into)`,
            `(?i)(update\s+.*\s+set)`,
            `(?i)(delete\s+from)`,
            `(?i)(drop\s+table)`,
            `(?i)(create\s+table)`,
            `(?i)(alter\s+table)`,
            `(?i)(exec\s*\()`,
            `(?i)(script\s*>)`,
            `(\-\-|\#|\/\*|\*\/)`,
        }
        
        // Check query parameters
        for key, value := range c.Queries() {
            if containsSQLInjection(value, sqlPatterns) {
                return c.Status(400).JSON(fiber.Map{
                    "success": false,
                    "error": "Invalid characters detected",
                })
            }
        }
        
        // Check form data
        if form, err := c.MultipartForm(); err == nil {
            for key, values := range form.Value {
                for _, value := range values {
                    if containsSQLInjection(value, sqlPatterns) {
                        return c.Status(400).JSON(fiber.Map{
                            "success": false,
                            "error": "Invalid characters detected",
                        })
                    }
                }
            }
        }
        
        return c.Next()
    }
}
```

### XSS Protection Middleware
Sanitizes inputs to prevent cross-site scripting attacks.

```go
func XSSProtectionMiddleware() fiber.Handler {
    return func(c *fiber.Ctx) error {
        // XSS patterns
        xssPatterns := []string{
            `(?i)<script[^>]*>.*?</script>`,
            `(?i)<iframe[^>]*>.*?</iframe>`,
            `(?i)<object[^>]*>.*?</object>`,
            `(?i)<embed[^>]*>`,
            `(?i)<link[^>]*>`,
            `(?i)<meta[^>]*>`,
            `(?i)javascript:`,
            `(?i)vbscript:`,
            `(?i)on\w+\s*=`,
            `(?i)expression\s*\(`,
        }
        
        // Sanitize query parameters
        for key, value := range c.Queries() {
            sanitized := sanitizeXSS(value, xssPatterns)
            c.Query(key, sanitized)
        }
        
        // Sanitize form data
        if form, err := c.MultipartForm(); err == nil {
            for key, values := range form.Value {
                for i, value := range values {
                    values[i] = sanitizeXSS(value, xssPatterns)
                }
            }
        }
        
        return c.Next()
    }
}
```

### Input Validation Middleware
Validates request structure and data types.

```go
func ValidationMiddleware() fiber.Handler {
    return func(c *fiber.Ctx) error {
        // Content-Type validation
        if c.Method() == "POST" || c.Method() == "PUT" {
            contentType := c.Get("Content-Type")
            if !strings.Contains(contentType, "application/json") && 
               !strings.Contains(contentType, "multipart/form-data") {
                return c.Status(400).JSON(fiber.Map{
                    "success": false,
                    "error": "Invalid content type",
                })
            }
        }
        
        // Request size validation
        if c.Method() == "POST" || c.Method() == "PUT" {
            if len(c.Body()) > 15*1024*1024 { // 15MB limit
                return c.Status(413).JSON(fiber.Map{
                    "success": false,
                    "error": "Request too large",
                })
            }
        }
        
        return c.Next()
    }
}
```

## 🔑 Role-Based Access Control (RBAC)

### User Roles
The system implements hierarchical role-based access control:

```go
type Role string

const (
    RoleStudent Role = "student"
    RoleStaff   Role = "staff"
    RoleAdmin   Role = "admin"
    RoleModerator Role = "moderator"
)

type Permission string

const (
    PermissionRead        Permission = "read"
    PermissionWrite       Permission = "write"
    PermissionDelete      Permission = "delete"
    PermissionManageUsers Permission = "manage_users"
    PermissionViewStats   Permission = "view_stats"
    PermissionSystemAdmin Permission = "system_admin"
)
```

### Role Permissions Matrix

| Role | Read | Write | Delete | Manage Users | View Stats | System Admin |
|------|------|-------|--------|--------------|------------|--------------|
| Student | ✅ | ✅* | ❌ | ❌ | ❌ | ❌ |
| Staff | ✅ | ✅ | ✅* | ❌ | ✅ | ❌ |
| Moderator | ✅ | ✅ | ✅ | ✅* | ✅ | ❌ |
| Admin | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

*Limited to own resources

### Authorization Middleware
```go
func RequireRole(requiredRole Role) fiber.Handler {
    return func(c *fiber.Ctx) error {
        userRole := c.Locals("user_role").(string)
        
        if !hasPermission(Role(userRole), requiredRole) {
            return c.Status(403).JSON(fiber.Map{
                "success": false,
                "error": "Insufficient permissions",
            })
        }
        
        return c.Next()
    }
}

func RequirePermission(permission Permission) fiber.Handler {
    return func(c *fiber.Ctx) error {
        userRole := c.Locals("user_role").(string)
        
        if !roleHasPermission(Role(userRole), permission) {
            return c.Status(403).JSON(fiber.Map{
                "success": false,
                "error": "Permission denied",
            })
        }
        
        return c.Next()
    }
}
```

## 🌐 CORS Configuration

### Cross-Origin Resource Sharing
```go
func SetupCORS() cors.Config {
    return cors.Config{
        AllowHeaders: "Origin, Content-Type, Accept, Authorization, X-Requested-With",
        AllowMethods: "GET, POST, PUT, DELETE, OPTIONS",
        AllowCredentials: true,
        AllowOrigins: getAllowedOrigins(),
        MaxAge: 3600, // 1 hour
    }
}

func getAllowedOrigins() string {
    if os.Getenv("ENV") == "production" {
        return os.Getenv("ALLOWED_ORIGINS")
    }
    return "*" // Development only
}
```

## 🚫 API Security Measures

### Request Size Limits
```go
app := fiber.New(fiber.Config{
    BodyLimit: 15 * 1024 * 1024, // 15MB
    ReadTimeout: 10 * time.Second,
    WriteTimeout: 15 * time.Second,
    IdleTimeout: 120 * time.Second,
})
```

### Security Logging
```go
func SecurityLogger() fiber.Handler {
    return logger.New(logger.Config{
        Format: "[${time}] ${status} - ${method} ${path} - ${ip} - ${latency}\n",
        TimeFormat: "2006-01-02 15:04:05",
        Output: os.Stdout,
        CustomTags: map[string]logger.LogFunc{
            "security_event": func(output logger.Buffer, c *fiber.Ctx, data *logger.Data, extraParam string) (int, error) {
                if data.Status >= 400 {
                    return output.WriteString("[SECURITY]")
                }
                return 0, nil
            },
        },
    })
}
```

## 🔍 Security Monitoring

### Sentry Integration
```go
import "github.com/getsentry/sentry-go"

func SentryHandler(c *fiber.Ctx) error {
    hub := sentry.GetHubFromContext(c.Context())
    if hub == nil {
        hub = sentry.CurrentHub().Clone()
        c.SetUserContext(context.WithValue(c.Context(), sentry.HubContextKey, hub))
    }
    
    // Add user context for security events
    if userID := c.Locals("user_id"); userID != nil {
        hub.Scope().SetUser(sentry.User{
            ID: userID.(string),
            Email: c.Locals("user_email").(string),
        })
    }
    
    return c.Next()
}
```

### Failed Authentication Tracking
```go
func TrackFailedAuth(ip, email string, reason string) {
    sentry.WithScope(func(scope *sentry.Scope) {
        scope.SetTag("event_type", "failed_authentication")
        scope.SetTag("ip_address", ip)
        scope.SetExtra("email", email)
        scope.SetExtra("reason", reason)
        scope.SetLevel(sentry.LevelWarning)
        
        sentry.CaptureMessage("Failed authentication attempt")
    })
}
```

## 🔐 Data Protection

### Sensitive Data Handling
```go
type User struct {
    ID           string    `json:"id" db:"id"`
    Email        string    `json:"email" db:"email"`
    PasswordHash string    `json:"-" db:"password_hash"` // Never serialized
    FirstName    string    `json:"firstName" db:"first_name"`
    LastName     string    `json:"lastName" db:"last_name"`
    Role         string    `json:"role" db:"role"`
    CreatedAt    time.Time `json:"createdAt" db:"created_at"`
    UpdatedAt    time.Time `json:"updatedAt" db:"updated_at"`
}
```

### Database Security
```go
// Parameterized queries to prevent SQL injection
func GetUserByEmail(db *sql.DB, email string) (*User, error) {
    query := `
        SELECT id, email, password_hash, first_name, last_name, role, created_at, updated_at
        FROM users 
        WHERE email = $1 AND deleted_at IS NULL
    `
    
    var user User
    err := db.QueryRow(query, email).Scan(
        &user.ID, &user.Email, &user.PasswordHash,
        &user.FirstName, &user.LastName, &user.Role,
        &user.CreatedAt, &user.UpdatedAt,
    )
    
    return &user, err
}
```

## ⚠️ Security Best Practices

### Environment Variables
```bash
# Strong JWT Secret (minimum 256 bits)
JWT_SECRET=your-very-long-and-complex-secret-key-here

# Database credentials
DB_PASS=strong-database-password

# API Keys (never commit to repo)
GOOGLE_TRANSLATE_API_KEY=your-api-key
SENTRY_DSN=your-sentry-dsn
```

### Secure Deployment Checklist
- [ ] Use HTTPS in production
- [ ] Implement proper firewall rules
- [ ] Regular security updates
- [ ] Monitor suspicious activities
- [ ] Backup encryption
- [ ] Regular penetration testing
- [ ] Security headers implementation
- [ ] Rate limiting configuration
- [ ] Input validation on all endpoints
- [ ] Error message sanitization

### Security Incident Response
1. **Detection**: Monitor logs and Sentry alerts
2. **Assessment**: Evaluate impact and scope
3. **Containment**: Block malicious IPs, revoke tokens
4. **Investigation**: Analyze attack vectors
5. **Recovery**: Restore services, patch vulnerabilities
6. **Documentation**: Record incident details and lessons learned

---

**Next Steps**: Explore the restaurant service implementation in [Restaurant Service](Restaurant-Service) documentation. 