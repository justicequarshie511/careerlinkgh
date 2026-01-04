# CareerLink Ghana - Job Recruitment Platform

A full-stack job recruitment platform for Ghana, connecting talented professionals with leading employers. Built with Node.js, Express, and Supabase.

## Features

### Job Seekers
- Create and update professional profiles
- Browse and search job listings by location, job type, and keywords
- Apply for jobs with cover letters
- Track application status and history
- View application feedback

### Employers
- Create company profiles
- Post, edit, and delete job listings
- View and manage applicants for each job
- Update application status (pending, reviewed, shortlisted, rejected)
- Track hiring metrics

### Admin
- Approve or reject pending job postings
- Manage platform users
- View platform statistics
- Feature jobs for visibility
- Monitor all applications and job activity

## Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Backend**: Node.js, Express.js
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Session-based authentication with bcrypt password hashing
- **File Storage**: Supabase Storage (for CVs and company logos)

## Project Structure

```
careerlink-ghana/
├── public/
│   ├── index.html
│   ├── jobs.html
│   ├── job-details.html
│   ├── employers.html
│   ├── about.html
│   ├── contact.html
│   ├── auth/
│   │   ├── login.html
│   │   └── register.html
│   ├── dashboards/
│   │   ├── job-seeker.html
│   │   ├── employer.html
│   │   └── admin.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       ├── auth.js
│       ├── main.js
│       ├── jobs.js
│       ├── job-details.js
│       ├── employers.js
│       └── dashboards/
│           ├── job-seeker.js
│           ├── employer.js
│           └── admin.js
├── routes/
│   ├── auth.js
│   ├── jobs.js
│   ├── applications.js
│   ├── users.js
│   └── admin.js
├── server.js
├── package.json
├── .env
└── README.md
```

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Supabase account with a database

### Local Development

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Environment variables**
   - Update `.env` with your Supabase credentials:
     ```
     VITE_SUPABASE_URL=your_supabase_url
     VITE_SUPABASE_ANON_KEY=your_supabase_key
     ```

3. **Database setup**
   - The database schema is automatically created via Supabase migrations
   - All tables with RLS policies are configured

4. **Start the development server**
   ```bash
   npm run dev
   ```
   - Server runs on `http://localhost:3000`

5. **Access the application**
   - Open your browser and navigate to `http://localhost:3000`

### Default Admin Account

To create an admin account, register as a normal user and then manually update the role in Supabase:

1. Register a user account through the application
2. Go to Supabase dashboard
3. In the `users` table, change the `role` field to `admin`
4. In the `admin` table, insert a new record with the user's ID

## Database Schema

### Users Table
- id (uuid, primary key)
- email (unique)
- password_hash
- role (job_seeker, employer, admin)
- created_at

### Job Seekers Table
- id (uuid)
- user_id (foreign key)
- full_name
- phone
- location
- cv_url
- bio
- created_at

### Employers Table
- id (uuid)
- user_id (foreign key)
- company_name
- company_email
- phone
- logo_url
- website
- description
- location
- created_at

### Jobs Table
- id (uuid)
- employer_id (foreign key)
- title
- description
- requirements
- location
- job_type
- salary_min/max
- deadline
- status (active, archived, pending_approval)
- is_featured
- created_at

### Applications Table
- id (uuid)
- job_id (foreign key)
- job_seeker_id (foreign key)
- status (pending, reviewed, shortlisted, rejected)
- cover_letter
- created_at

## Security Features

- **Password Hashing**: bcryptjs for secure password storage
- **Session Management**: Express session with secure cookies
- **SQL Injection Prevention**: Parameterized queries via Supabase
- **Row Level Security**: RLS policies on all tables
- **CORS**: Enabled for cross-origin requests
- **Input Validation**: Client and server-side validation

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/session` - Check session status

### Jobs
- `GET /api/jobs` - List all active jobs
- `GET /api/jobs/:id` - Get job details
- `POST /api/jobs` - Post new job (employer only)
- `PUT /api/jobs/:id` - Update job (employer only)
- `DELETE /api/jobs/:id` - Delete job (employer only)

### Applications
- `POST /api/applications` - Submit application
- `GET /api/applications/job-seeker/:id` - Get user's applications
- `GET /api/applications/employer/:id` - Get employer's applicants
- `PUT /api/applications/:id/status` - Update application status

### Users
- `GET /api/users/job-seeker/:id` - Get job seeker profile
- `PUT /api/users/job-seeker/:id` - Update job seeker profile
- `GET /api/users/employer/:id` - Get employer profile
- `PUT /api/users/employer/:id` - Update employer profile
- `GET /api/users/employers` - List all employers

### Admin
- `GET /api/admin/dashboard-stats` - Platform statistics
- `GET /api/admin/jobs-pending` - List pending jobs
- `PUT /api/admin/jobs/:id/approve` - Approve job
- `PUT /api/admin/jobs/:id/reject` - Reject job
- `GET /api/admin/users` - List all users
- `DELETE /api/admin/users/:id` - Delete user

## Deployment

### To Heroku
```bash
git push heroku main
```

### To Other Platforms
The application is compatible with any platform that supports Node.js. Ensure Supabase credentials are set in environment variables.

## License

Proprietary - CareerLink Ghana, Sponsored by Sebo Media

## Support

For support, contact: support@careerlink.gh

## Changelog

### Version 1.0.0
- Initial release
- Core job listing and application features
- User authentication and profiles
- Admin dashboard
- Employer job posting and applicant management