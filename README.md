# 🚕 Online Taxi Booking Platform (Uber/Ola Clone)

A modern, production-ready, full-stack **Online Taxi Booking Platform** featuring a **Passenger App**, **Driver App**, **Admin Operations Dashboard**, and real-time **Socket.IO GPS Dispatch Engine**.

---

## 🌟 Architecture & Features

### 1. Passenger App (`/passenger-app` - Port 3000)
- **User Authentication**: Register & Login with JWT session management.
- **Interactive Maps**: Powered by Leaflet / OpenStreetMap with Google Maps API key fallback.
- **Pickup & Destination Selection**: Map pinning, search location autocomplete, and preset locations.
- **Vehicle Category Carousel**: Bike, Auto, Sedan, SUV with live distance (km), estimated time (mins), and fare pricing.
- **Real-time Dispatch & Tracking**: Live driver marker movement along route, status updates (`SEARCHING` -> `DRIVER_ASSIGNED` -> `DRIVER_ARRIVING` -> `DRIVER_ARRIVED` -> `RIDE_STARTED` -> `COMPLETED`).
- **Security PIN / OTP**: 4-digit verification code to share with driver before ride starts.
- **Payments**: Cash, UPI, and Razorpay Online Gateway support with instant verification.
- **Ratings & History**: 5-star review system and digital receipts history.

### 2. Driver App (`/driver-app` - Port 3001)
- **Driver Partner Authentication**: Signup, license & vehicle details submission.
- **Online / Offline Toggle**: Driver controls availability to receive nearby rides.
- **GPS Route Movement Simulator**: Built-in simulator to test real-time driving along route without physical moving hardware!
- **Incoming Request Alert**: Animated modal popup with pickup/drop locations, fare, and countdown timer to Accept/Decline.
- **Turn-by-Turn Navigation**: Status buttons for "I Have Arrived", PIN verification to "Start Ride", and "End Ride".
- **Earnings Dashboard**: Daily, weekly, total earnings, completed ride history, and ratings.

### 3. Admin Operations Dashboard (`/admin-panel` - Port 3002)
- **Executive Metrics & KPIs**: Gross revenue, active drivers, total passengers, active in-transit rides.
- **Analytics Charts**: Recharts visualizations for sales per vehicle category.
- **Driver Verification Desk**: Inspect driver license documents & vehicles, approve or reject applications, and block/unblock accounts.
- **Passenger Directory**: Manage registered users and account suspensions.
- **Dynamic Fare Engine Configurator**: Live adjustment of Base Fare, Per KM Rate, Per Minute Charge, Min Fare, and Surge Multipliers per vehicle category (Bike, Auto, Sedan, SUV).
- **Live Ride Dispatch Monitoring**: System-wide ride audit.

### 4. Backend API & Socket Engine (`/backend` - Port 5000)
- RESTful API built with **Node.js, Express.js, MongoDB/Mongoose, JWT, Socket.IO**.
- Includes embedded **MongoDB Memory Server** fallback for zero-dependency execution.
- Geospatial 2dsphere indexing and Haversine distance calculations.

---

## 🔑 Default Seeded Demo Accounts

| Role | Email | Password | Details |
| :--- | :--- | :--- | :--- |
| 👑 **Super Admin** | `admin@taxi.com` | `adminpassword123` | Full dashboard access |
| 🚕 **Passenger** | `passenger@taxi.com` | `password123` | Pre-loaded passenger account |
| 🚘 **Driver (Sedan)** | `driver1@taxi.com` | `password123` | Verified sedan partner |
| 🏍️ **Driver (Bike)** | `driver2@taxi.com` | `password123` | Verified bike partner |

---

## 🛠️ Quick Start & Local Setup

### 1. Install Dependencies
```bash
npm run install:all
```
*(Or navigate to `backend`, `passenger-app`, `driver-app`, and `admin-panel` individually and run `npm install`)*

### 2. Start Backend API & Socket Server
```bash
cd backend
npm run dev
```
*(Runs on `http://localhost:5000`)*

### 3. Start Front-End Applications
In separate terminal windows:

* **Passenger App**:
  ```bash
  cd passenger-app
  npm run dev
  ```
  *(Runs on `http://localhost:3000`)*

* **Driver App**:
  ```bash
  cd driver-app
  npm run dev
  ```
  *(Runs on `http://localhost:3001`)*

* **Admin Panel**:
  ```bash
  cd admin-panel
  npm run dev
  ```
  *(Runs on `http://localhost:3002`)*

---

## 🐳 Docker Deployment

To build and run all services in containers using Docker Compose:

```bash
docker-compose up --build -d
```

Services will be exposed on:
- Backend API: `http://localhost:5000`
- Passenger App: `http://localhost:3000`
- Driver App: `http://localhost:3001`
- Admin Panel: `http://localhost:3002`
- MongoDB: `mongodb://localhost:27017`

---

## 🧮 Configurable Fare Engine Formula

$$\text{Final Fare} = \max\left(\text{MinimumFare},\;\Big[\text{Base Fare} + (\text{Distance}_{\text{km}} \times \text{PerKmRate}) + (\text{Time}_{\text{mins}} \times \text{PerMinuteRate})\Big] \times \text{SurgeMultiplier}\right)$$

Admin modifications in the Admin Panel (`http://localhost:3002`) immediately update ride fare estimates in the Passenger App.
