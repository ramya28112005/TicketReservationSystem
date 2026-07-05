# 🚆 Railway Ticket Reservation System

A web-based Railway Ticket Reservation System developed using **ASP.NET Web Forms (C#)** and **SQL Server**. The application allows users to register, log in, book train tickets, choose seats, and generate booking confirmations. It also includes an administrative dashboard for managing reservations.

> **Live Demo:** https://ticketreservationramya.somee.com  
> **Source Code:** https://github.com/ramya28112005/TicketReservationSystem

---

## Project Overview

This project was developed to simulate a real-world railway ticket booking system while gaining hands-on experience in ASP.NET Web Forms and SQL Server. It demonstrates user authentication, database integration, session management, and role-based authorization through a complete booking workflow.

---

## Key Features

### User Module
- User Registration
- Secure Login
- Train Ticket Booking
- Source & Destination Selection
- Travel Date Selection
- Seat Selection
- Booking Confirmation
- Printable Ticket
- Session-Based Logout

### Admin Module
- Admin Authentication
- View All Bookings
- Manage Reservation Records

---

## Technology Stack

| Category | Technologies |
|----------|--------------|
| Frontend | HTML5, CSS3 |
| Backend | ASP.NET Web Forms (C#) |
| Database | Microsoft SQL Server |
| Data Access | ADO.NET |
| IDE | Visual Studio |
| Authentication | Session Management |

---

## Project Architecture

```
User
 │
 ▼
Login / Register
 │
 ▼
Authentication
 │
 ├──────────────┐
 ▼              ▼
User          Admin
 │              │
 ▼              ▼
Book Ticket  View Bookings
 │
 ▼
Confirmation
 │
 ▼
Logout
```

---

## Project Structure

```
TicketReservationSystem
│
├── Home.aspx
├── Register.aspx
├── Login.aspx
├── Booking.aspx
├── Confirmation.aspx
├── Admin.aspx
├── About.aspx
├── Web.config
├── App_Data/
├── Content/
├── Scripts/
└── Database/
```

---

## Database

### Users

| Field | Type |
|------|------|
| UserId | INT (Primary Key) |
| Username | VARCHAR |
| Password | VARCHAR |
| Role | VARCHAR |

### Tickets

| Field | Type |
|------|------|
| TicketId | INT (Primary Key) |
| UserId | INT |
| Source | VARCHAR |
| Destination | VARCHAR |
| TravelDate | DATE |
| SeatNo | VARCHAR |

---

## Getting Started

### Prerequisites

- Visual Studio 2022
- .NET Framework 4.8
- SQL Server
- SQL Server Management Studio (SSMS)

### Installation

1. Clone the repository

```bash
git clone https://github.com/ramya28112005/TicketReservationSystem.git
```

2. Open the solution in Visual Studio.

3. Create a SQL Server database named **TicketDB**.

4. Execute the SQL scripts.

5. Update the SQL Server connection string inside **Web.config**.

6. Build and run the application.

---

## Screenshots

Add screenshots of:

- Home Page
- Registration
- Login
- Booking Page
- Confirmation Page
- Admin Dashboard

---

## Future Enhancements

- Online Payment Integration
- Email Ticket Confirmation
- Train Schedule Management
- Seat Availability Tracking
- Responsive User Interface
- QR Code Tickets

---

## Author

**Ramya V**

B.Sc. Computer Science

Aspiring Software Developer | Data Analyst

GitHub: https://github.com/ramya28112005

---

## License

This project is developed for educational and portfolio purposes.
