<p align="center">
  <img src="userhaus-dashboard/public/logoVision.png" alt="VisionSoil logo" width="360">
</p>

<p align="center">
  <strong>A smart farming web platform to manage farms, field robots and soil data.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_18-20232A?logo=react&logoColor=61DAFB" alt="React 18">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Express-000000?logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL">
</p>

## About

VisionSoil brings farmers, agricultural engineers and administrators together in one web app. Engineers select a robot and monitor farms, farmers follow their crops, and administrators manage users, farms and robots.

It is an academic project built by **Les Élites**, a team from class 4SLEAM1 at [ESPRIT](https://esprit.tn), Tunisia.

## Features

| Role | What they can do |
| --- | --- |
| **Admin** | View platform statistics, manage users, farms and robots, assign robots to engineers, approve or reject engineer accounts |
| **Engineer** | Select an assigned robot, add farms and farmers, open a farm dashboard with map, weather and soil readings, export a PDF report |
| **Farmer** | Browse their farms and crops, follow production and ripeness, export a PDF report |

New engineer accounts stay pending until an admin approves them.

## Tech stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router, TanStack Query and Table
- **Charts, maps and reports:** Recharts, Leaflet with OpenStreetMap, React PDF
- **Backend:** Node.js, Express, express-session, bcrypt, Multer
- **Database:** MySQL or MariaDB
- **External API:** OpenWeather (current weather for each new farm)

## Architecture

```mermaid
flowchart LR
    A["React app<br/>localhost:8080"] -->|HTTP| B["Express API<br/>localhost:8081"]
    B --> C[("MySQL<br/>visionsoil")]
    B --> D["OpenWeather API"]
    B --> E["uploads/<br/>farm images"]
    A --> F["OpenStreetMap tiles"]
```

## Getting started

### Prerequisites

- Node.js 18 or later
- MariaDB (included in XAMPP) or MySQL, running on `localhost`
- An [OpenWeather API key](https://openweathermap.org/api)

### 1. Clone the repository

```bash
git clone https://github.com/Syrinemaj/webVisionSoil.git
cd webVisionSoil
```

### 2. Create the database

Run this script in phpMyAdmin or in the MySQL client.

<details>
<summary><strong>Show the SQL script</strong></summary>

```sql
CREATE DATABASE IF NOT EXISTS visionsoil CHARACTER SET utf8mb4;
USE visionsoil;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  email VARCHAR(191) NOT NULL UNIQUE,
  phone_number VARCHAR(30),
  password VARCHAR(255) NOT NULL,
  role VARCHAR(20) NOT NULL,                      -- admin, engineer, farmer
  status VARCHAR(20) NOT NULL DEFAULT 'pending',  -- pending, approved, rejected
  image_url VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE farms (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(150) NOT NULL,
  owner_id INT,
  location VARCHAR(255) NOT NULL,
  latitude DOUBLE,
  longitude DOUBLE,
  image_url VARCHAR(255),
  weather TEXT,                                   -- JSON string
  irrigationTime VARCHAR(100),
  carbonFootprint DOUBLE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (owner_id) REFERENCES users(id) ON DELETE SET NULL
);

CREATE TABLE robots (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  farm_id INT,
  engineer_id INT,
  status VARCHAR(20) DEFAULT 'available',         -- available, in-use, maintenance
  connectivity VARCHAR(20) DEFAULT 'online',      -- online, offline
  FOREIGN KEY (farm_id) REFERENCES farms(id) ON DELETE SET NULL,
  FOREIGN KEY (engineer_id) REFERENCES users(id) ON DELETE SET NULL
);

CREATE TABLE zones (
  id INT AUTO_INCREMENT PRIMARY KEY,
  farm_id INT NOT NULL,
  name VARCHAR(100) NOT NULL,                     -- crop name
  image VARCHAR(255),
  production DOUBLE,                              -- kg
  ripeness DOUBLE,                                -- %
  FOREIGN KEY (farm_id) REFERENCES farms(id) ON DELETE CASCADE
);

CREATE TABLE sensor_data (
  id INT AUTO_INCREMENT PRIMARY KEY,
  farm_id INT NOT NULL,
  temperature DOUBLE,
  humidity DOUBLE,
  light DOUBLE,
  soilPH DOUBLE,
  production DOUBLE,
  ripeness DOUBLE,
  time TIME,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (farm_id) REFERENCES farms(id) ON DELETE CASCADE
);
```

</details>

### 3. Configure the backend

Edit these values in `server/server.js`:

| Setting | Default |
| --- | --- |
| Database connection (`mysql.createConnection`) | user `root`, empty password, database `visionsoil` |
| `OPENWEATHER_API_KEY` | Replace with your own key; adding a farm requires a valid one |
| Session `secret` | Replace with a long random string |

### 4. Start the API

```bash
cd server
npm install
node server.js
```

Start it from inside `server/`, because image uploads use a relative path. The API runs on `http://localhost:8081`.

The repository includes a Windows build of `bcrypt`. On macOS or Linux, delete `server/node_modules` before running `npm install`.

### 5. Start the web app

In a second terminal, from the project root:

```bash
cd userhaus-dashboard
npm install
npm run dev
```

Open `http://localhost:8080`.

### 6. Create the first admin

Sign up at `http://localhost:8080/register`, then promote that account:

```sql
UPDATE visionsoil.users
SET role = 'admin', status = 'approved'
WHERE email = 'you@example.com';
```

Log in at `/login`. You can now create or approve the other accounts from the admin area.

## Project structure

```text
webVisionSoil/
├── server/
│   ├── server.js            # Express API: routes, sessions, database access
│   └── uploads/             # Farm images
└── userhaus-dashboard/
    ├── public/              # Logo and images
    └── src/
        ├── components/      # Shared, engineer, farmer and UI components
        ├── lib/             # API helpers, types, mock data
        ├── pages/           # Admin, Engineer and Farmer pages
        └── App.tsx          # Routes and role-based access
```

## Main API routes

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/api/register` | Create an account |
| `POST` | `/login` | Log in and open a session |
| `GET` | `/session` | Get the current session |
| `GET` | `/api/users` | List users |
| `PUT` | `/users/approve/:id` | Approve an engineer |
| `GET` | `/api/farms` | List farms with their owners |
| `POST` | `/api/farm` | Add a farm (image upload and weather lookup) |
| `GET` | `/api/farm/:farmId/sensor-data` | Get the latest soil readings |
| `GET` | `/api/engineer/robots` | List the logged-in engineer's robots |
| `POST` | `/api/robots/assign-engineer` | Assign robots to an engineer |
| `GET` | `/api/stats` | Get platform totals |

All routes are defined in [`server/server.js`](server/server.js).

## Project status

VisionSoil is a prototype meant to run locally. Before any deployment, it still needs:

- [ ] A real model behind the AI insights, recommendations and reports, which currently show sample content
- [ ] Sensor data ingestion from the robots; the app reads the `sensor_data` table but does not fill it
- [ ] Farms added from the admin area saved to the database; only those added by an engineer are stored today
- [ ] Authentication and role checks on every API route
- [ ] Secrets and database credentials moved to environment variables
- [ ] Automated tests

## Team

**Les Élites**, 4SLEAM1, ESPRIT: Mohamed Aziz Hamouda, Talel Kemli, Abir Zitoun, Hamza Ayed, Mohamed Louay Hamrouni, Achraf Souissi and [Syrine Majdoub](https://github.com/Syrinemaj).
