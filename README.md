# DelhiCare — Hospital Management System

A full-stack hospital management platform designed for Delhi's government healthcare network. Provides real-time bed tracking, OPD queuing, appointment booking, inventory management, and dedicated dashboards for both patients and hospital administrators.

**Live Demo:** [delhi-care.vercel.app](https://delhi-care.vercel.app/)

## Screenshots

### Homepage
![Homepage Hero](screenshots/image.png)

### Live Statistics
![Stats Section](screenshots/image%20copy.png)

### Services
![Services Overview](screenshots/image%20copy%206.png)

### Bed Allotment
![Bed Allotment](screenshots/image%20copy%202.png)

### Appointment Booking
![Appointment Booking](screenshots/image%20copy%203.png)

### Health Reports
![Health Reports](screenshots/image%20copy%204.png)

### Hospital Locations
![Delhi Hospital Locations](screenshots/image%20copy%205.png)

## Problem Statement

Delhi's government hospitals handle millions of patients annually, yet operational bottlenecks persist — patients wait hours in OPD queues without visibility, bed availability is tracked manually across wards, and inventory management for medicines relies on outdated systems. There is no unified platform connecting hospitals city-wide for coordinated patient care.

DelhiCare addresses these challenges by providing a centralized, real-time platform that connects patients, doctors, and hospital administrators across Delhi's healthcare network.

## Features

### Patient-Facing
- **Real-time Bed Availability** — check and request beds across all Delhi government hospitals instantly
- **Appointment Booking** — schedule consultations with specialist doctors across 100+ departments
- **Health Reports** — access and download medical records anytime from anywhere
- **Patient Dashboard** — view appointments, prescriptions, insurance details, and documents in one place
- **OTP-based Authentication** — secure login via SMS verification using Twilio

### Hospital Admin
- **Bed Allotment Management** — track occupancy, process bed requests, manage discharges and transfers
- **Inventory Management** — real-time medicine and consumable tracking with stock alerts and expiry monitoring
- **Analytics Dashboard** — bar charts and radial graphs for bed statistics, stock levels, and department utilization
- **Real-time Notifications** — Socket.IO powered live updates for bed requests and queue changes

### City-Wide Integration
- **Multi-Hospital Network** — supports hospitals across Delhi with geographic indexing (AIIMS, Lok Nayak, Ram Manohar Lohia, etc.)
- **City Statistics Dashboard** — aggregate data across all connected hospitals
- **AI Chatbots** — medicine information bot and symptom checker bot powered by LLMs

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Frontend                          │
│          React + TypeScript + Vite                   │
│     Tailwind CSS + Framer Motion + Recharts          │
│              Redux Toolkit State                     │
└──────────────────────┬──────────────────────────────┘
                       │  Axios + Socket.IO
                       ▼
┌─────────────────────────────────────────────────────┐
│                    Backend                           │
│            Node.js + Express.js                      │
│         JWT Auth + Twilio OTP                        │
│              Socket.IO Server                        │
└──────────────────────┬──────────────────────────────┘
                       │  Mongoose ODM
                       ▼
┌─────────────────────────────────────────────────────┐
│                   MongoDB                            │
│   Users │ Hospitals │ Patients │ Beds │ Inventory    │
│          GeoJSON 2dsphere Indexing                   │
└─────────────────────────────────────────────────────┘
```

## Tech Stack

### Frontend
| Technology | Purpose |
|-----------|---------|
| React 18 | UI framework |
| TypeScript | Type safety |
| Vite | Build tool |
| Tailwind CSS | Styling |
| Redux Toolkit | State management |
| Framer Motion | Animations |
| Recharts | Data visualization |
| Radix UI | Accessible UI primitives |
| Socket.IO Client | Real-time updates |
| Axios | HTTP requests |
| Lottie React | Animated illustrations |

### Backend
| Technology | Purpose |
|-----------|---------|
| Node.js | Runtime |
| Express.js | Web framework |
| MongoDB + Mongoose | Database + ODM |
| JWT | Authentication tokens |
| bcryptjs | Password hashing |
| Twilio | SMS OTP verification |
| Socket.IO | Real-time communication |
| node-cron | Scheduled tasks |

## API Endpoints

| Route | Method | Description |
|-------|--------|-------------|
| `/api/v1/user/register` | POST | Initiate user registration with OTP |
| `/api/v1/user/verify-otp` | POST | Verify OTP and create account |
| `/api/v1/user/login` | POST | User login |
| `/api/v1/user/me` | GET | Get current user profile |
| `/api/v1/hospital/register` | POST | Register a hospital |
| `/api/v1/hospital/login` | POST | Hospital admin login |
| `/api/v1/patient/new` | POST | Create patient record |
| `/api/v1/patient/request-bed` | POST | Submit bed allotment request |
| `/api/v1/bed/create` | POST | Add new beds |
| `/api/v1/inventory/all` | GET | List all inventory items |
| `/api/v1/inventory/new` | POST | Add inventory item |
| `/api/v1/inventory/stats` | GET | Inventory statistics |
| `/api/v1/dashboard/bedstats` | GET | Bed allocation statistics |
| `/api/v1/city/*` | GET | City-wide aggregate stats |

## Database Models

```
User
├── name, email, password (hashed)
├── contactNumber, role (admin/user)
└── timestamps

Hospital
├── name, registrationNumber
├── address (street, locality, city, pinCode)
├── totalBeds, contactNumber, email
└── location (GeoJSON with 2dsphere index)

Patient
├── name, age, gender, department (ICU/General/Emergency)
├── address with coordinates (lat/lng)
├── emergencyContact
├── reasonForAdmission, existingMedicalCondition
└── timestamps
```

## Project Structure

```
DelhiCare/
├── backend/
│   ├── app.js                  # Express server + Socket.IO setup
│   ├── models/                 # Mongoose schemas
│   ├── controllers/            # Route handlers
│   ├── routes/                 # API route definitions
│   ├── middlewares/            # Auth + error handling
│   └── utils/                  # JWT, bed allotment logic
├── frontend/
│   ├── src/
│   │   ├── App.tsx             # Route definitions
│   │   ├── components/
│   │   │   ├── home/           # Homepage, login, signup
│   │   │   ├── navbar/         # Navigation bar
│   │   │   ├── patientDashboard/  # Patient overview cards
│   │   │   ├── adminDashboard/    # Bed allotment, inventory, charts
│   │   │   ├── AppointmentPage/   # Doctor booking
│   │   │   ├── AllotmentPage/     # Bed request form
│   │   │   ├── sidebar/          # Admin + patient sidebars
│   │   │   └── ui/               # Reusable UI components
│   │   └── plugins/            # FlipWords, Timeline animations
│   └── package.json
└── screenshots/
```

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB instance
- Twilio account (for OTP)

### Backend Setup
```bash
cd backend
npm install
```

Create a `.env` file in `backend/`:
```env
MONGO_URL=your_mongodb_connection_string
PORT=4000
JWT_SECRET=your_jwt_secret
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_MESSAGING_SERVICE_SID=your_messaging_sid
```

```bash
npm start
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

The frontend runs on `http://localhost:5173` and connects to the backend on port `4000`.

## Real-time Features

The platform uses **Socket.IO** for live updates:
- Hospitals join dedicated rooms (`hospital_{id}`)
- Bed availability changes broadcast instantly to all connected clients
- Queue status updates pushed to patient dashboards
- Admin notifications for new bed requests

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
