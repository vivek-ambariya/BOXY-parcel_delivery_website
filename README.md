# 📦 BOXY – Smart Parcel Delivery System

> **One Ride. Many Destinations.**

BOXY is a full-stack web-based parcel delivery platform inspired by hyperlocal delivery services such as Rapido. It is designed to make local parcel delivery more flexible and efficient by supporting **multiple parcels and multiple delivery stops within a single booking**.

The platform provides a complete delivery workflow involving **Customers, Delivery Partners, and Administrators**, from booking and delivery assignment to tracking and payment.

---

## 🚀 Project Overview

Traditional parcel delivery systems generally focus on a single destination for each booking. BOXY introduces a more flexible approach by allowing users to:

- 📦 Add multiple parcels to one booking
- 📍 Add multiple delivery stops to one booking
- 🚴 Allow delivery partners to onboard whenever they want
- ✅ Allow delivery partners to accept or reject delivery requests
- 📊 Track delivery status throughout the workflow
- 🔐 Authenticate users using Email OTP
- 💳 Make online payments using Razorpay Test Mode
- 💵 Support Cash on Delivery
- 👨‍💼 Provide an administrative management panel

BOXY was developed as a full-stack academic project with a focus on applying real-world software development concepts to the logistics and parcel delivery domain.

---

## ✨ Key Features

### 👤 Customer Features

- User registration and login
- Email OTP authentication
- Create parcel bookings
- Add multiple parcels to a single booking
- Add multiple delivery stops
- Dynamically add or remove parcel details
- Dynamically add or remove delivery stops
- Enter individual details for every parcel
- Generate a unique tracking ID
- Track booking and delivery status
- View parcel and booking information
- Online payment through Razorpay Test Mode
- Cash on Delivery option
- View payment status
- View completed and previous bookings

---

## 📦 Multi-Parcel Delivery

BOXY allows users to add multiple parcels within a single booking.

For example:

```text
Single Booking
│
├── Parcel 1
├── Parcel 2
└── Parcel 3
```

Each parcel has its own information, including:

- Parcel description
- Parcel type
- Weight
- Size
- Additional notes

Each parcel is stored as an individual database record and linked to the main booking using a foreign key.

### Example

```text
Booking #BOX123
│
├── Parcel 1 → Documents → 0.5 kg
├── Parcel 2 → Electronics → 2 kg
└── Parcel 3 → Clothing → 1 kg
```

This ensures that the details of every parcel are independently maintained in the database.

---

## 📍 Multi-Stop Delivery

One of BOXY's main features is **Multi-Stop Delivery**.

Instead of creating separate bookings for multiple destinations, the customer can add several delivery stops to one booking.

### Traditional Approach

```text
Booking 1 → Stop A
Booking 2 → Stop B
Booking 3 → Stop C
```

### BOXY Approach

```text
              ┌── Stop A
              │
Pickup ───────┼── Stop B
              │
              └── Stop C
```

### Benefits

- Reduced number of bookings
- Better delivery efficiency
- Reduced time and effort
- Better utilization of delivery partners
- Convenient for users sending multiple parcels
- Centralized tracking through one booking

---

## 🚴 Delivery Partner Features

Delivery partners can independently register and onboard themselves on the platform.

### Partner Features

- Partner registration
- Partner login
- Profile management
- Online / Offline availability
- View available delivery requests
- Accept delivery requests
- Reject delivery requests
- View assigned bookings
- View parcel details
- View delivery stops
- Update delivery status
- Mark individual stops as delivered
- Confirm Cash on Delivery payments
- View completed deliveries

### Delivery Workflow

```text
Available
    ↓
Delivery Request
    ↓
Accepted
    ↓
Picked Up
    ↓
Out for Delivery
    ↓
Stop 1 Delivered
    ↓
Stop 2 Delivered
    ↓
All Stops Completed
    ↓
Payment
    ↓
Completed
```

---

## 👨‍💼 Admin Features

The Admin Panel provides centralized management of the platform.

### Admin can:

- Login securely
- View registered customers
- View delivery partners
- View all bookings
- View parcel information
- View delivery stops
- Monitor delivery status
- Manage delivery partners
- Monitor payment status
- Manage the overall delivery workflow

---

## 🔐 Email OTP Authentication

BOXY uses an **SMTP Email Server** for OTP-based authentication.

No Twilio or WhatsApp API is used in the current implementation.

### Authentication Flow

```text
Enter Email
     ↓
Generate OTP
     ↓
Send OTP through SMTP
     ↓
User enters OTP
     ↓
Verify OTP
     ↓
Authentication Successful
```

### OTP Features

- Random OTP generation
- Email-based OTP delivery
- OTP verification
- OTP expiration
- Retry control
- Session-based authentication

---

## 💳 Payment System

BOXY supports both online and offline payment methods.

### 1. Razorpay – Test Mode

Razorpay is integrated in **Test Mode** for demonstrating the online payment workflow.

```text
Delivery Completed
       ↓
Payment Page
       ↓
Select Online Payment
       ↓
Razorpay Test Checkout
       ↓
Payment Verification
       ↓
Database Updated
       ↓
Payment Status = Paid
       ↓
Booking Completed
```

> Razorpay Test Mode is used for academic demonstration and does not process real-money transactions.

### 2. Cash on Delivery

Users can also select Cash on Delivery.

```text
Delivery Completed
       ↓
Cash Payment Pending
       ↓
Delivery Partner Receives Cash
       ↓
Partner Confirms Cash Received
       ↓
Database Updated
       ↓
Payment Status = Paid
       ↓
Booking Completed
```

The delivery partner is responsible for confirming that the cash has been received.

---

## ⚡ Real-Time Workflow

BOXY follows a real-time role-based delivery workflow.

```text
Customer
   │
   │ Creates Booking
   ↓
Flask Backend
   │
   ↓
MySQL Database
   │
   ↓
Delivery Partner
   │
   │ Accepts Booking
   ↓
Delivery Status Updated
   │
   ↓
Customer Tracking
```

When the delivery partner changes the delivery status, the updated information is reflected in the customer tracking workflow.

---

## 🛠️ Technology Stack

### Frontend

- HTML5
- CSS3
- Bootstrap 5
- JavaScript

### Backend

- Python
- Flask

### Database

- MySQL
- XAMPP
- phpMyAdmin

### Authentication

- SMTP Email Server
- Email OTP

### Payment

- Razorpay Test Mode

### Development Tools

- Visual Studio Code
- Git
- GitHub
- XAMPP

---

## 🏗️ System Architecture

```text
                    ┌────────────────────┐
                    │      CUSTOMER      │
                    └─────────┬──────────┘
                              │
                              ↓
                    ┌────────────────────┐
                    │    WEB FRONTEND    │
                    │ HTML / CSS / JS /  │
                    │     Bootstrap      │
                    └─────────┬──────────┘
                              │
                              ↓
                    ┌────────────────────┐
                    │   FLASK BACKEND    │
                    │      Python        │
                    └──────┬─────┬───────┘
                           │     │
                 ┌─────────┘     └──────────┐
                 ↓                          ↓
       ┌────────────────────┐     ┌────────────────────┐
       │    MYSQL / XAMPP   │     │ EXTERNAL SERVICES  │
       │      DATABASE      │     │                    │
       │                    │     │ SMTP + Razorpay    │
       └────────────────────┘     └────────────────────┘
                 │
                 │
       ┌─────────┴──────────┐
       ↓                    ↓
┌─────────────────┐  ┌─────────────────┐
│ DELIVERY PARTNER│  │      ADMIN      │
└─────────────────┘  └─────────────────┘
```

---

## 🗄️ Database Structure

BOXY uses **MySQL** through **XAMPP** for persistent data storage.

### Main Tables

```text
users
bookings
parcels
delivery_stops
delivery_partners
payments
admins
```

### Database Relationship

```text
One Customer
     │
     └── Many Bookings

One Booking
     │
     ├── Many Parcels
     │
     ├── Many Delivery Stops
     │
     ├── One Delivery Partner
     │
     └── Payment Information
```

Each parcel and delivery stop is linked to its respective booking using foreign keys.

---

## 📂 Project Structure

```text
BOXY/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── book_parcel.html
│   ├── track.html
│   ├── payment.html
│   │
│   ├── customer/
│   ├── partner/
│   └── admin/
│
├── static/
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   ├── main.js
│   │   ├── booking.js
│   │   └── tracking.js
│   │
│   └── images/
│
└── database/
    └── database.sql
```

> The exact structure may vary depending on the implementation.

---

## 🔄 Complete Booking Workflow

```text
Customer Login
      ↓
Book Parcel
      ↓
Select Number of Parcels
      ↓
Enter Individual Parcel Details
      ↓
Add Multiple Delivery Stops
      ↓
Confirm Booking
      ↓
Booking Stored in MySQL
      ↓
Tracking ID Generated
      ↓
Delivery Request Created
      ↓
Delivery Partner Accepts
      ↓
Parcel Picked Up
      ↓
Delivery In Progress
      ↓
Stop-by-Stop Delivery
      ↓
All Parcels / Stops Completed
      ↓
Payment Page
      ↓
Online Payment / Cash on Delivery
      ↓
Payment Confirmation
      ↓
Booking Completed
```

---

## 🧪 Example Use Case

Suppose a customer wants to send three different parcels to three different locations.

```text
                BOXY BOOKING
                     │
          ┌──────────┼──────────┐
          ↓          ↓          ↓
       Parcel 1   Parcel 2   Parcel 3
          │          │          │
          ↓          ↓          ↓
       Stop 1     Stop 2     Stop 3
```

Instead of creating three separate bookings, BOXY manages them under one booking:

```text
Booking
 ├── Parcel 1
 ├── Parcel 2
 ├── Parcel 3
 │
 ├── Stop 1
 ├── Stop 2
 └── Stop 3
```

---

## 🔒 Security Considerations

The application follows basic security practices including:

- OTP-based authentication
- Session-based authentication
- Client-side validation
- Server-side validation
- Role-based access
- Database relationships
- Controlled payment workflow
- Secure handling of credentials
- Environment variables for sensitive configuration

### Sensitive credentials

The following should **never** be committed to GitHub:

```text
SMTP_USERNAME
SMTP_PASSWORD
RAZORPAY_KEY_ID
RAZORPAY_KEY_SECRET
DATABASE_PASSWORD
SECRET_KEY
```

Use a `.env` file instead.

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/BOXY.git
cd BOXY
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

#### Windows

```bash
venv\Scripts\activate
```

#### macOS / Linux

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🗄️ MySQL Setup Using XAMPP

Open XAMPP Control Panel and start:

```text
Apache
MySQL
```

Open:

```text
http://localhost/phpmyadmin
```

Create the BOXY database:

```sql
CREATE DATABASE boxy;
```

Then import:

```text
database/database.sql
```

---

## 🔑 Environment Configuration

Create a `.env` file in the project root:

```env
SECRET_KEY=your_secret_key

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=boxy

SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your_email@gmail.com
SMTP_PASSWORD=your_app_password

RAZORPAY_KEY_ID=your_test_key
RAZORPAY_KEY_SECRET=your_test_secret
```

> Never upload `.env` to GitHub.

---

## ▶️ Run the Application

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

or:

```text
http://localhost:5000
```

---

## 📱 Local Network Demonstration

BOXY can be demonstrated on multiple devices connected to the same Wi-Fi network.

Run Flask with:

```bash
flask run --host=0.0.0.0 --port=5000
```

Find your computer's local IP address.

For example:

```text
192.168.1.10
```

Then open on another device:

```text
http://192.168.1.10:5000
```

### Example

```text
Customer Phone
      ↓
Creates Booking
      ↓
MySQL Database
      ↓
Delivery Partner Laptop
      ↓
Accepts Booking
      ↓
Updates Delivery Status
      ↓
Customer Phone
      ↓
Views Updated Status
```

---

## 💳 Razorpay Testing

Razorpay is configured using **Test Mode**.

The test environment is used only to demonstrate the payment workflow.

No real money should be transferred during the academic demonstration.

---

## 📧 SMTP Email Testing

SMTP is used to send OTP emails.

```text
User Email
    ↓
Flask Backend
    ↓
Generate OTP
    ↓
SMTP Server
    ↓
User Email Inbox
    ↓
Enter OTP
    ↓
Verify OTP
```

For Gmail SMTP, use an **App Password** instead of your normal Gmail password when required.

---

## ⚠️ Current Limitations

- Real GPS tracking is not implemented.
- Advanced route optimization is not currently implemented.
- Distance-based dynamic pricing may require external mapping services.
- Razorpay is currently used in Test Mode.
- SMTP email delivery depends on the configured email provider.
- The current version is primarily designed for academic demonstration.
- A dedicated mobile application for delivery partners is not currently implemented.
- Large-scale production deployment would require additional infrastructure and security measures.

---

## 📈 Future Scope

BOXY can be extended into a production-ready logistics platform with:

### 📍 Real-Time Location Tracking

- Live GPS tracking
- Location sharing
- Route visualization
- Estimated arrival time

### 🧠 AI-Based Route Optimization

- Optimize multi-stop routes
- Reduce delivery time
- Reduce travel distance
- Improve delivery-partner assignment

### 📱 Mobile Application

Dedicated applications for:

- Customers
- Delivery Partners
- Administrators

### 💰 Dynamic Pricing

Pricing based on:

- Distance
- Parcel weight
- Number of stops
- Delivery type
- Demand

### 🔔 Notifications

Future versions can support:

- SMS notifications
- WhatsApp notifications
- Push notifications
- Email notifications

### 📊 Advanced Analytics

Admin dashboards for:

- Delivery statistics
- Revenue reports
- Partner performance
- Customer activity
- Booking analytics

### 🔐 Advanced Verification

- Delivery-partner KYC
- Identity verification
- Document verification
- Parcel verification
- Digital proof of delivery

## 📌 Project Highlights

- Full-stack web application
- Multi-stop delivery
- Multi-parcel booking
- Real-time delivery workflow
- Customer / Delivery Partner / Admin roles
- Email OTP authentication
- SMTP integration
- Razorpay Test Mode integration
- Cash on Delivery
- MySQL relational database
- Dynamic JavaScript forms
- Flask backend
- Responsive Bootstrap interface

---

## 🧑‍💻 Skills Demonstrated

Through this project, we gained practical experience in:

- Full-Stack Web Development
- Python Flask
- Backend Development
- MySQL Database Management
- Relational Database Design
- Database Normalization
- CRUD Operations
- Authentication
- OTP Verification
- SMTP Integration
- Payment Gateway Integration
- JavaScript DOM Manipulation
- Dynamic Form Generation
- Role-Based Access Control
- API Integration
- Real-Time Workflow Design
- Git and GitHub

---

## 📜 Disclaimer

BOXY is an academic project developed for educational and demonstration purposes.

Razorpay is configured in **Test Mode** and does not represent real financial transactions.

The project is not intended to be used as a production logistics service without additional security, infrastructure, legal, compliance, and operational requirements.

---

## ⭐ Support the Project

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

---

# 📦 BOXY

### One Ride. Many Destinations.
