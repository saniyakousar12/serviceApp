# QuickServe – Localized Service Discovery and Booking App

A full-stack, role-based service marketplace that connects customers with verified local service providers for repairs, cleaning, electrical work, plumbing, and other home services.

QuickServe simplifies local service discovery by allowing customers to search for professionals, compare ratings, check availability, and book services through a time-slot-based scheduling system.

The platform provides dedicated dashboards for customers, service providers, and administrators, supported by secure JWT authentication, location-based filtering, booking management, and an integrated review system.

---

## 🚀 Key Features

### 1. 🔐 Authentication & Role Management
- Secure user registration and login.
- JWT-based stateless authentication.
- Role-based access control (RBAC).
- Separate access permissions for customers, service providers, and administrators.
- Protected backend endpoints.
- User profile and role management.

### 2. 🔍 Service Discovery & Listings
- Service providers can create and manage service listings.
- Search services by category and location.
- Filter services based on price, ratings, and availability.
- Area-based service discovery using latitude and longitude.
- Update listing details and availability.
- Admin approval system before listings become publicly discoverable.

### 3. 📅 Booking & Scheduling
- Providers can create and manage available time slots.
- Customers can select dates using a booking calendar.
- Display available time slots for service selection.
- Customers can add additional booking notes.
- Booking status tracking and booking history.
- Providers can manage incoming booking requests.

### 4. ⭐ Reviews & Feedback
- Customers can submit ratings and reviews after service completion.
- Reviews are associated with actual bookings.
- Display service-specific and provider-specific reviews.
- Calculate average provider ratings.
- Improve transparency and customer trust.

### 5. 🛡️ Admin Dashboard & Moderation
- Approve or reject service listings.
- Manage and moderate users.
- Review services before publishing.
- Add administrative notes during listing review.
- Monitor platform activities.
- View analytics, including:
  - Total users.
  - Total listings.
  - Total bookings.
  - Average ratings.
  - Daily booking statistics.
  - Service category distribution.

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | Tailwind CSS | Responsive user interfaces |
| Frontend | Axios | REST API communication |
| Backend | Java | Core application development |
| Backend | Spring Boot | REST APIs and business logic |
| Security | Spring Security | Authentication and authorization |
| Security | JWT | Stateless authentication |
| ORM | Hibernate (JPA) | Object-relational mapping |
| Database | MySQL | Relational data persistence |
| Version Control | Git & GitHub | Source code management |
| API Testing | Postman | API testing and verification |
| Backend IDE | IntelliJ IDEA | Backend development |
| Frontend IDE | VS Code | Frontend development |

---

## 🏗️ System Architecture

QuickServe follows a **Three-Tier Client–Server Architecture**, separating the presentation layer, application layer, and database layer.

### Architecture Overview

```mermaid
flowchart TD
    A[Users: Customer / Provider / Admin] --> B[Frontend UI Layer]
    B --> C[API Gateway / Controllers]
    C --> D[Spring Boot Backend]

    D --> E[Authentication & Authorization]
    D --> F[Profile & Role Management]
    D --> G[Service Listing Management]
    D --> H[Search & Geo-filter]
    D --> I[Booking & Calendar Scheduler]
    D --> J[Rating & Review Engine]
    D --> K[Admin Moderation & Analytics]

    E --> L[(MySQL Database)]
    F --> L
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L
```

### 1. Presentation Layer (Frontend)
Responsible for providing role-based user interfaces.

- Customer dashboard.
- Service provider dashboard.
- Admin dashboard.
- Booking calendar.
- Service discovery and listing pages.
- Reviews and ratings interface.

Tailwind CSS is used for responsive styling, while Axios handles communication with backend REST APIs.

### 2. Application Layer (Backend)
Built using Spring Boot.

Responsible for:
- Authentication and authorization.
- User and profile management.
- Service listing operations.
- Location-based search and filtering.
- Booking and scheduling.
- Review and rating management.
- Admin approval and moderation.

The backend follows a layered Controller–Service–Repository architecture.

### 3. Database Layer
MySQL provides relational data storage.

Hibernate (JPA) handles object-relational mapping between Java entities and database tables.

Foreign keys, database constraints, and transactional operations help maintain data integrity.

---

## 📦 Application Modules

The project was developed through five functional milestones.

| Module | Description |
|---|---|
| Module 1 | Authentication & Role Management |
| Module 2 | Service Listing & Discovery |
| Module 3 | Booking & Scheduling |
| Module 4 | Reviews & Feedback |
| Module 5 | Admin Approval & Analytics |

### Module 1 – Authentication & Role Management

Implements secure user access and role-based permissions.

**Functionalities:**
- User registration and login.
- JWT token generation and validation.
- Spring Security integration.
- Role-based route and API protection.
- Profile and role management.

### Module 2 – Service Listing & Discovery

Enables providers to publish their services and customers to discover them.

**Functionalities:**
- Create, update, and delete service listings.
- Toggle service availability.
- Search by category, location, price, and rating.
- Geolocation-based filtering using latitude and longitude.

### Module 3 – Booking & Scheduling

Implements a time-slot-based service booking mechanism.

**Functionalities:**
- Providers create and manage time slots.
- Customers select available dates and slots.
- Booking calendar with date selection.
- Additional booking notes.
- Booking status management and history.

### Module 4 – Reviews & Feedback

Introduces a transaction-based feedback mechanism.

**Functionalities:**
- Submit ratings and comments after completed bookings.
- Associate reviews with specific bookings.
- Display reviews for services and providers.
- Calculate average ratings.

### Module 5 – Admin Approval & Analytics

Provides administrative control over platform operations.

**Functionalities:**
- Approve or reject service listings.
- Manage users and services.
- Add admin notes during listing reviews.
- Monitor platform activities.
- Display analytics through dashboard charts and KPI cards.

---

## 🗄️ Database Design

QuickServe uses MySQL with six core relational tables.

| Table | Purpose |
|---|---|
| `users` | Stores customer, provider, and admin accounts |
| `provider_profile` | Stores provider business information |
| `listings` | Stores services offered by providers |
| `time_slots` | Stores provider availability windows |
| `bookings` | Stores customer bookings and booking status |
| `reviews` | Stores customer ratings and feedback |

### Database Relationships

- **User → Provider Profile:** One-to-One.
- **Provider → Listings:** One-to-Many.
- **Listing → Time Slots:** One-to-Many.
- **Customer → Bookings:** One-to-Many.
- **Listing → Bookings:** One-to-Many.
- **Booking → Review:** Reviews reference the associated booking.

### Important Database Design Decisions

- Unique `provider_id` ensures one business profile per provider.
- Latitude and longitude fields support geographical service discovery.
- Listing approval status maintains administrative control.
- Availability flags help identify available services and time slots.
- Booking references establish traceability between customers, providers, and services.
- Foreign keys and transactional operations help maintain relational integrity.

---

## 🔄 End-to-End Booking Workflow

```mermaid
flowchart TD
    A[User Registration / Login] --> B[JWT Authentication]
    B --> C[Provider Creates Service Listing]
    C --> D[Provider Creates Time Slots]
    D --> E[Admin Reviews Listing]
    E --> F{Listing Approved?}
    F -->|No| G[Listing Rejected]
    F -->|Yes| H[Listing Published]
    H --> I[Customer Searches Services]
    I --> J[Filters by Category, Location and Rating]
    J --> K[Selects Available Time Slot]
    K --> L[Confirms Booking]
    L --> M[Provider Manages Booking]
    M --> N[Service Completed]
    N --> O[Customer Submits Review]
```

### Booking Process Explained

1. A user registers and selects the appropriate role.
2. The backend authenticates the user and issues a JWT.
3. A service provider creates a service listing and publishes available time slots.
4. The listing is submitted for administrative review.
5. The administrator approves or rejects the listing.
6. Approved listings become available for customer discovery.
7. Customers search and filter services based on their requirements.
8. Customers select an available time slot and provide booking notes.
9. The booking is submitted and stored in the database.
10. The provider manages the incoming booking request and its status.
11. After service completion, customers can submit ratings and reviews.

---

## 🔒 Security Implementation

QuickServe uses Spring Security and JWT to protect application resources.

**Authentication:**
- User credentials are validated during login.
- JWT tokens are used for stateless authentication.
- Protected API requests require valid authentication.

**Authorization:**
- Role-based access control.
- Customers access booking and review functionalities.
- Providers manage their listings and availability.
- Administrators manage approvals and platform operations.

This separation ensures users can access only the functionalities permitted by their assigned roles.

---

## 🖥️ Application Screens

The application includes dedicated screens for different user operations.

| Screen | Functionality |
|---|---|
| Login Page | Email/password authentication |
| Calendar Page | Date selection and available time-slot booking |
| Service Listings | Provider listing management |
| Time Slot Management | Create and manage provider availability |
| Admin Dashboard | Platform statistics and analytics |
| Reviews Page | Ratings and customer feedback |

---

## 📁 Project Development Approach

QuickServe was developed using a modular, five-milestone approach.

Each milestone introduced a functional module that built upon the previous implementation.

This approach helped organize development, testing, and evaluation while maintaining separation of responsibilities.

**Development practices:**
- Layered backend architecture.
- Modular feature development.
- REST API-based communication.
- Relational database design.
- Postman API testing.
- Git and GitHub version control.
- Team collaboration under mentor guidance.

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- Java JDK
- Maven or Gradle, depending on the project configuration.
- MySQL Server
- Node.js and npm (if your frontend uses a Node-based build setup).
- IntelliJ IDEA
- Visual Studio Code
- Git

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Navigate into the project directory:

```bash
cd QuickServe
```

### 2. Database Configuration

1. Start your MySQL server.
2. Create a database for QuickServe.
3. Configure your database connection in the Spring Boot application's `application.properties` or `application.yml`.

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/quickserve
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Adjust the configuration according to your actual project settings.

### 3. Backend Setup

Open the backend project in IntelliJ IDEA.

Configure the required database credentials and JWT-related environment properties.

Build and run the Spring Boot application using the build tool configured in your project.

For Maven projects:

```bash
mvn clean install
mvn spring-boot:run
```

### 4. Frontend Setup

Navigate to the frontend directory, if maintained separately.

Install the dependencies:

```bash
npm install
```

Start the frontend using the development script defined in your `package.json`.

```bash
npm run dev
```

**Note:** Update the commands and configuration values to match your actual repository structure and environment.

---

## 📈 Project Outcomes

The project successfully demonstrates the implementation of:

- Separate dashboards for customers and service providers.
- JWT-based authentication and role-based authorization.
- Location-aware service discovery.
- Time-slot-based booking and scheduling.
- Provider profile and service management.
- Booking history and review management.
- Administrative approval and moderation.
- Analytics dashboard with booking and category statistics.

---

## 🧠 Technical Skills Demonstrated

| Skill | Implementation |
|---|---|
| Java Backend Development | Spring Boot REST APIs |
| Backend Architecture | Controller–Service–Repository pattern |
| Authentication | Spring Security and JWT |
| Database Management | MySQL relational schema |
| ORM | Hibernate and JPA |
| Frontend Development | Tailwind CSS |
| API Integration | Axios |
| API Testing | Postman |
| Version Control | Git and GitHub |
| Software Engineering | Modular development and milestone-based delivery |

---

## 🔮 Future Enhancements

The following features can extend QuickServe into a more comprehensive service marketplace:

- Online payment gateway integration and automated invoicing.
- Email, SMS, and push notifications for booking updates.
- Map-based provider search with distance sorting.
- Live location tracking.
- Dedicated mobile applications for customers and providers.
- Recommendation engine for personalized service discovery.
- Provider verification through identity and document checks.

---

## 👥 Team & Project Information

| Attribute | Details |
|---|---|
| Project Name | QuickServe |
| Project Type | Full-Stack Web Application |
| Domain | Local Services Marketplace |
| Architecture | Three-Tier Client–Server Architecture |
| Backend | Java, Spring Boot |
| Frontend | Tailwind CSS, Axios |
| Database | MySQL |
| ORM | Hibernate (JPA) |
| Security | Spring Security, JWT |
| Development Approach | Five Milestones |
| Team Size | 3 Members |
| Guidance | Mentor-Guided Project |

---

## ⭐ Why QuickServe?

QuickServe addresses the challenges of fragmented local service discovery, unreliable provider information, and manual booking coordination.

By combining location-aware discovery, secure authentication, time-slot scheduling, booking-linked reviews, and administrative moderation, it provides a structured platform for connecting customers with local professionals.

**QuickServe – Discover Local Experts. Book Services. Build Trust.**

