# SchoolDocs — Final School Project Prototype

**Project title:** Online School Document Request and Pickup Tracking System  
**Version:** 3.0.0  
**Platform:** Web application  
**Pickup method:** Physical pickup at the school registrar's office

SchoolDocs allows students to create an account, submit requests for school documents, and track request progress. A registrar account can review requests, update their status, and leave notes for students.

## Main features

### Student portal
- Student profile details: full name, email, 12-digit Learner Reference Number (LRN), grade level, section, school year
- Submit requests for certificates and school records
- Select the purpose and number of copies
- Add optional notes for the registrar
- Physical pickup reminder when a request is marked **Ready for Pickup**

### Registrar portal
- Registrar login created from private environment variables
- Dashboard with request counts
- View and search all student requests
- Filter by request status and sort by date
- Review individual requests
- Update statuses: Processing, Ready for Pickup, and Completed
- Add a note or pickup instruction for the student
- Maintain a request status history

## Requirements

- Node.js 18 or newer
- npm (included with Node.js)
- Visual Studio Code or another code editor

## Run locally on Windows

1. Extract the ZIP file.
2. Open the extracted `SchoolDocs-Final` folder in VS Code.
3. Select **Terminal → New Terminal**.
4. Install the dependencies:

   ```bash
   npm install
   ```

5. Create the first registrar account by setting private environment variables in the same PowerShell terminal. Replace the sample values with your own:

   ```powershell
   $env:ADMIN_EMAIL="registrar@your-school.edu"
   $env:ADMIN_PASSWORD="Use-A-Unique-Password-12+"
   $env:SESSION_SECRET="Use-A-Long-Random-Secret-At-Least-32-Characters"
   npm start
   ```

   The registrar account is created on the first run when both `ADMIN_EMAIL` and `ADMIN_PASSWORD` are provided. If you close the terminal, these temporary PowerShell variables are cleared; set them again before restarting the server. The registrar account itself remains in the local database.

6. Open this address in your browser:

   `http://localhost:3000`


### Stop the local server

Press `Ctrl + C` in the VS Code terminal.

## Project structure

```text
SchoolDocs-Final/
├── public/
│   └── index.html       # Responsive website interface
├── data/                # Created automatically; local JSON database
├── .env.example         # Environment variable examples
├── .gitignore
├── package.json
├── package-lock.json
├── render.yaml          # Render deployment configuration
├── server.js            # Express API and application server
└── README.md
```

##
## Important privacy and production limitations

The Learner Reference Number (LRN) is sensitive student information. Use sample/test records only while developing or demonstrating this project. Keep the GitHub repository private during development and never publish student names, LRNs, email addresses, passwords, or database files.

This is a school-project prototype, not a production-approved student records system. Before real school use, the school/DepEd data protection and IT personnel should review and approve it. A production version should include, at minimum:

- A managed PostgreSQL database with backups and access controls
- A persistent session store and secure session configuration
- CSRF protection, rate limiting, account recovery, and school-verified student accounts
- Registrar authorization management and audit logs
- HTTPS, privacy notice, retention/deletion policy, and a security review
- School-approved document requirements, fees, processing timelines, and pickup procedures
- Proper deployment monitoring and backup/restore testing


