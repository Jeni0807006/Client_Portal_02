# ALTTRAZ Intelligence – Corporate Website & Full-Stack Client Portal

## Overview

ALTTRAZ Intelligence is a full-stack web application developed during my internship to demonstrate modern web development practices. The project combines a responsive corporate website with a secure client portal where authenticated users can access reports, manage saved reports, and explore dashboard features.

## Features

- Responsive Corporate Website
- User Registration & Login
- JWT Authentication
- Password Encryption using bcrypt
- Client Dashboard
- Guest Access with Limited Permissions
- Report Management
- Search & Category Filtering
- Saved Reports
- User Profile Management
- RESTful API Integration

## Technology Stack

### Frontend
- HTML5
- CSS3
- JavaScript (ES6)

### Backend
- Node.js
- Express.js

### Database
- MySQL

### Authentication & Security
- JWT (JSON Web Token)
- bcrypt Password Hashing

### Tools
- Visual Studio Code
- Git
- GitHub
- npm

## Project Structure

```
client/
server/
database/
README.md
package.json
```

## Installation

1. Clone the repository.

```bash
git clone <repository-url>
```

2. Install dependencies.

```bash
npm install
```

3. Create a MySQL database.

```
client_portal_db
```

4. Import:

- schema.sql
- seed.sql

5. Configure the `.env` file.

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=client_portal_db
JWT_SECRET=your_secret_key
PORT=5000
```

6. Start the server.

```bash
npm run dev
```

or

```bash
node server/server.js
```

## API Endpoints

| Method | Endpoint |
|--------|----------|
| POST | /api/auth/register |
| POST | /api/auth/login |
| GET | /api/reports |
| GET | /api/saved |
| POST | /api/saved |
| DELETE | /api/saved/:id |

## Skills Demonstrated

- Full-Stack Web Development
- REST API Development
- Authentication & Authorization
- Database Design
- Responsive UI Development
- Secure Password Management
- Version Control using Git & GitHub

## Future Improvements

- Role-based Access Control
- Password Reset
- Email Verification
- Cloud Deployment
- Docker Support

## License

This project was developed for educational and learning purposes.
