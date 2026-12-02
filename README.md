# \# DUO8 – UCC Information Technology Department Portal



## **## 1. Project Overview**



The DUO8 UCC Information Technology Department Portal is a web-based application developed to provide students and visitors with information about the University of the Commonwealth Caribbean's Information Technology Department.



The portal also provides an administrative area where authorized staff can manage department information, including courses, staff records and submitted messages.



The application was developed using Laravel, PHP, MySQL, HTML, CSS and JavaScript, with Progressive Web Application (PWA) functionality.



## **## 2. Project Features**



\### Public Features

\- Home page with information about the IT Department.

\- Courses page displaying available IT courses.

\- Staff page displaying department staff information.

\- Admissions page providing relevant admissions information.

\- Contact page allowing visitors to submit messages.



\### Administrative Features

\- Secure administrator login and logout.

\- Administrative dashboard.

\- View, add, edit and delete course records.

\- View, add, edit and delete staff records.

\- View and delete submitted messages.



\### Progressive Web Application (PWA)

\- Web app manifest.

\- Service worker registration.

\- Offline fallback page.

\- Caching of eligible public pages and website resources.

\- Application branding and installation support.

## 

## **## 3. Technologies Used**



\- \*\*Frontend:\*\* HTML, CSS, JavaScript and Blade.

\- \*\*Backend:\*\* PHP and Laravel.

\- \*\*Database:\*\* MySQL.

\- \*\*Database Management:\*\* phpMyAdmin.

\- \*\*Local Development Environment:\*\* XAMPP.

\- \*\*Dependency Management:\*\* Composer and npm.

\- \*\*PWA Package:\*\* erag/laravel-pwa.



## **## 4. System Requirements**



Before installing the project, ensure that the following are available:



\- XAMPP with Apache and MySQL.

\- PHP with the required Laravel extensions enabled.

\- Composer.

\- Node.js and npm.

\- A modern web browser.



## **## 5. Installation and Setup**



*### Step 1: Obtain the Project*



Download or clone the DUO8 project repository.



Place the project folder in the appropriate development directory.



*### Step 2: Install PHP Dependencies*



Open a terminal in the project folder and run:



```bash

composer install

```



*### Step 3: Configure the Environment*



Create a local environment file by copying `.env.example` and naming the copy `.env`.



Configure the database connection in the `.env` file to match your local MySQL setup.



The database name used by this project is:



`itportal`



Set the appropriate database host, port, username and password.



Configure the administrator password using the environment variable expected by the database seeder.



*### Step 4: Generate the Application Key*



Run:



```bash

php artisan key:generate

```



*### Step 5: Create the Database*



1\. Start Apache and MySQL in XAMPP.

2\. Open phpMyAdmin.

3\. Create a database named `itportal`.



*### Step 6: Run Database Migrations and Seeders*



Run:



```bash

php artisan migrate --seed

```



This creates the required database tables and inserts the project's sample records.



*### Step 7: Install Frontend Dependencies*



Run:



```bash

npm install

```



Then build the frontend assets:



```bash

npm run build

```



*### Step 8: Start the Application*



Run:



```bash

php artisan serve

```



Open the local application address displayed in the terminal in your web browser.



## **## 6. Database Information**



The project uses a MySQL database named `itportal`.



The main database tables include:



\- \*\*users:\*\* Stores user and administrator account information.

\- \*\*courses:\*\* Stores IT course information.

\- \*\*staff:\*\* Stores department staff information.

\- \*\*messages:\*\* Stores messages submitted through the contact page.



## **## 7. Administrator Access**



The administrator can access the administrative section through the admin login page.



Administrator credentials are configured locally and should be provided separately through the appropriate secure method.



For security reasons, passwords and private environment configuration should not be included in this README or submitted publicly.

## 

## **## 8. Project Team**



\*\*Team Name:\*\* DUO8



| Team Member | Contribution |

|---|---|

|||Afrianna Nelson 20253880– Public Website Development|||



Developed the public-facing website.



Worked on the design, layout and styling of the public pages.



Developed the Home, Courses, Staff, Admissions and Contact pages.



Worked on presenting department information in a clear and user-friendly format.



Collaborated on integrating the public website into the Laravel application.



|||Gabrielle Lewis 20243315 – Administrative System Development|||



Developed the administrative section of the portal.



Worked on the administrator login and authentication functionality.



Developed the admin dashboard.



Implemented course, staff and message management functionality.



Conducted application testing to identify errors and areas requiring improvement.



Collaborated on integrating the administrative system into the Laravel application.|



|||Joint Contributions|||



Both team members worked together on:



Integrating the public website and administrative system into Laravel.



Connecting the application to the MySQL database.



Developing and configuring the Progressive Web Application (PWA).



Troubleshooting errors and debugging application issues.



Making corrections and improvements to the application.



Reviewing functionality and ensuring the different sections worked together.



Preparing the completed application for demonstration and submission.



Both members contributed to the overall development process and collaborated to produce the final DUO8 Information Technology Department Portal.



## **## 9. Use of Artificial Intelligence**



Artificial intelligence tools were used in accordance with the lecturer's Tier 2 AI Planning guidelines.



AI assistance was used for planning, understanding programming concepts, explaining errors and supporting project documentation.



The PHP, SQL, HTML and CSS submitted for the project were written by the student developers.

## 

## **## 10. Security Notes**



\- Do not share the `.env` file.

\- Do not publish administrator passwords or database credentials.

\- Use secure passwords for administrator accounts.

\- Use HTTPS when deploying the application publicly, particularly for PWA functionality.


## **## 11.Certification Statement**

We certify that this project was developed through the contributions of both team members. We have reviewed the application and understand the features and code implemented as part of this project.

Team Members:

Afrianna Nelson
Signature: A.Nelson

Gabrielle Lewis
Signature: G.Lewis

Date: 1/12/2026.

\---

\*\*DUO8 – UCC Information Technology Department Portal\*\*

