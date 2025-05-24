# Database Design

## 🗄️ Database Overview

Transat 2.0 Backend uses PostgreSQL as its primary database, designed to support all campus services with a normalized schema that ensures data integrity and performance. The database uses Goose for migration management and follows PostgreSQL best practices.

## 🏗️ Database Architecture

### Core Design Principles
- **Normalization**: 3NF compliance to reduce data redundancy
- **Foreign Key Constraints**: Maintain referential integrity
- **Indexing Strategy**: Optimized for common query patterns
- **Soft Deletes**: Preserve data history where appropriate
- **Audit Trails**: Track changes for critical entities
- **Performance**: Efficient queries with proper indexing

### Database Configuration
```sql
-- Database Creation
CREATE DATABASE transat
    WITH ENCODING 'UTF8'
    LC_COLLATE = 'en_US.UTF-8'
    LC_CTYPE = 'en_US.UTF-8';

-- Extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pg_trgm"; -- For full-text search
```

## 📊 Entity Relationship Diagram

### Core Entities Overview
```
Users (newf) ←→ Roles ←→ Permissions
     ↓
Events ←→ Clubs ←→ Articles
     ↓
Notifications ←→ Restaurant ←→ Traq
     ↓
WashingMachines ←→ Statistics ←→ Files
```

## 👥 User Management Schema

### Users Table (newf)
Primary table for user authentication and profile management.

```sql
CREATE TABLE newf (
    id_newf                      SERIAL,
    email                        VARCHAR(100) PRIMARY KEY,
    password                     VARCHAR(200) NOT NULL,
    password_updated_date        TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    verification_code            VARCHAR(6) DEFAULT LPAD(FLOOR(RANDOM() * 1000000)::TEXT, 6, '0'),
    verification_code_expiration TIMESTAMP DEFAULT CURRENT_TIMESTAMP + INTERVAL '10 minutes',
    creation_date                TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    first_name                   VARCHAR(50) NOT NULL,
    last_name                    VARCHAR(50) NOT NULL,
    phone_number                 VARCHAR(20),
    profile_picture              VARCHAR(500),
    notification_token           VARCHAR(50),
    graduation_year              SMALLINT,
    campus                       VARCHAR(50) CHECK (campus IN ('NANTES', 'BREST', 'RENNES')),
    language                     SMALLINT NOT NULL DEFAULT 1,
    
    FOREIGN KEY (language) REFERENCES languages (id_languages) ON DELETE CASCADE
);

-- Indexes for performance
CREATE INDEX idx_newf_email ON newf (email);
CREATE INDEX idx_newf_campus ON newf (campus);
CREATE INDEX idx_newf_graduation_year ON newf (graduation_year);
```

### Roles and Permissions
```sql
CREATE TABLE roles (
    id_roles    SERIAL PRIMARY KEY,
    name        VARCHAR(50) NOT NULL UNIQUE,
    description VARCHAR(100)
);

CREATE TABLE newf_roles (
    email    VARCHAR(100) NOT NULL,
    id_roles INTEGER NOT NULL,
    PRIMARY KEY (email, id_roles),
    FOREIGN KEY (email) REFERENCES newf (email) ON DELETE CASCADE,
    FOREIGN KEY (id_roles) REFERENCES roles (id_roles) ON DELETE CASCADE
);

-- Default roles
INSERT INTO roles (name, description) VALUES 
('student', 'Regular student access'),
('staff', 'Staff member access'),
('moderator', 'Community moderator'),
('admin', 'System administrator');
```

### Languages Support
```sql
CREATE TABLE languages (
    id_languages SERIAL PRIMARY KEY,
    name         VARCHAR(50) NOT NULL UNIQUE,
    code         VARCHAR(10) NOT NULL
);

-- Supported languages
INSERT INTO languages (name, code) VALUES 
('English', 'en'),
('Français', 'fr'),
('Español', 'es'),
('Deutsch', 'de'),
('Português', 'pt'),
('中文', 'zh');
```

## 🍽️ Restaurant Service Schema

### Restaurant Menu Table
```sql
CREATE TABLE restaurant (
    id_restaurant SERIAL PRIMARY KEY,
    articles      VARCHAR(5000) NOT NULL, -- JSON formatted menu data
    updated_date  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    language      SMALLINT NOT NULL DEFAULT 1,
    
    FOREIGN KEY (language) REFERENCES languages (id_languages) ON DELETE CASCADE
);

-- Index for language-based queries
CREATE INDEX idx_restaurant_language ON restaurant (language);
CREATE INDEX idx_restaurant_updated_date ON restaurant (updated_date DESC);
```

### Menu Item Structure (JSON in articles field)
```json
{
  "date": "2024-01-15",
  "meals": {
    "lunch": [
      {
        "id": "item-1",
        "name": "Salade César",
        "description": "Salade fraîche avec croûtons",
        "category": "starter",
        "price": 4.50,
        "allergens": ["gluten", "dairy"],
        "available": true
      }
    ],
    "dinner": [...]
  }
}
```

## 🧺 Washing Machine Schema

### Washing Machines Table
```sql
CREATE TABLE washing_machines (
    id_washing_machines SERIAL PRIMARY KEY,
    type                VARCHAR(50) NOT NULL,   -- 'washer' or 'dryer'
    broken              BOOLEAN NOT NULL DEFAULT FALSE,
    location            VARCHAR(100),
    floor               INTEGER,
    last_maintenance    TIMESTAMP,
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Booking/Usage tracking
CREATE TABLE washing_machine_bookings (
    id_booking          SERIAL PRIMARY KEY,
    machine_id          INTEGER NOT NULL,
    user_email          VARCHAR(100) NOT NULL,
    start_time          TIMESTAMP NOT NULL,
    end_time            TIMESTAMP NOT NULL,
    status              VARCHAR(20) DEFAULT 'confirmed', -- confirmed, active, completed, cancelled
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (machine_id) REFERENCES washing_machines (id_washing_machines) ON DELETE CASCADE,
    FOREIGN KEY (user_email) REFERENCES newf (email) ON DELETE CASCADE
);

-- Reports for broken machines
CREATE TABLE washing_machines_reports (
    id_reports          SERIAL PRIMARY KEY,
    id_washing_machines INTEGER NOT NULL,
    email               VARCHAR(100) NOT NULL,
    description         VARCHAR(200),
    creation_date       TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    resolved            BOOLEAN DEFAULT FALSE,
    
    FOREIGN KEY (id_washing_machines) REFERENCES washing_machines (id_washing_machines) ON DELETE CASCADE,
    FOREIGN KEY (email) REFERENCES newf (email) ON DELETE CASCADE
);

-- Indexes
CREATE INDEX idx_washing_bookings_user ON washing_machine_bookings (user_email);
CREATE INDEX idx_washing_bookings_time ON washing_machine_bookings (start_time, end_time);
CREATE INDEX idx_washing_reports_machine ON washing_machines_reports (id_washing_machines);
```

## 🎮 Games and Entertainment Schema

### Games Table
```sql
CREATE TABLE games (
    id_games    SERIAL PRIMARY KEY,
    name        VARCHAR(50) NOT NULL UNIQUE,
    description VARCHAR(200),
    rules       VARCHAR(1000),
    picture     VARCHAR(500),
    active      BOOLEAN DEFAULT TRUE,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Game Sessions (Caps/Bassine games)
CREATE TABLE caps (
    id_caps           SERIAL PRIMARY KEY,
    game_code         VARCHAR(6) NOT NULL UNIQUE,
    number_of_players SMALLINT NOT NULL,
    finished          BOOLEAN DEFAULT FALSE,
    creation_date     TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    finish_date       TIMESTAMP,
    creator           VARCHAR(100) NOT NULL,
    
    FOREIGN KEY (creator) REFERENCES newf (email) ON DELETE CASCADE
);

CREATE TABLE players_caps (
    id_caps INTEGER NOT NULL,
    email   VARCHAR(100) NOT NULL,
    score   INTEGER DEFAULT 0,
    PRIMARY KEY (id_caps, email),
    FOREIGN KEY (id_caps) REFERENCES caps (id_caps) ON DELETE CASCADE,
    FOREIGN KEY (email) REFERENCES newf (email) ON DELETE CASCADE
);

-- Similar structure for other games
CREATE TABLE bassine (
    id_bassine        SERIAL PRIMARY KEY,
    game_code         VARCHAR(6) NOT NULL UNIQUE,
    number_of_players SMALLINT NOT NULL,
    finished          BOOLEAN DEFAULT FALSE,
    creation_date     TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    finish_date       TIMESTAMP,
    creator           VARCHAR(100) NOT NULL,
    
    FOREIGN KEY (creator) REFERENCES newf (email) ON DELETE CASCADE
);
```

## 🏛️ Campus Services Schema

### Clubs Management
```sql
CREATE TABLE clubs_types (
    id_clubs_types SERIAL PRIMARY KEY,
    name           VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE clubs (
    id_clubs       SERIAL PRIMARY KEY,
    name           VARCHAR(50) NOT NULL UNIQUE,
    picture        VARCHAR(500),
    link           VARCHAR(100),
    subtitle       VARCHAR(150) NOT NULL,
    description    VARCHAR(500),
    location       VARCHAR(100) NOT NULL,
    practice_time  TIME,
    practice_day   VARCHAR(20),
    id_clubs_types INTEGER NOT NULL,
    active         BOOLEAN DEFAULT TRUE,
    created_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (id_clubs_types) REFERENCES clubs_types (id_clubs_types) ON DELETE CASCADE
);

-- Club membership
CREATE TABLE clubs_members (
    id_clubs INTEGER NOT NULL,
    email    VARCHAR(100) NOT NULL,
    joined_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    role     VARCHAR(20) DEFAULT 'member', -- member, admin, moderator
    PRIMARY KEY (id_clubs, email),
    FOREIGN KEY (id_clubs) REFERENCES clubs (id_clubs) ON DELETE CASCADE,
    FOREIGN KEY (email) REFERENCES newf (email) ON DELETE CASCADE
);

-- Club management roles
CREATE TABLE clubs_respos (
    id_clubs INTEGER NOT NULL,
    email    VARCHAR(100) NOT NULL,
    role     VARCHAR(50) NOT NULL,
    PRIMARY KEY (id_clubs, email),
    FOREIGN KEY (id_clubs) REFERENCES clubs (id_clubs) ON DELETE CASCADE,
    FOREIGN KEY (email) REFERENCES newf (email) ON DELETE CASCADE
);
```

### Events Management
```sql
CREATE TABLE events (
    id_events     SERIAL PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    description   VARCHAR(200),
    link          VARCHAR(100),
    start_date    TIMESTAMP NOT NULL,
    end_date      TIMESTAMP,
    location      VARCHAR(100) NOT NULL,
    creation_date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    picture       VARCHAR(500),
    slots         INTEGER,
    price         NUMERIC(15, 2),
    status        VARCHAR(20) DEFAULT 'active' -- active, cancelled, completed
);

-- Event attendance
CREATE TABLE events_attendents (
    id_events INTEGER NOT NULL,
    email     VARCHAR(100) NOT NULL,
    registration_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status    VARCHAR(20) DEFAULT 'registered', -- registered, attended, no_show
    PRIMARY KEY (id_events, email),
    FOREIGN KEY (id_events) REFERENCES events (id_events) ON DELETE CASCADE,
    FOREIGN KEY (email) REFERENCES newf (email) ON DELETE CASCADE
);

-- Event organizers
CREATE TABLE events_hosts (
    id_events INTEGER NOT NULL,
    email     VARCHAR(100) NOT NULL,
    role      VARCHAR(50) DEFAULT 'organizer',
    PRIMARY KEY (id_events, email),
    FOREIGN KEY (id_events) REFERENCES events (id_events) ON DELETE CASCADE,
    FOREIGN KEY (email) REFERENCES newf (email) ON DELETE CASCADE
);
```

## 📧 Notification System Schema

### Notifications Table
```sql
CREATE TABLE notifications (
    id_notifications SERIAL PRIMARY KEY,
    email            VARCHAR(100) NOT NULL,
    title            VARCHAR(100) NOT NULL,
    message          VARCHAR(500) NOT NULL,
    type             VARCHAR(50) NOT NULL, -- system, washing_machine, restaurant, club, game
    read_status      BOOLEAN DEFAULT FALSE,
    creation_date    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    scheduled_for    TIMESTAMP,
    sent_at          TIMESTAMP,
    data             JSONB, -- Additional structured data
    
    FOREIGN KEY (email) REFERENCES newf (email) ON DELETE CASCADE
);

-- Notification preferences
CREATE TABLE notification_preferences (
    email                VARCHAR(100) PRIMARY KEY,
    push_notifications   BOOLEAN DEFAULT TRUE,
    email_notifications  BOOLEAN DEFAULT TRUE,
    washing_machine_alerts BOOLEAN DEFAULT TRUE,
    menu_updates         BOOLEAN DEFAULT FALSE,
    game_invitations     BOOLEAN DEFAULT TRUE,
    club_announcements   BOOLEAN DEFAULT TRUE,
    system_notifications BOOLEAN DEFAULT TRUE,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (email) REFERENCES newf (email) ON DELETE CASCADE
);

-- Indexes
CREATE INDEX idx_notifications_email ON notifications (email);
CREATE INDEX idx_notifications_type ON notifications (type);
CREATE INDEX idx_notifications_read ON notifications (read_status);
CREATE INDEX idx_notifications_scheduled ON notifications (scheduled_for);
```

## 📊 Statistics and Analytics Schema

### Request Statistics
```sql
CREATE TABLE request_statistics (
    id             SERIAL PRIMARY KEY,
    endpoint       VARCHAR(255) NOT NULL,
    method         VARCHAR(10) NOT NULL,
    status_code    INTEGER NOT NULL,
    response_time  INTEGER, -- milliseconds
    user_email     VARCHAR(100),
    ip_address     INET,
    user_agent     TEXT,
    timestamp      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_email) REFERENCES newf (email) ON DELETE SET NULL
);

-- Optimized indexes for analytics
CREATE INDEX idx_request_stats_timestamp ON request_statistics (timestamp DESC);
CREATE INDEX idx_request_stats_endpoint ON request_statistics (endpoint);
CREATE INDEX idx_request_stats_user ON request_statistics (user_email);
CREATE INDEX idx_request_stats_status ON request_statistics (status_code);
```

### Analytics Views
```sql
-- Popular endpoints view
CREATE VIEW popular_endpoints AS
SELECT 
    endpoint,
    COUNT(*) as request_count,
    AVG(response_time) as avg_response_time,
    DATE_TRUNC('day', timestamp) as date
FROM request_statistics 
WHERE timestamp >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY endpoint, DATE_TRUNC('day', timestamp)
ORDER BY request_count DESC;

-- User activity statistics
CREATE VIEW user_activity AS
SELECT 
    user_email,
    COUNT(*) as total_requests,
    COUNT(DISTINCT DATE_TRUNC('day', timestamp)) as active_days,
    MAX(timestamp) as last_activity,
    AVG(response_time) as avg_response_time
FROM request_statistics 
WHERE user_email IS NOT NULL
    AND timestamp >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY user_email
ORDER BY total_requests DESC;

-- Top users view  
CREATE VIEW top_users AS
SELECT 
    u.email,
    u.first_name,
    u.last_name,
    u.campus,
    COUNT(rs.id) as request_count,
    MAX(rs.timestamp) as last_activity
FROM newf u
LEFT JOIN request_statistics rs ON u.email = rs.user_email
WHERE rs.timestamp >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY u.email, u.first_name, u.last_name, u.campus
ORDER BY request_count DESC
LIMIT 100;
```

## 📁 File Management Schema

### Files Table
```sql
CREATE TABLE files (
    id_files      SERIAL PRIMARY KEY,
    file_name     VARCHAR(200) NOT NULL,
    file_path     VARCHAR(500) NOT NULL,
    file_size     BIGINT NOT NULL,
    file_type     VARCHAR(50) NOT NULL,
    uploaded_by   VARCHAR(100) NOT NULL,
    upload_date   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    access_level  VARCHAR(20) DEFAULT 'private', -- public, private, restricted
    downloads     INTEGER DEFAULT 0,
    
    FOREIGN KEY (uploaded_by) REFERENCES newf (email) ON DELETE CASCADE
);

-- File access tracking
CREATE TABLE file_access_log (
    id           SERIAL PRIMARY KEY,
    file_id      INTEGER NOT NULL,
    accessed_by  VARCHAR(100),
    access_date  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    access_type  VARCHAR(20) NOT NULL, -- download, view, delete
    ip_address   INET,
    
    FOREIGN KEY (file_id) REFERENCES files (id_files) ON DELETE CASCADE,
    FOREIGN KEY (accessed_by) REFERENCES newf (email) ON DELETE SET NULL
);

-- Indexes
CREATE INDEX idx_files_uploaded_by ON files (uploaded_by);
CREATE INDEX idx_files_upload_date ON files (upload_date DESC);
CREATE INDEX idx_file_access_log_file ON file_access_log (file_id);
```

## 🔧 Database Migrations

### Migration Management with Goose
```sql
-- Migration tracking table (created automatically by Goose)
CREATE TABLE goose_db_version (
    id         SERIAL PRIMARY KEY,
    version_id BIGINT NOT NULL,
    is_applied BOOLEAN NOT NULL,
    tstamp     TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Migration Best Practices
```sql
-- Example migration file: 00009_add_user_preferences.sql
-- +goose Up
-- SQL in this section is executed when the migration is applied.

ALTER TABLE newf 
ADD COLUMN preferences JSONB DEFAULT '{}';

CREATE INDEX idx_newf_preferences ON newf USING GIN (preferences);

-- +goose Down
-- SQL in this section is executed when the migration is rolled back.

DROP INDEX IF EXISTS idx_newf_preferences;
ALTER TABLE newf DROP COLUMN IF EXISTS preferences;
```

## 🚀 Performance Optimization

### Indexing Strategy
```sql
-- Composite indexes for complex queries
CREATE INDEX idx_events_date_location ON events (start_date, location);
CREATE INDEX idx_notifications_user_read ON notifications (email, read_status);
CREATE INDEX idx_washing_bookings_machine_time ON washing_machine_bookings (machine_id, start_time);

-- Partial indexes for filtered queries
CREATE INDEX idx_active_clubs ON clubs (name) WHERE active = true;
CREATE INDEX idx_unread_notifications ON notifications (email, creation_date) WHERE read_status = false;

-- GIN indexes for JSON/text search
CREATE INDEX idx_restaurant_articles_gin ON restaurant USING GIN (to_tsvector('french', articles));
```

### Query Optimization Examples
```sql
-- Efficient user lookup with role check
SELECT u.email, u.first_name, u.last_name, r.name as role
FROM newf u
JOIN newf_roles nr ON u.email = nr.email
JOIN roles r ON nr.id_roles = r.id_roles
WHERE u.email = $1;

-- Optimized washing machine availability
SELECT wm.*, 
       CASE WHEN b.machine_id IS NOT NULL THEN 'occupied' ELSE 'available' END as status,
       b.end_time
FROM washing_machines wm
LEFT JOIN washing_machine_bookings b ON wm.id_washing_machines = b.machine_id 
    AND b.start_time <= NOW() 
    AND b.end_time > NOW()
    AND b.status = 'active'
WHERE wm.broken = false;
```

## 🔒 Database Security

### Security Configurations
```sql
-- Row Level Security example for user data
ALTER TABLE newf ENABLE ROW LEVEL SECURITY;

CREATE POLICY user_own_data ON newf
    FOR ALL 
    TO app_user
    USING (email = current_setting('app.current_user_email', true));

-- Separate database roles
CREATE ROLE app_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_readonly;

CREATE ROLE app_readwrite;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO app_readwrite;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO app_readwrite;
```

---

**Next Steps**: Learn about the notification system implementation in [Notification System](Notification-System) documentation. 