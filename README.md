
# BarberIQ

**A digital booking and business management platform for modern barber shops.**

BarberIQ is a web-based platform developed for **Black Royalty Barber**, designed to improve the way customers book appointments and how the business manages its booking operations.

The project aims to replace manual appointment coordination with a structured digital experience, making it easier for customers to schedule services while providing the business with tools to manage appointments and administrative activities.

**Live Website:** https://barberiq-five.vercel.app/

---

## Project Overview

BarberIQ was developed as a client-focused software solution to address the challenges associated with manual appointment booking and booking administration in a barber shop environment.

The platform provides a public-facing business website, an online appointment booking system, customer booking management and a secure administrative interface.

The application is designed around two primary user groups:

- **Customers:** Discover services, select a barber, book appointments and manage existing bookings.
- **Administrators:** Access a protected dashboard and manage administrative operations.

---

## Key Features

### 1. Business Website
- Responsive website for Black Royalty Barber.
- Business information and service presentation.
- Navigation to booking and appointment management.
- Contact and social media information.

### 2. Online Appointment Booking
- Browse available barber services.
- Select a preferred barber or first available option.
- Choose an appointment date and time.
- Retrieve appointment availability dynamically.
- Prevent duplicate bookings for the same appointment slot.
- Automatic booking confirmation.
- Unique booking reference generation.

### 3. Customer Booking Management
- Retrieve existing bookings using customer details.
- Email-based magic-link authentication.
- Online appointment rescheduling and cancellation.
- Booking modification restrictions based on appointment time.

### 4. Administrative Authentication
- Secure administrator login.
- Password recovery and reset functionality.
- Server-side authentication verification.
- Role-based administrator access.

### 5. Administrative Interface
- Protected administration area.
- Integration with Supabase authentication and database services.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Next.js 16 | Full-stack web application framework |
| React 19 | User interface development |
| TypeScript | Type-safe application development |
| CSS Modules | Component-level styling |
| Supabase | Backend services and database |
| PostgreSQL | Relational data storage |
| Supabase Auth | User authentication |
| Vercel | Production hosting and deployment |
| Git & GitHub | Version control and source management |

---

## System Architecture

BarberIQ follows a full-stack web application architecture.

The frontend is developed using Next.js and React, while Supabase provides database and authentication services.

Next.js API routes handle server-side operations such as appointment availability, booking creation, customer booking management and administrator verification.

The application communicates with Supabase to retrieve and manage the information required by the booking and administrative workflows.

---

## Security Considerations

Security was considered throughout the development process.

- Environment variables are used for application configuration.
- Supabase service-role credentials are kept server-side.
- Administrative access is verified on the server.
- Customer authentication uses email-based magic links.
- Supabase Row Level Security (RLS) is enabled on the database.
- Private application source code is maintained in a separate repository.

---

## Deployment

The application is deployed using Vercel and connected to a private GitHub source repository.

**Production URL:** https://barberiq-five.vercel.app/

The production build completes successfully, including TypeScript validation and Next.js page generation.

---

## Future Development

Potential future improvements include:

- Live barber queue management.
- Estimated waiting-time calculations.
- Predictive queue intelligence.
- Further administrative reporting and business analytics.
- Integration with payment processing systems.

---

## Project Information

| Attribute | Details |
|---|---|
| Project | BarberIQ |
| Client | Black Royalty Barber |
| Project Type | Client-focused web application |
| Category | Appointment Booking & Business Management |
| Development Period | December 2026 |
| Deployment | Vercel |
| Status | Deployed; production testing ongoing |

---

**BarberIQ — Making barber shop appointment management more accessible and organised.**
