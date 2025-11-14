# AGENTS.md - Appointment Management System

**Last Updated:** November 14, 2025  
**Initial Commit:** April 23, 2025

## Project Overview

This is a **Laravel 12-based Appointment Management System** built with PHP 8.2+ that provides comprehensive appointment scheduling, request management, document handling, and real-time messaging capabilities for organizations.

## Technology Stack

### Backend
- **Framework:** Laravel 12.0
- **PHP Version:** 8.2+
- **Authentication:** Laravel Breeze 2.3
- **Database:** MySQL/PostgreSQL (configurable)

### Frontend
- **CSS Framework:** Tailwind CSS
- **Build Tool:** Vite
- **JavaScript Libraries:**
  - ApexCharts (data visualization)
  - FullCalendar (calendar functionality)
  - Feather Icons
  - TinySlider (carousels)
  - SimplexBar (scrollbars)
  - Tobii (lightbox)
  - GumshoeJS (navigation)
  - ShuffleJS (filtering/sorting)

### UI Components
- Material Design Icons (@mdi/font)
- Iconscout Unicons (extensive icon library)
- Custom sidebar and navigation components

## Core Features

### 1. **User Management**
- Multi-role authentication system (Admin, Manager, Employee, Citizen)
- Role-based access control (RBAC) with custom permissions
- User profiles with photo upload support
- Online status tracking (last_seen)
- User type classification

### 2. **Request Management**
The system handles various types of requests with the following workflow:
- Request creation with title, description, and type
- File attachment support (with path and name storage)
- Status tracking: `pending` → `accepted` → `scheduled` or `rejected`
- Meeting scheduling with datetime
- Rejection reason tracking
- Interviewee name support for meeting requests
- Sender/Receiver relationship tracking

**Request Types:**
- Employment interviews
- Consultation meetings
- General appointments
- Document requests

**Request Statuses:**
- Pending
- Accepted
- Rejected
- Scheduled

### 3. **Appointment System**
- Calendar-based appointment scheduling
- Manager approval workflow
- Appointment status management
- Time slot management
- Requester and manager relationship tracking
- Rejection reason documentation

### 4. **Document Management**
- Upload and storage of various document types
- Document categorization
- Access control per document
- File path tracking
- Document metadata storage

### 5. **Real-Time Messaging**
- Chat system for users
- Message threading
- Online/offline status indicators
- Real-time notifications
- Sound notifications (approval, rejection, postponement)

### 6. **Settings Management**
- System-wide configuration
- Customizable settings per organization
- User preferences

### 7. **Dashboard & Analytics**
- Visual data representation with ApexCharts
- Request statistics
- Appointment tracking
- User activity monitoring
- Interactive calendar views
- Vector maps (JSVectorMap)

## Database Schema

### Key Tables

#### `users`
- Authentication and profile information
- `user_type` field for role differentiation
- `last_seen` for activity tracking
- `photo` for profile pictures
- Password hashing and remember tokens

#### `requests`
- `title`, `description` - Request details
- `interviewee_name` - Meeting participant
- `type` - Request category
- `status` - Current state (pending/accepted/rejected/scheduled)
- `sender_id`, `receiver_id` - User relationships
- `scheduled_time` - Meeting datetime
- `rejection_reason` - Explanation for rejections
- `file_path`, `file_name` - Attached documents

#### `appointments`
- `title` - Appointment name
- `requester_id`, `manager_id` - User relationships
- `status` - Appointment state
- `appointment_time` - Scheduled datetime
- `rejection_reason` - Rejection details

#### `messages`
- User-to-user messaging
- Thread support
- Timestamp tracking

#### `documents`
- File storage metadata
- User ownership
- Access permissions

#### `roles` & `permissions`
- RBAC implementation
- Many-to-many relationships via pivot tables
- Custom permission assignment

#### `settings`
- Key-value configuration storage

## File Structure

```
/app
  /Http/Controllers
    - AppointmentController.php (appointment CRUD)
    - RequestController.php (request management)
    - ChatController.php (messaging)
    - DocumentController.php (file handling)
    - UserController.php (user management)
    - RoleController.php (RBAC management)
    - SettingsController.php (configuration)
  /Models
    - User.php (with roles, permissions)
    - Request.php (with sender/receiver relations)
    - Appointment.php (with requester/manager relations)
    - Document.php
    - Message.php
    - Role.php, Permission.php
    - Setting.php
  /View/Components
    - AppLayout.php
    - GuestLayout.php

/resources
  /views
    - Dashboard views
    - Request management (index, create, edit, show, accepted, rejected, scheduled)
    - Appointment views
    - User management
    - Role management
    - Settings
    - Chat interface
    - Document management
  /css - Tailwind and custom styles
  /js - Application JavaScript

/database
  /migrations - 18 migration files covering all tables
  /seeders - Database seeding (includes admin user setup)

/public/assets
  - CSS frameworks and custom styles
  - JavaScript libraries
  - Images and icons
  - Sound effects (approval, notify, postponed, reject)
  - Fonts (Material Design, Unicons)
```

## Key Features Implementation

### Authentication & Authorization
- Laravel Breeze for authentication scaffolding
- Custom RBAC with roles and permissions
- Middleware for route protection
- Email verification support

### Request Workflow
1. User creates request → Status: `pending`
2. Manager reviews → Accept/Reject
3. If accepted → Schedule meeting → Status: `scheduled`
4. If rejected → Record reason → Status: `rejected`

### Real-Time Features
- Online status tracking
- Sound notifications on state changes
- Chat with message persistence
- Activity logging

### File Management
- Secure file uploads
- Path and filename tracking
- Access control integration
- Multiple file type support

### Calendar Integration
- FullCalendar for visual scheduling
- Appointment time selection
- Conflict detection
- Multi-user calendar views

## Development Setup

### Requirements
- PHP 8.2+
- Composer
- Node.js & NPM
- MySQL/PostgreSQL
- Web server (Apache/Nginx)

### Installation
```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan db:seed
npm run dev
php artisan serve
```

### Testing
```bash
composer test
# or
php artisan test
```

## Security Features
- CSRF protection
- XSS prevention
- SQL injection protection (Eloquent ORM)
- Password hashing (bcrypt)
- Email verification
- Role-based access control
- Secure file uploads

## Internationalization
- Arabic language support (evident from file encoding changes)
- RTL (Right-to-Left) layout support
- Localized date/time formatting

## Asset Management
- Vite for modern build tooling
- PostCSS for CSS processing
- Optimized asset bundling
- Hot module replacement in development

## Notable Libraries & Tools

### Backend
- Laravel Tinker (REPL)
- Laravel Pail (log viewer)
- Laravel Pint (code style)
- Pest (testing framework)

### Frontend Visualization
- ApexCharts (charts)
- JSVectorMap (maps)
- FullCalendar (calendar)

### UI Enhancement
- Feather Icons (286 icons)
- Material Design Icons (1000+ icons)
- Unicons (2500+ line/solid/thinline icons)
- Custom dark mode implementation

## Recent Changes (April 2025 Commit)

The initial commit titled "تغير ترميز الجداول" (Table encoding change) included:
- Complete Laravel 12 application setup
- All core features implementation
- Full database schema
- Complete UI with multiple icon libraries
- Sound notification system
- Real-time chat functionality
- Document management system
- Comprehensive role-based access control
- Calendar integration
- Dashboard with analytics

## Configuration Files
- `.editorconfig` - Code style consistency
- `.env.example` - Environment template
- `tailwind.config.js` - Tailwind customization
- `vite.config.js` - Build configuration
- `postcss.config.js` - PostCSS setup
- `composer.json` - PHP dependencies
- `package.json` - NPM dependencies

## API Endpoints (Web Routes)

Based on the controllers, the system includes routes for:
- `/appointments` - Appointment management
- `/requests` - Request handling
- `/chat` - Messaging system
- `/documents` - Document operations
- `/users` - User management
- `/roles` - Role administration
- `/settings` - System configuration
- `/dashboard` - Main dashboard

## Special Notes

1. **Arabic Language Support:** The system is built with Arabic language support, as evidenced by the commit message in Arabic and various Arabic text in views.

2. **Sound Notifications:** Custom sound files for different events:
   - `approval.mp3` - Request approved
   - `notify.mp3` - General notification
   - `postponed.mp3` - Appointment postponed
   - `reject.mp3` - Request rejected

3. **Dark Mode:** Custom dark mode implementation with CSS fixes and JavaScript toggle.

4. **Extensive Icon Library:** Three major icon libraries included for comprehensive UI design options.

5. **Production Ready:** Includes production build configuration, security best practices, and optimized assets.

## Future Considerations

The codebase is structured to support:
- Email notifications
- SMS integration
- Advanced analytics
- Multi-language expansion
- Mobile app API
- Export functionality
- Advanced search and filtering
- Calendar synchronization

## License
MIT License (Laravel Framework)

---

**For Developers:**
- Follow Laravel coding standards
- Use Pest for testing
- Run `php artisan pint` before committing
- Check `storage/logs/laravel.log` for debugging
- Use `php artisan route:list` to see all available routes
- Database migrations are version-controlled and should be run in order

**For Administrators:**
- System settings are in `/settings`
- User roles can be managed in `/roles`
- Monitor system logs regularly
- Backup database regularly
- Keep Laravel and dependencies updated
