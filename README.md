# Theatre Ticket Booking Management System

A full-stack Theatre Ticket Booking Management System developed using Spring Boot, MySQL, and a responsive frontend. The application allows users to add, view, update, and manage theatre ticket bookings through a RESTful API with an attractive and user-friendly interface.

## Technology
- Java 21, Spring Boot 3.3.5
- Spring Web, Spring Data JPA, Hibernate
- MySQL 8
- HTML5, CSS3, Bootstrap 5
- Vanilla JavaScript (`fetch()`)
- Maven, Eclipse IDE

## Features
- Add new theatre ticket bookings.
- View all booking records.
- Update existing booking details.
- Delete/cancel bookings.
- Automatically generate booking IDs.
- Calculate total ticket price.
- Manage customer and movie details.
- Store booking and show information.
- Responsive and user-friendly dashboard.

## Run in Eclipse / STS
1. Install JDK 21, Maven, MySQL 8, and Eclipse IDE.
2. Clone or download the project ZIP from GitHub.
3. Open MySQL Workbench and create the required database.
4. Open `src/main/resources/application.properties` and configure your MySQL username, password, and database connection.
5. Import the project into Eclipse: **File → Import → Existing Maven Projects**.
6. Select the project folder and click Finish.
7. Right-click `TheatreBookingApplication.java` → **Run As → Java Application** (or Spring Boot App).
8. Open **http://localhost:8080/** in your browser.

## API Endpoints

Base URL: `/api/v1/theatre-bookings`

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/theatre-bookings` | Add a new booking |
| GET | `/api/v1/theatre-bookings` | View all bookings |
| GET | `/api/v1/theatre-bookings/{id}` | Get booking by ID |
| PUT | `/api/v1/theatre-bookings/{id}` | Update booking details |

## Architecture
1. **Presentation Layer:** HTML, CSS, Bootstrap, and JavaScript provide the user interface.
2. **Controller Layer:** `TheatreController` handles REST API requests.
3. **Business Layer:** `TheatreService` and `TheatreServiceImpl` handle booking operations and business logic.
4. **Persistence Layer:** `TheatreRepository` extends `JpaRepository` to perform database operations.
5. **Database Layer:** `TheatreBooking` entity maps booking information to the MySQL database.

## Notes
- Booking IDs are generated automatically.
- Booking details are stored in MySQL.
- Spring Data JPA and Hibernate manage database operations.
- JavaScript `fetch()` connects the frontend with the backend REST API.
- Bootstrap provides responsive styling.

## Output

<img width="1906" height="798" alt="Theatre Ticket Booking Management System" src="https://theatre-ticket-booking-management-system.onrender.com/" />

## Local Host Link

http://localhost:8080/







<img width="1920" height="1080" alt="1" src="https://github.com/user-attachments/assets/73b2feea-2b68-4cf9-8beb-5b3c6a1d4055" />


<img width="1920" height="1080" alt="2" src="https://github.com/user-attachments/assets/9e06a870-dfde-4a3b-8718-85a58ef9686e" />

<img width="1920" height="1080" alt="3" src="https://github.com/user-attachments/assets/dcfeb16d-9f61-4882-b446-7d0274005b18" />


<img width="1920" height="1080" alt="4" src="https://github.com/user-attachments/assets/ae185697-d8a0-4246-967b-20bdd20612ef" />

## Live Deployment

🚀 **Theatre Ticket Booking Management System**
https://theatre-ticket-booking-management-system.onrender.com/
