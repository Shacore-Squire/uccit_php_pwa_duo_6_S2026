# UCC IT Department Portal – F2026

## Project and Duo Information

**Project Name:** UCC IT Department Portal  
**Institution:** University of the Commonwealth Caribbean  
**Department:** Information Technology  
**Semester:** Fall 2026  
**Duo Number:** [INSERT DUO NUMBER]

### Duo Members

| Member | Full Name | Student ID Number |

| Member 1 | Shacore Squire | 20243324 |
| Member 2 | Toni-Ann Lawrence | 20233066 |

## 1. Project Overview

The UCC IT Department Portal is a web-based Progressive Web Application (PWA) developed to provide students, faculty and visitors with convenient access to information and services offered by the Department of Information Technology.

The portal provides a central location for staff profiles, course information, admissions information, social media links and departmental contact services. It also includes an administrator section for managing website content.

## 2. Main Features

### Public Website
- Department homepage.
- Faculty and staff directory.
- Individual staff profiles.
- Staff contact information.
- IT course listings and descriptions.
- Admissions information and application links.
- UCC social media links.
- Contact the Department form.

### Administration
- Administrator login.
- Protected administrator dashboard.
- Add, edit and delete courses.
- Manage staff information.
- Upload staff photographs.
- View submitted departmental messages.

### Progressive Web Application
- Responsive interface.
- Installable web application.
- Web app manifest.
- Service worker integration.
- Offline caching functionality for configured resources and pages.

## 3. Technologies Used

- Frontend: HTML, CSS and JavaScript.
- Backend: PHP and Laravel.
- Database: MySQL.
- Local development environment: XAMPP.
- Dependency management: Composer and npm.
- Code editor: Phoenix.
- Browser testing: Google Chrome.

## 4. System Requirements

- PHP version compatible with the project.
- Composer.
- Node.js and npm.
- MySQL database.
- XAMPP or another compatible local development environment.
- Google Chrome or another modern browser.

## 5. Installation and Setup Instructions

### Step 1: Obtain the project

Download or clone the project repository from GitHub and open the project folder in a terminal.

### Step 2: Install PHP dependencies

Run:

```bash
composer install
```

### Step 3: Install frontend dependencies

Run:

```bash
npm install
```

### Step 4: Configure the environment

Copy `.env.example` and rename the copy to `.env`.

Update the database settings to match your local MySQL configuration:

```env
APP_NAME="UCC IT Department Portal"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ucc_it_department_portal
DB_USERNAME=root
DB_PASSWORD=
```

Do not use production credentials in a development environment.

### Step 5: Generate the application key

```bash
php artisan key:generate
```

### Step 6: Create the database

Create the database specified in the `.env` file using phpMyAdmin or MySQL.

### Step 7: Run database migrations and seeders

```bash
php artisan migrate --seed
```

### Step 8: Create the public storage link

```bash
php artisan storage:link
```

### Step 9: Start the Laravel server

```bash
php artisan serve
```

### Step 10: Start the frontend development server

Open a second terminal in the project directory and run:

```bash
npm run dev
```

### Step 11: Open the application

Visit:

`http://127.0.0.1:8000`

## 6. Administrator Test Login

The following account is intended for demonstration and testing purposes.

| Field | Test Information |

| Login page | Admin Login on the portal homepage |
| Email | admin@uccitportal.com |
| Password | UccAdmin@2026 |

## 7. Contribution Table

Complete this table to accurately reflect the work performed by each Duo member.

| Project Activity | Member Responsible | Contribution |

| Project planning and requirements | [MEMBER NAME] | [DESCRIBE CONTRIBUTION] |
| Frontend design and development | [MEMBER NAME] | [DESCRIBE CONTRIBUTION] |
| Backend development using Laravel | [MEMBER NAME] | [DESCRIBE CONTRIBUTION] |
| Database design and implementation | [MEMBER NAME] | [DESCRIBE CONTRIBUTION] |
| Administrator functionality | [MEMBER NAME] | [DESCRIBE CONTRIBUTION] |
| PWA implementation and testing | [MEMBER NAME] | [DESCRIBE CONTRIBUTION] |
| Testing and documentation | [MEMBER NAME] | [DESCRIBE CONTRIBUTION] |

## 8. AI Use Statement

Artificial intelligence tools were used as supporting resources during the development of this project. These tools assisted with understanding programming concepts, troubleshooting Laravel and PHP errors, reviewing code, improving documentation and providing guidance on testing the Progressive Web Application.

The Duo members were responsible for reviewing, adapting, testing and integrating the project components. AI-generated suggestions were not treated as automatically correct; code and recommendations were checked against the requirements and the working application.

All AI assistance is acknowledged in the prompt log below.

## 9. AI Prompt Log

| No. | AI Tool | Purpose / Prompt Summary | How the Output Was Used |

| 1 | ChatGPT | Help troubleshoot Laravel and MySQL configuration issues. | Used as guidance when resolving development environment problems. |
| 2 | ChatGPT | Review and correct Laravel course model, controller and validation code. | Suggestions were reviewed and applied to course management functionality. |
| 3 | ChatGPT | Assist with debugging administrator authentication and middleware. | Used to inspect authorization and route configuration. |
| 4 | ChatGPT | Explain Progressive Web App installation and offline testing. | Used as guidance during PWA testing. |


## 10. Screenshots and Evidence

The screenshots include:

1. Homepage displayed at phone screen size.
2. Faculty and Staff Directory.
3. Individual Staff Profile.
4. Courses page.
5. Admissions page.
6. Social Media page.
7. Contact the Department page.
8. Administrator Dashboard.
9. Administrator Course List.
10. Chrome Application panel showing the web app manifest and service worker.
11. Installed application window.
12. Offline page displayed during offline testing.

## 11. Certification Statement

We certify that this project represents the work completed by the two members of the Duo for the UCC IT Department Portal project.

We confirm that the contributions listed in this document accurately represent our participation in the project and that any supporting tools or resources used have been acknowledged.

## 12. Conclusion

The UCC IT Department Portal provides a centralized platform for accessing departmental information and services. It combines a public-facing website, administrative management functionality and Progressive Web Application capabilities to improve access to information and communication within the Department of Information Technology.
