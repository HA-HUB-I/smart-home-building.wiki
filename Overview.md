# Overview of Smart Home Building

Welcome to the **Smart Home Building** project! This documentation provides a comprehensive overview of the project, its functionalities, technologies, and how to get started with the WebPortal system for managing residential buildings.

## Project Information

- **Project Name**: Smart Home Building
- **Repository**: [GitHub Repository](https://github.com/HA-HUB-I/smart-home-building.git)
- **Description**: A powerful Flask web platform for managing apartment buildings, homeowners associations, and municipal activities.

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Technologies Used](#technologies-used)
- [Quick Start Guide](#quick-start-guide)
- [Installation Instructions](#installation-instructions)
- [Configuration](#configuration)
- [Database Management](#database-management)
- [Development Guidelines](#development-guidelines)
- [Production Deployment](#production-deployment)
- [API Documentation](#api-documentation)
- [Support and Troubleshooting](#support-and-troubleshooting)
- [License](#license)
- [Contributing](#contributing)

## Project Overview

The **Smart Home Building** project aims to provide a comprehensive solution for managing residential buildings. It offers a user-friendly interface for administrators, owners, and tenants to interact with various functionalities, including financial management, user management, communication, and more.

## Key Features

### Building Management
- Register and manage multi-story buildings
- Details for apartments and common areas
- Geolocation and address data
- Change history tracking

### Financial Management
- Expense categories with various distribution methods
- Automatic generation of fees and invoices
- Payment processing and financial reporting
- Management of monthly fees and repair funds

### User Management
- Multi-tier role and permission system
- Owners, tenants, and administrators
- User profiles and settings

### Communication
- Messaging and notifications
- Voting and decision-making
- Document management

### Extensions
- API integrations with external systems
- Plugins and custom fields
- Webhook notifications

### Administration
- Flask-Admin interface
- Audit logs and action tracking
- System settings management

## Technologies Used

- **Backend**: Python 3.11+, Flask 2.3+
- **Database**: PostgreSQL 13+
- **ORM**: SQLAlchemy 2.0+
- **Migrations**: Alembic
- **Frontend**: Bootstrap 5, Jinja2 templates
- **Authentication**: Flask-Login
- **Administration**: Flask-Admin
- **WSGI Server**: Gunicorn
- **Logging**: Custom logging system

## Quick Start Guide

### Prerequisites
- Python 3.11 or newer
- PostgreSQL 13+
- Git

### Steps to Get Started

1. **Clone the Project**
   ```bash
   git clone https://github.com/HA-HUB-I/smart-home-building.git webportal
   cd webportal
   ```

2. **Create a Virtual Environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # For Linux/macOS
   # venv\Scripts\activate   # For Windows
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure the Environment**
   ```bash
   cp env.template .env
   # Edit the .env file with your settings
   ```

5. **Quick Initialization**
   ```bash
   ./scripts/quick_setup.sh
   ```

6. **Run the Application**
   ```bash
   python run_debug.py
   ```

7. **Access the Web Interface**
   Open your browser and navigate to [http://localhost:5001](http://localhost:5001).

### Default Administrator Credentials
- **Email**: `admin@webportal.local`
- **Password**: `admin123`

> ⚠️ **Important**: Change the default password after the first login!

## Installation Instructions

### Development Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/HA-HUB-I/smart-home-building.git webportal
   cd webportal
   git checkout dev
   ```

2. **Create a Virtual Environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install Development Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set Up Environment File**
   ```bash
   cp env.template .env
   ```

### Production Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/HA-HUB-I/smart-home-building.git webportal
   cd webportal
   git checkout main
   ```

2. **Create a Virtual Environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install Production Dependencies**
   ```bash
   pip install -r requirements-prod.txt
   ```

4. **Set Up Environment File**
   ```bash
   cp env.template .env
   # Edit .env with production values
   ```

## Configuration

### Environment Variables (.env)

```bash
# Database Configuration
DATABASE_URL=postgresql://user:password@localhost/webportal_dev
DATABASE_URL_PROD=postgresql://user:password@localhost/webportal

# Flask Configuration
SECRET_KEY=your-super-secret-key-here
FLASK_ENV=development  # development/production
DEBUG=True  # False for production

# Email Configuration (optional)
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=True
MAIL_USERNAME=your-email@gmail.com
MAIL_PASSWORD=your-app-password

# Security Settings
SESSION_COOKIE_SECURE=False  # True for HTTPS
SESSION_COOKIE_HTTPONLY=True
PERMANENT_SESSION_LIFETIME=3600

# Upload Directories
UPLOAD_FOLDER=uploads
MAX_CONTENT_LENGTH=16777216  # 16MB
```

### PostgreSQL Configuration

```sql
-- Create User
CREATE USER webportal_user WITH PASSWORD 'strong_password';

-- Create Development Database
CREATE DATABASE webportal_dev OWNER webportal_user;

-- Create Production Database
CREATE DATABASE webportal OWNER webportal_user;

-- Grant Privileges
GRANT ALL PRIVILEGES ON DATABASE webportal_dev TO webportal_user;
GRANT ALL PRIVILEGES ON DATABASE webportal TO webportal_user;
```

## Database Management

### Migrations

```bash
# Initialize Migrations (if not done)
flask db init

# Create a New Migration
flask db migrate -m "Description of the change"

# Apply Migrations
flask db upgrade

# Rollback Migrations
flask db downgrade

# Migration History
flask db history
```

### Backup and Restore

```bash
# Backup
pg_dump -U webportal_user -h localhost webportal > backup.sql

# Restore
psql -U webportal_user -h localhost webportal < backup.sql
```

## Development Guidelines

### Project Structure

```
webportal/
├── app/                    # Main Flask application
│   ├── admin/             # Flask-Admin views
│   ├── auth/              # Authentication and authorization
│   ├── buildings/         # Building management
│   ├── communications/    # Messaging and notifications
│   ├── extensions/        # Extensions and integrations
│   ├── finance/           # Financial management
│   ├── main/              # Main pages
│   ├── models/            # SQLAlchemy models
│   ├── templates/         # Jinja2 templates
│   └── users/             # User management
├── migrations/             # Alembic migrations
├── static/                # Static files (CSS, JS, images)
├── tests/                 # Unit tests
├── config.py              # Application configuration
├── requirements.txt       # Python dependencies
└── wsgi.py                # WSGI entry point
```

### Testing

```bash
# Run All Tests
python -m pytest

# Run Tests with Coverage
python -m pytest --cov=app

# Run a Specific Test
python -m pytest tests/test_auth.py::TestLogin::test_valid_login
```

## Production Deployment

### Using Gunicorn

```bash
# Install Production Dependencies
pip install -r requirements-prod.txt

# Start with Gunicorn
gunicorn --config gunicorn.conf.py wsgi:app

# With systemd service
cp gunicorn.service /etc/systemd/system/
systemctl enable gunicorn
systemctl start gunicorn
```

### Nginx Configuration

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /static {
        alias /path/to/webportal/static;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

## API Documentation

The WebPortal provides a REST API for integration with external systems.

### Authentication

```bash
# Login
curl -X POST http://localhost:5001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "password"}'

# Use the token
curl -H "Authorization: Bearer <token>" \
  http://localhost:5001/api/buildings
```

### Key Endpoints

- `GET /api/buildings` - List of buildings
- `GET /api/buildings/{id}` - Building details
- `GET /api/finance/categories` - Financial categories
- `POST /api/finance/expenses` - Create an expense
- `GET /api/users` - List of users

### API Documentation Access

Full API documentation is available at:
- [http://localhost:5001/api/docs](http://localhost:5001/api/docs) (Swagger UI)

## Support and Troubleshooting

### Logs

```bash
# View logs
tail -f logs/webportal.log

# Configure log levels in config.py
```

### Backup Strategy

1. **Database**: Daily pg_dump backups
2. **Files**: Backup the uploads directory
3. **Configuration**: Backup .env files

### Common Issues

**Issue**: Database connection fails  
**Solution**: Check PostgreSQL service and DATABASE_URL

**Issue**: Static files not loading  
**Solution**: Check permissions on the static directory

**Issue**: 500 Internal Server Error  
**Solution**: Check logs in logs/webportal.log

### Support Contacts

- 🐛 **Bugs**: Open an issue in the GitHub repository
- 📧 **Email**: support@unlck.app
- 📱 **Telegram**: [HA_HUB_I](https://t.me/HA_HUB_I)
- 📚 **Documentation**: Check the wiki pages

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributing

We welcome contributions! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

---

**Smart Home Building** - Built with ❤️ for Bulgarian residential buildings.