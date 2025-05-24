# Architecture & Setup

## 🏗️ Backend Architecture

Transat 2.0 Backend is a high-performance REST API built with Go and the Fiber framework, designed to provide scalable campus services for IMT Atlantique students.

### Technology Stack

- **Language**: Go 1.23+ with modern Go modules
- **Framework**: Fiber v2.52.6 (Express-inspired web framework)
- **Database**: PostgreSQL with connection pooling
- **Authentication**: JWT tokens with bcrypt password hashing
- **Migrations**: Goose v3 for database schema management
- **Scheduling**: Robfig Cron v3 for background jobs
- **Monitoring**: Sentry for error tracking and performance monitoring
- **Email**: SMTP with gopkg.in/mail.v2
- **Translation**: Google Cloud Translate API
- **Security**: Comprehensive middleware stack
- **Testing**: Go testing framework with testify assertions

## 📁 Project Structure

```
Transat_2.0_Backend/
├── main.go                     # Application entry point
├── go.mod                      # Go module dependencies
├── go.sum                      # Dependency checksums
├── go.work                     # Go workspace configuration
├── compose.yml                 # Docker Compose configuration
├── handlers/                   # HTTP request handlers
│   ├── auth/                   # Authentication handlers
│   ├── user/                   # User management handlers
│   ├── restaurant/             # Restaurant service handlers
│   ├── washingmachine/         # Washing machine handlers
│   ├── traq/                   # Traq service handlers
│   ├── files/                  # File upload/download handlers
│   ├── statistics/             # Analytics handlers
│   └── weather_handler.go      # Weather service handler
├── routes/                     # Route definitions
│   ├── auth.go                 # Authentication routes
│   ├── user.go                 # User routes
│   ├── restaurant.go           # Restaurant routes
│   ├── washingmachine.go       # Washing machine routes
│   ├── weather_routes.go       # Weather routes
│   ├── notification_routes.go  # Notification routes
│   ├── statistics.go           # Statistics routes
│   ├── files.go                # File handling routes
│   ├── traq.go                 # Traq routes
│   └── realcampus.go          # RealCampus social features
├── services/                   # Business logic services
│   ├── notification.go         # Notification service
│   ├── emails.go              # Email service
│   ├── weather_service.go     # Weather service
│   ├── statistics.go          # Statistics service
│   └── translation.go         # Translation service
├── models/                     # Data models and structures
├── middlewares/               # HTTP middleware
├── utils/                     # Utility functions
├── config/                    # Configuration management
├── db/                        # Database related files
│   ├── migrations/            # Database migration files
│   └── backup/               # Database backup scripts
├── scheduler/                 # Background job scheduling
├── realcampus/               # RealCampus social features
│   ├── posts/                # Social posts functionality
│   ├── users/                # User management
│   └── friendships/          # Friend system
├── i18n/                     # Internationalization
├── email_templates/          # Email template files
├── tests/                    # Test files
│   ├── handlers/             # Handler tests
│   └── realcampus/          # RealCampus tests
├── scripts/                  # Utility scripts
├── data/                     # Static data files
├── .github/                  # GitHub workflows
└── notifications.json        # Notification configurations
```

## 🛠️ Development Environment Setup

### Prerequisites

1. **Go**: Version 1.23 or later
2. **PostgreSQL**: Version 12 or later
3. **Git**: For version control
4. **Docker** (optional): For containerized development

### Installation Steps

1. **Clone the Repository**
```bash
git clone https://github.com/PlugImt/Transat_2.0_Backend.git
cd Transat_2.0_Backend
```

2. **Install Go Dependencies**
```bash
go mod download
go mod verify
```

3. **Environment Configuration**
```bash
# Copy environment template
cp .env.example .env

# Configure your environment variables
nano .env
```

### Environment Variables

Create a `.env` file with the following configuration:

```bash
# Database Configuration
DB_HOST=localhost
DB_PORT=5432
DB_NAME=transat
DB_USER=your_db_user
DB_PASS=your_db_password

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here

# Email Configuration
EMAIL_HOST=smtp.your-provider.com
EMAIL_PORT=587
EMAIL_SENDER=your-email@example.com
EMAIL_PASSWORD=your-email-password
EMAIL_SENDER_NAME=Transat Team

# Google Translate API
GOOGLE_TRANSLATE_API_KEY=your_google_translate_api_key

# Sentry Configuration
SENTRY_DSN=your_sentry_dsn_url

# Environment
ENV=development
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:8081

# Weather API (if applicable)
WEATHER_API_KEY=your_weather_api_key
```

### Database Setup

1. **Create PostgreSQL Database**
```sql
CREATE DATABASE transat;
CREATE USER transat_user WITH ENCRYPTED PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE transat TO transat_user;
```

2. **Run Database Migrations**
```bash
# Migrations are automatically run on application startup
go run main.go
```

3. **Manual Migration Management** (if needed)
```bash
# Install goose CLI tool
go install github.com/pressly/goose/v3/cmd/goose@latest

# Run migrations manually
goose -dir db/migrations postgres "user=transat_user password=your_password dbname=transat sslmode=disable" up

# Create new migration
goose -dir db/migrations create migration_name sql
```

### Running the Application

1. **Development Mode**
```bash
go run main.go
```

2. **Build and Run**
```bash
go build -o transat-backend
./transat-backend
```

3. **With Docker Compose**
```bash
docker-compose up -d
```

## 🔧 Dependencies Overview

### Core Dependencies

```go
// Web Framework
github.com/gofiber/fiber/v2 v2.52.6

// Database
github.com/lib/pq v1.10.9                    // PostgreSQL driver
github.com/pressly/goose/v3 v3.24.2          // Database migrations

// Authentication & Security
github.com/golang-jwt/jwt/v5 v5.2.2          // JWT tokens
golang.org/x/crypto v0.36.0                  // Password hashing

// Configuration
github.com/joho/godotenv v1.5.1              // Environment variables

// Background Jobs
github.com/robfig/cron/v3 v3.0.1             // Cron scheduling

// Monitoring
github.com/getsentry/sentry-go v0.33.0       // Error tracking
github.com/getsentry/sentry-go/fiber v0.33.0 // Fiber integration

// Email
gopkg.in/mail.v2 v2.3.1                      // SMTP email

// Translation
cloud.google.com/go/translate v1.12.4        // Google Translate
github.com/nicksnyder/go-i18n/v2 v2.4.0      // Internationalization

// Testing
github.com/stretchr/testify v1.10.0          // Test assertions
github.com/DATA-DOG/go-sqlmock v1.5.2        // Database mocking
```

### Key Features by Dependency

#### Fiber Framework
- **High Performance**: Built on Fasthttp for speed
- **Express-like API**: Familiar syntax for JavaScript developers
- **Middleware Support**: Comprehensive middleware ecosystem
- **WebSocket Support**: Real-time communication

#### PostgreSQL Integration
- **ACID Compliance**: Reliable data consistency
- **Advanced Features**: JSON support, full-text search
- **Connection Pooling**: Efficient resource management
- **Migration System**: Version-controlled schema changes

#### Security Features
- **JWT Authentication**: Stateless token-based auth
- **bcrypt Hashing**: Secure password storage
- **Rate Limiting**: API abuse prevention
- **CORS Protection**: Cross-origin request management
- **SQL Injection Protection**: Parameterized queries
- **XSS Protection**: Input sanitization

## 🏛️ Application Architecture

### Layered Architecture

```
┌─────────────────────────────────────┐
│           HTTP Handlers             │ ← Routes & Controllers
├─────────────────────────────────────┤
│            Middleware               │ ← Security, Logging, Auth
├─────────────────────────────────────┤
│           Services Layer            │ ← Business Logic
├─────────────────────────────────────┤
│           Models Layer              │ ← Data Structures
├─────────────────────────────────────┤
│          Database Layer             │ ← PostgreSQL
└─────────────────────────────────────┘
```

### Request Flow

1. **HTTP Request** → Fiber Router
2. **Middleware Stack** → Security, CORS, Rate Limiting
3. **Route Handler** → Business logic dispatch
4. **Service Layer** → Data processing and validation
5. **Database Layer** → Data persistence
6. **Response** → JSON formatted response

### Service Architecture

```go
// Service Interface Example
type RestaurantService interface {
    GetDailyMenu(date string) (*DailyMenu, error)
    UpdateMenu(menu *MenuUpdate) error
    GetMenuHistory(days int) ([]*DailyMenu, error)
}

// Service Implementation
type restaurantService struct {
    db               *sql.DB
    translationSvc   TranslationService
    notificationSvc  NotificationService
}
```

## 🔄 Middleware Stack

The application uses a comprehensive middleware stack for security and functionality:

```go
// Security Middleware Chain
app.Use(middlewares.SecurityHeadersMiddleware())
app.Use(cors.New(corsConfig))
app.Use(middlewares.GeneralRateLimiter)
app.Use(middlewares.ValidationMiddleware())
app.Use(middlewares.SQLInjectionProtectionMiddleware())
app.Use(middlewares.XSSProtectionMiddleware())
app.Use(logger.New())
app.Use(middlewares.StatisticsMiddleware(statisticsService))
```

### Middleware Functions

1. **Security Headers**: HSTS, Content-Type, XSS protection
2. **CORS**: Cross-origin resource sharing
3. **Rate Limiting**: Request throttling
4. **Input Validation**: Request sanitization
5. **SQL Injection Protection**: Query parameter validation
6. **XSS Protection**: Cross-site scripting prevention
7. **Logging**: Request/response logging
8. **Statistics**: Usage analytics collection

## 🚀 Getting Started Checklist

- [ ] Install Go 1.23+
- [ ] Install PostgreSQL
- [ ] Clone the repository
- [ ] Install dependencies with `go mod download`
- [ ] Configure environment variables
- [ ] Create database and user
- [ ] Run the application with `go run main.go`
- [ ] Verify API responds at `/status` endpoint
- [ ] Check database migrations completed
- [ ] Test authentication endpoints

## 🔧 Development Tools

### Recommended VSCode Extensions
- **Go** (Google): Official Go language support
- **PostgreSQL** (Microsoft): Database management
- **Thunder Client**: API testing
- **GitLens**: Git integration
- **Error Lens**: Inline error display

### Useful Commands

```bash
# Run with hot reload (install air first)
go install github.com/cosmtrek/air@latest
air

# Format code
go fmt ./...

# Run tests
go test ./...

# Vet code for issues
go vet ./...

# Generate documentation
godoc -http=:6060

# Build for production
go build -ldflags="-s -w" -o transat-backend

# Database operations
goose -dir db/migrations postgres "connection_string" status
goose -dir db/migrations postgres "connection_string" up
goose -dir db/migrations postgres "connection_string" down
```

---

**Next Steps**: Explore the [API Design & Endpoints](API-Design-and-Endpoints) documentation to understand the service interfaces. 