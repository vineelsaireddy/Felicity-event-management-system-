# Felicity Event Management System

## Introduction
The Felicity Event Management System is a centralized platform designed to streamline the organization and participation of events during the Felicity fest. It brings order to the chaos of managing registrations, clubs, participants, merchandise sales, and hackathon teams by replacing fragmented tools like forms and spreadsheets with a single robust solution.

## Technology Stack & Libraries Used

### Frontend
- **React (`react`, `react-dom`)**: Used as the core framework for building the user interface. It allows for a component-based architecture, making the UI modular, reusable, and easy to manage.
- **React Router (`react-router-dom`)**: Handles client-side routing, enabling seamless navigation between dashboards, event details, and profile pages without full page reloads.
- **Tailwind CSS (`tailwindcss`)**: A utility-first CSS framework chosen for rapid UI development and ensuring responsive, modern design aesthetics without writing custom CSS from scratch.
- **Axios (`axios`)**: A promise-based HTTP client used for making API requests to the backend. Chosen over native `fetch` for its automatic JSON transformation and easier error handling.

### Backend
- **Node.js & Express.js (`express`)**: The runtime and web framework used for building the RESTful API. Express provides a minimal and flexible architecture for handling routes and middleware.
- **MongoDB & Mongoose (`mongoose`)**: MongoDB serves as the NoSQL database, offering flexibility in defining schemas. Mongoose is used as an ODM (Object Data Modeling) library to enforce strict schema validation and simplify database interactions.
- **Authentication (`bcryptjs`, `jsonwebtoken`)**: 
  - `bcryptjs` is used to securely salt and hash user passwords before storing them in the database.
  - `jsonwebtoken` (JWT) is used for stateless authentication and securing API endpoints via role-based access control (Participant, Organizer, Admin).
- **File Uploads (`multer`)**: Middleware used for handling `multipart/form-data`, specifically chosen to process and temporarily store file uploads like payment proof images for merchandise purchases.
- **Ticketing & Email (`qrcode`, `nodemailer`)**:
  - `qrcode` generates unique QR codes for event tickets and merchandise purchases for simple and secure on-ground verification.
  - `nodemailer` is used to automatically dispatch confirmation emails and ticket details to users post-registration or purchase approval.
- **Validation (`express-validator`)**: Middleware for validating and sanitizing incoming request bodies to ensure data integrity and prevent injection attacks.

## Core System Implementation

The core requirements of the platform (amounting to the 70-mark base system) have been fully implemented with robust workflows encompassing distinct user behaviors.

### 1. User Roles & Security
- **Role-Based System**: Strictly segregated user environments—Participants, Organizers, and Admins. Role swapping is explicitly prevented at the API level.
- **Authentication**: JWT-based session management with robust hashed credentials stored via `bcryptjs`. Specific signup flows differ for internal (IIIT) vs external participants (via email domain validation).

### 2. Participant Workflow
- **Dashboards & Preferences**: Participants can select fields of interest and follow clubs during onboarding. The dashboard gives precise historical data on attended vs. cancelled events.
- **Event Interactions & Searching**: Comprehensive partial and fuzzy matching to browse events and dynamic filtering based on tags/followed clubs.
- **QR-Backed Ticketing**: After successful normal event registrations or merchandise purchases, users receive a unique Ticket ID encapsulated as a QR Code along with an email summary.

### 3. Organizer Workflow
- **Event Creation**: Organizers are provisioned directly by Admins. They can create Normal Events or Merchandise Sales with full control over registration limits, form structure, and ticketing deadlines.
- **Event Analytics**: A unified dashboard highlights registration statuses, ongoing revenue metrics, and detailed participant lists that can be filtered and managed.

### 4. Admin Workflow
- **System Administration**: Pure supervisory controls. They create clubs/organizer entities and resolve password issues, acting as the sole trusted root level authority to ensure organizational data integrity.

## Advanced Features Implemented

### Tier A: Core Advanced Features (2 / 2 Implemented)

**1. Hackathon Team Registration**
- **Justification**: Hackathons are a major part of Felicity. Handling team registrations natively eliminates the need to cross-reference individual registrations via external forms.
- **Approach & Design**: A team leader creates a team and retrieves a unique join code. Other members use this code to join. The registration is marked complete only when the required team size is met securely on the backend.
- **Technical Decisions**: A dedicated `Team` model links multiple `Participant` references. Custom logic ensures teams cannot exceed the set size limit and generates tickets securely in bulk once formed.

**2. Merchandise Payment Approval Workflow**
- **Justification**: Eliminates ambiguity in payments and "screenshots for confirmation" limbo. It gives organizers a unified dashboard to verify manual payments securely before issuing merchandise QR tickets.
- **Approach & Design**: Users purchase a product and upload a screenshot of their transaction via a file upload form (handled by Multer). The order is stuck in a "Pending" stage. Organizers have a dedicated approval interface to view the image, verifying transactions, and Accept/Reject them. Stock is decremented and a QR is generated only upon full approval.
- **Technical Decisions**: Implemented using the `Order` model representing merchandise purchases with precise state machines (`Pending`, `Approved`, `Rejected`).

### Tier B: Real-Time & Communication Features (2 / 2 Implemented)

**1. Real-Time Discussion Forum**
- **Justification**: Facilitates direct communication between participants and organizers regarding specific events, resolving queries systematically rather than creating chaotic external messaging groups.
- **Approach & Design**: Integrated directly onto the Event Details page, registered participants can publicly ask questions and organizers can moderate or answer.
- **Technical Decisions**: Integrated via a RESTful approach paired with dynamic polling on the frontend. A `ForumMessage` model tracks individual messages tightly coupled to specific events and users.

**2. Organizer Password Reset Workflow**
- **Justification**: Organizers are manually provisioned by Admins and do not have access to a standard self-registration. A secure administrative workflow is required in cases where an organizer loses account access.
- **Approach & Design**: Organizers request a password reset which puts them in a queue. The Admin sees a list of pending requests on a dashboard, approves them, and shares the newly auto-generated credentials externally.
- **Technical Decisions**: Created a distinct `PasswordReset` model interconnected with the Admin dashboard. The backend auto-generates a secure, temporary string through a cryptographically safe utility upon the Admin's explicit authorization.

### Tier C: Integration & Enhancement Features (1 / 1 Implemented)

**1. Anonymous Feedback System**
- **Justification**: Allows the Fest Team to measure event quality and gather genuine feedback for future iterations without compromising the identity of the reporting students.
- **Approach & Design**: Post-event, attendees who were marked as present can leave a 1-5 star rating and detailed qualitative comments. Organizers see aggregated metrics and individual comments, fully scrubbed of user details.
- **Technical Decisions**: A `Feedback` model links the specific review to the event but deliberately abstracts the participant's direct reference from the organizer's resulting payload view to enforce anonymity securely at the API level.

## Setup and Installation Instructions

Follow these steps to run the Felicity Event Management System locally on your machine.

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (Running locally or an Atlas connection string)

### 1. Environment Setup
Create a `.env` file in the `backend/` directory using `.env.example` as a template:
```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
EMAIL_USER=your_email_address
EMAIL_PASS=your_email_app_password
```

### 2. Backend Setup
Navigate to the backend directory, install dependencies, and start the server:
```bash
cd backend
npm install
npm run dev
```
*(Optional)* Create the default Admin account by running the setup script (if not dynamically created):
```bash
npm run setup:admin
```
The backend will run on `http://localhost:5000`.

### 3. Frontend Setup
Navigate to the frontend directory, install dependencies, and start the React application:
```bash
cd frontend
npm install
npm start
```
The frontend will run on `http://localhost:3000`.
