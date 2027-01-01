# FleetCommand

A React and Vite hackathon prototype for tracking fleet vehicles and delivery tasks. A rule-based scheduler ranks eligible vehicles and shows how each score was calculated. The demo uses local data and simulated login.

## Problem Statement

Logistics and transport companies struggle to manage diverse fleets consisting of electric vehicles, traditional diesel trucks, and lightweight couriers across multiple organizational boundaries. 

**FleetCommand** solves this by acting as the central intelligence hub. It provides:
1. **Visibility Control**: Ensuring users only see the vehicles and tasks relevant to their specific role and organization.
2. **Intelligent Prioritization**: Automating the complex decision of assigning the right vehicle to the right task based on distance, capacity, battery level, and priority.

---

## Core Features

### Role-Based Access Control

The system features a simulated OTP login flow with distinct access levels for demonstration only; it is not production authentication or authorization:
- **Admin**: Full visibility across all organizations and global analytics.
- **Manager**: Access tightly scoped to their specific organization (e.g., FleetCorp or GreenLogistics).
- **Driver**: Restricted access showing only their assigned vehicle and immediate tasks.

### Multi-Tenant Dashboard

The dashboard shows simulated fleet metrics, active delivery tasks, and vehicle availability. Search filters the available records.

### Vehicle & Task Management

Complete registries to add, track, and update vehicles. Fleet managers can monitor battery levels, fuel status, payload capacities, and health scores. The task manager supports creating complex delivery requests with specific constraints.

### Comprehensive Reporting

Visual analytics breaking down key performance indicators, fleet utilization by fuel type and category, and historical logs of automated scheduling decisions.

---

## The Smart Scheduling Engine

The scheduler ranks available vehicles using a weighted score.

When a dispatcher needs to assign a vehicle to a task, the engine evaluates all available units using a multi-factor weighted scoring system:
- **Priority & Status matching**
- **Geographic Proximity** (Haversine distance calculation)
- **Energy Levels** (Ensuring EVs or Diesel trucks have sufficient range)
- **Payload Capacity** 
- **Category Synergies** (e.g., Routing EVs to city centers)
- **Maintenance Risk** (Health scores)

### Explainable Decisions
Instead of operating as a black box, every vehicle recommendation produced by the engine includes a detailed explanation panel. It explicitly lists the exact mathematical reasons, positive bonuses, and negative penalties that contributed to the final score (0-100), so the dispatcher can review the recommendation.

---

## Architecture & Tech Stack

### Frontend Components
- **Framework**: React.js 19
- **Build Tool**: Vite
- **Routing**: React Router DOM v7
- **Styling**: Vanilla CSS3 with CSS variables and responsive layouts.
- **Animations**: Framer Motion for interface transitions.
- **Icons**: Lucide React.

### Architecture Layer
- **State Management**: React Context API (`AuthContext`, `DataContext`).
- **Data Persistence**: In-memory simulation and LocalStorage for rapid deployment and testing.
- **Logic Engine**: Custom JavaScript module (`scheduler.js`) handling all algorithmic scoring and conflict resolution entirely on the client-side.

---

## How to Run Locally

**Clone the repository**:
```bash
git clone https://github.com/Vignesh2139/LogicLoop-VehicleFleetPlatform.git
cd LogicLoop-VehicleFleetPlatform
```

**Install dependencies**:
```bash
npm install
```

**Start the development server**:
```bash
npm run dev
```

**Access the application**:
Open the local URL printed by Vite in your terminal (normally `http://localhost:5173`).
> Use a fictional 10-digit number and any 4-digit test code to try the simulated roles. No SMS is sent.

---

## Project Structure

```text
src/
├── assets/             # Static assets
├── components/         # Reusable UI components (Sidebar, Header, Cards, Modals, Icons)
├── context/            # React Context providers for Auth and Data state
├── data/               # Mock database (vehicles, tasks, users, orgs)
├── engine/             # Core algorithmic logic (scheduler.js)
├── pages/              # Main route views (Login, Dashboard, Fleet, Tasks, Engine, Reports)
├── App.jsx             # Root layout and routing configuration
├── index.css           # Global design system, CSS variables, and utility classes
└── main.jsx            # Application entry point
```

---

Developed for the Fleet Governance & Scheduling Hackathon Challenge.
