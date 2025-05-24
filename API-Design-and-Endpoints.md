# API Design & Endpoints

## 🔌 API Overview

Transat 2.0 Backend provides a comprehensive REST API following modern design principles. The API is organized around resources and uses standard HTTP methods, status codes, and JSON for data exchange.

## 🏗️ API Design Principles

### RESTful Design
- **Resource-based URLs**: `/api/users`, `/api/restaurant/menu`
- **HTTP Methods**: GET, POST, PUT, DELETE for CRUD operations
- **Status Codes**: Standard HTTP status codes for responses
- **Stateless**: Each request contains all necessary information

### JSON API Format
- **Request/Response**: All data exchanged in JSON format
- **Consistent Structure**: Standardized response format
- **Error Handling**: Detailed error messages and codes
- **Pagination**: Cursor-based pagination for large datasets

### Security First
- **Authentication**: JWT token-based authentication
- **Authorization**: Role-based access control
- **Rate Limiting**: Request throttling per client
- **Input Validation**: Comprehensive request validation

## 📍 Base URL and Versioning

```
Base URL: https://api.transat.resel.fr/api
Development: http://localhost:8080/api
```

### API Structure
```
/api/
├── /auth              # Authentication endpoints
├── /users             # User management
├── /restaurant        # Restaurant services
├── /washing-machines  # Washing machine management
├── /weather           # Weather information
├── /notifications     # Notification system
├── /statistics        # Analytics and statistics
├── /files             # File upload/download
├── /traq              # Traq service integration
└── /realcampus        # Social features
```

## 🔐 Authentication Endpoints

### POST `/api/auth/register`
Register a new user account.

**Request Body:**
```json
{
  "email": "student@imt-atlantique.fr",
  "password": "securePassword123",
  "firstName": "John",
  "lastName": "Doe",
  "studentId": "IMT2024001"
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "id": "uuid-string",
    "email": "student@imt-atlantique.fr",
    "firstName": "John",
    "lastName": "Doe",
    "role": "student",
    "createdAt": "2024-01-15T10:30:00Z"
  }
}
```

### POST `/api/auth/login`
Authenticate user and receive JWT token.

**Request Body:**
```json
{
  "email": "student@imt-atlantique.fr",
  "password": "securePassword123"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {
      "id": "uuid-string",
      "email": "student@imt-atlantique.fr",
      "firstName": "John",
      "lastName": "Doe",
      "role": "student"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresAt": "2024-01-16T10:30:00Z"
  }
}
```

### POST `/api/auth/refresh`
Refresh JWT token.

**Headers:**
```
Authorization: Bearer <current_token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresAt": "2024-01-16T10:30:00Z"
  }
}
```

### POST `/api/auth/logout`
Invalidate current JWT token.

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Logout successful"
}
```

## 👤 User Management Endpoints

### GET `/api/users/me`
Get current user profile.

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "id": "uuid-string",
    "email": "student@imt-atlantique.fr",
    "firstName": "John",
    "lastName": "Doe",
    "studentId": "IMT2024001",
    "role": "student",
    "preferences": {
      "language": "en",
      "notifications": true,
      "theme": "auto"
    },
    "createdAt": "2024-01-15T10:30:00Z",
    "updatedAt": "2024-01-15T10:30:00Z"
  }
}
```

### PUT `/api/users/me`
Update current user profile.

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "firstName": "John",
  "lastName": "Smith",
  "preferences": {
    "language": "fr",
    "notifications": true,
    "theme": "dark"
  }
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Profile updated successfully",
  "data": {
    "id": "uuid-string",
    "firstName": "John",
    "lastName": "Smith",
    "preferences": {
      "language": "fr",
      "notifications": true,
      "theme": "dark"
    },
    "updatedAt": "2024-01-15T11:30:00Z"
  }
}
```

## 🍽️ Restaurant Service Endpoints

### GET `/api/restaurant/menu`
Get daily menu for a specific date.

**Query Parameters:**
- `date` (optional): Date in YYYY-MM-DD format (defaults to today)
- `lang` (optional): Language code (en, fr, es, etc.)

**Example Request:**
```
GET /api/restaurant/menu?date=2024-01-15&lang=fr
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "date": "2024-01-15",
    "isWeekend": false,
    "meals": {
      "lunch": {
        "available": true,
        "items": [
          {
            "id": "item-1",
            "name": "Salade César",
            "description": "Salade fraîche avec croûtons et parmesan",
            "category": "starter",
            "allergens": ["gluten", "dairy"],
            "price": 4.50,
            "available": true
          },
          {
            "id": "item-2",
            "name": "Poulet rôti aux herbes",
            "description": "Poulet fermier avec légumes de saison",
            "category": "main",
            "allergens": [],
            "price": 8.90,
            "available": true
          }
        ]
      },
      "dinner": {
        "available": true,
        "items": [
          {
            "id": "item-3",
            "name": "Soupe du jour",
            "description": "Velouté de légumes maison",
            "category": "starter",
            "allergens": ["celery"],
            "price": 3.20,
            "available": true
          }
        ]
      }
    },
    "lastUpdated": "2024-01-15T08:00:00Z"
  }
}
```

### GET `/api/restaurant/menu/week`
Get menu for an entire week.

**Query Parameters:**
- `startDate`: Start date in YYYY-MM-DD format
- `lang` (optional): Language code

**Example Request:**
```
GET /api/restaurant/menu/week?startDate=2024-01-15&lang=en
```

## 🧺 Washing Machine Endpoints

### GET `/api/washing-machines`
Get all washing machines status.

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "machines": [
      {
        "id": "machine-1",
        "location": "Building A",
        "floor": 1,
        "type": "washer",
        "status": "available",
        "timeRemaining": null,
        "currentUser": null,
        "lastUpdated": "2024-01-15T10:30:00Z"
      },
      {
        "id": "machine-2",
        "location": "Building A",
        "floor": 1,
        "type": "dryer",
        "status": "occupied",
        "timeRemaining": 45,
        "currentUser": "user-uuid",
        "lastUpdated": "2024-01-15T10:15:00Z"
      }
    ],
    "summary": {
      "total": 8,
      "available": 5,
      "occupied": 2,
      "outOfOrder": 1
    }
  }
}
```

### POST `/api/washing-machines/:id/book`
Book a specific washing machine.

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "startTime": "2024-01-15T14:00:00Z",
  "duration": 60
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "Machine booked successfully",
  "data": {
    "bookingId": "booking-uuid",
    "machineId": "machine-1",
    "startTime": "2024-01-15T14:00:00Z",
    "endTime": "2024-01-15T15:00:00Z",
    "status": "confirmed"
  }
}
```

## ☀️ Weather Endpoints

### GET `/api/weather/current`
Get current weather conditions.

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "location": "Nantes, France",
    "temperature": 15.2,
    "condition": "partly_cloudy",
    "description": "Partly cloudy",
    "humidity": 68,
    "windSpeed": 12.5,
    "windDirection": "SW",
    "pressure": 1013.2,
    "uvIndex": 3,
    "visibility": 10,
    "icon": "partly_cloudy_day",
    "lastUpdated": "2024-01-15T10:30:00Z"
  }
}
```

### GET `/api/weather/forecast`
Get weather forecast.

**Query Parameters:**
- `days` (optional): Number of forecast days (1-7, default: 5)

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "location": "Nantes, France",
    "forecast": [
      {
        "date": "2024-01-15",
        "high": 18,
        "low": 8,
        "condition": "partly_cloudy",
        "description": "Partly cloudy",
        "icon": "partly_cloudy_day",
        "precipitationChance": 20,
        "windSpeed": 15
      },
      {
        "date": "2024-01-16",
        "high": 16,
        "low": 6,
        "condition": "sunny",
        "description": "Sunny",
        "icon": "sunny",
        "precipitationChance": 0,
        "windSpeed": 10
      }
    ]
  }
}
```

## 📧 Notification Endpoints

### POST `/api/notifications/register`
Register device for push notifications.

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "token": "expo_push_token_string",
  "platform": "ios",
  "deviceId": "device_identifier"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Device registered successfully"
}
```

### GET `/api/notifications/preferences`
Get user notification preferences.

**Headers:**
```
Authorization: Bearer <token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "pushNotifications": true,
    "emailNotifications": true,
    "preferences": {
      "washingMachineAlerts": true,
      "menuUpdates": false,
      "gameInvitations": true,
      "clubAnnouncements": true,
      "systemNotifications": true
    }
  }
}
```

### PUT `/api/notifications/preferences`
Update notification preferences.

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "pushNotifications": true,
  "emailNotifications": false,
  "preferences": {
    "washingMachineAlerts": true,
    "menuUpdates": true,
    "gameInvitations": false,
    "clubAnnouncements": true,
    "systemNotifications": true
  }
}
```

## 📊 Statistics Endpoints

### GET `/api/statistics/usage`
Get API usage statistics (Admin only).

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "totalRequests": 125847,
    "uniqueUsers": 2341,
    "topEndpoints": [
      {
        "endpoint": "/api/restaurant/menu",
        "count": 45623,
        "percentage": 36.2
      },
      {
        "endpoint": "/api/washing-machines",
        "count": 23456,
        "percentage": 18.6
      }
    ],
    "requestsByHour": [
      {"hour": 8, "count": 1234},
      {"hour": 9, "count": 2345}
    ]
  }
}
```

## 🔄 Real-time Features

### WebSocket Connection
For real-time updates (washing machines, notifications):

```javascript
const ws = new WebSocket('wss://api.transat.resel.fr/ws');

ws.onopen = function(event) {
    // Send authentication
    ws.send(JSON.stringify({
        type: 'auth',
        token: 'your_jwt_token'
    }));
};

ws.onmessage = function(event) {
    const data = JSON.parse(event.data);
    
    switch(data.type) {
        case 'washing_machine_update':
            // Handle machine status update
            break;
        case 'notification':
            // Handle new notification
            break;
    }
};
```

## 📝 Response Format Standards

### Success Response Format
```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": {
    // Response data
  },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req-uuid"
  }
}
```

### Error Response Format
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req-uuid"
  }
}
```

## 🚦 HTTP Status Codes

### Success Codes
- **200 OK**: Request successful
- **201 Created**: Resource created successfully
- **204 No Content**: Request successful, no content returned

### Client Error Codes
- **400 Bad Request**: Invalid request data
- **401 Unauthorized**: Authentication required
- **403 Forbidden**: Insufficient permissions
- **404 Not Found**: Resource not found
- **409 Conflict**: Resource conflict
- **422 Unprocessable Entity**: Validation errors
- **429 Too Many Requests**: Rate limit exceeded

### Server Error Codes
- **500 Internal Server Error**: Server error
- **502 Bad Gateway**: Upstream server error
- **503 Service Unavailable**: Service temporarily unavailable

## 🔒 Rate Limiting

### Rate Limits
- **General API**: 1000 requests per hour per IP
- **Authentication**: 10 login attempts per 15 minutes per IP
- **File Upload**: 20 uploads per hour per user

### Rate Limit Headers
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1642267200
```

---

**Next Steps**: Learn about the authentication and security implementation in [Authentication & Security](Authentication-and-Security) documentation. 