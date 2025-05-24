# Transat 2.0 Backend - API Documentation Wiki

Welcome to the comprehensive documentation for **Transat 2.0 Backend**, the Go-based API server powering the campus application for IMT Atlantique Nantes.

## 🔧 About the Backend

Transat 2.0 Backend is a high-performance REST API built with Go and Fiber framework, providing essential campus services including authentication, restaurant data, washing machine management, weather information, and notification systems.

## 📚 Documentation Sections

### 🏗️ [Architecture & Setup](Architecture-and-Setup)
- Project structure overview
- Technology stack (Go, Fiber, PostgreSQL)
- Development environment setup
- Dependencies and configuration

### 🔌 [API Design & Endpoints](API-Design-and-Endpoints)
- RESTful API structure
- Authentication endpoints
- Service endpoints overview
- Request/Response formats

### 🔐 [Authentication & Security](Authentication-and-Security)
- JWT authentication system
- Security middleware
- Rate limiting and protection
- Authorization strategies

### 🍽️ [Restaurant Service](Restaurant-Service)
- Menu management API
- Data scraping and processing
- Meal categorization
- Real-time updates

### 🧺 [Washing Machine Service](Washing-Machine-Service)
- Machine status tracking
- Booking system API
- Real-time notifications
- WebSocket integration

### ☀️ [Weather Service](Weather-Service)
- Weather data integration
- External API management
- Caching strategies
- Location-based forecasts

### 📧 [Notification System](Notification-System)
- Push notification service
- Email notification system
- Notification preferences
- Real-time delivery

### 🗄️ [Database Design](Database-Design)
- PostgreSQL schema
- Migration system
- Data models
- Relationships and constraints

### 🌍 [Internationalization](Internationalization)
- Multi-language support
- Translation service
- Google Translate integration
- Content localization

### 📊 [Statistics & Analytics](Statistics-and-Analytics)
- Usage tracking
- Performance metrics
- API analytics
- Monitoring and reporting

### ⚙️ [Services & Utilities](Services-and-Utilities)
- Business logic services
- Utility functions
- Background jobs and scheduling
- External integrations

### 🔄 [Background Jobs](Background-Jobs)
- Cron job scheduling
- Data synchronization
- Automated tasks
- Job monitoring

### 🧪 [Testing & Quality](Testing-and-Quality)
- Unit testing
- Integration testing
- Code quality tools
- Testing strategies

### 🚀 [Deployment & DevOps](Deployment-and-DevOps)
- Docker configuration
- CI/CD pipelines
- Production deployment
- Monitoring and logging

### 👥 [Contributing](Contributing)
- Development guidelines
- Code standards
- API design principles
- Pull request process

---

## 🎯 Key Features

- **High Performance**: Fiber framework for fast HTTP handling
- **Security First**: Comprehensive security middleware and JWT authentication
- **Real-time Updates**: WebSocket support for live data
- **Scalable Architecture**: Modular design with clean separation of concerns
- **Multi-language Support**: Built-in internationalization with Google Translate
- **Comprehensive Monitoring**: Sentry integration for error tracking
- **Database Migrations**: Automated schema management with Goose
- **Background Processing**: Cron jobs for scheduled tasks

## 🛠️ Technology Stack

- **Language**: Go 1.23+
- **Framework**: Fiber v2 (Express-inspired web framework)
- **Database**: PostgreSQL with SQL migrations
- **Authentication**: JWT with bcrypt password hashing
- **Monitoring**: Sentry for error tracking and performance
- **Background Jobs**: Cron scheduling for automated tasks
- **Email**: SMTP integration for notifications
- **Translation**: Google Translate API integration
- **Testing**: Standard Go testing with testify

---

*This wiki is maintained by the Plug'IMT development team. For questions or contributions, please refer to the [Contributing](Contributing) section.*
