# Smart Traffic Density Monitoring System - Database Schema

## Database Creation

```sql
CREATE DATABASE smart_traffic_monitoring;
USE smart_traffic_monitoring;
```

---

## Users Table

```sql
CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role ENUM('Admin','Traffic_Operator','Traffic_Police') NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Cameras Table

```sql
CREATE TABLE cameras (
    camera_id INT AUTO_INCREMENT PRIMARY KEY,
    camera_name VARCHAR(100),
    location VARCHAR(200),
    status ENUM('Active','Inactive') DEFAULT 'Active',
    installation_date DATE
);
```

---

## Sensors Table

```sql
CREATE TABLE sensors (
    sensor_id INT AUTO_INCREMENT PRIMARY KEY,
    sensor_name VARCHAR(100),
    location VARCHAR(200),
    sensor_type VARCHAR(50),
    status ENUM('Active','Inactive') DEFAULT 'Active'
);
```

---

## Vehicle Detection Table

```sql
CREATE TABLE vehicle_detection (
    detection_id INT AUTO_INCREMENT PRIMARY KEY,
    camera_id INT,
    vehicle_type VARCHAR(50),
    vehicle_count INT,
    detection_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (camera_id) REFERENCES cameras(camera_id)
);
```

---

## Traffic Density Table

```sql
CREATE TABLE traffic_density (
    density_id INT AUTO_INCREMENT PRIMARY KEY,
    camera_id INT,
    total_vehicles INT,
    density_level ENUM('Low','Medium','High'),
    recorded_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (camera_id) REFERENCES cameras(camera_id)
);
```

---

## Congestion Alerts Table

```sql
CREATE TABLE congestion_alerts (
    alert_id INT AUTO_INCREMENT PRIMARY KEY,
    camera_id INT,
    alert_message VARCHAR(255),
    congestion_level ENUM('Medium','High','Critical'),
    alert_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (camera_id) REFERENCES cameras(camera_id)
);
```

---

## Traffic Reports Table

```sql
CREATE TABLE traffic_reports (
    report_id INT AUTO_INCREMENT PRIMARY KEY,
    generated_by INT,
    report_title VARCHAR(100),
    report_date DATE,
    report_file VARCHAR(255),
    FOREIGN KEY (generated_by) REFERENCES users(user_id)
);
```

---

## System Logs Table

```sql
CREATE TABLE system_logs (
    log_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    action VARCHAR(255),
    log_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

---

## Entity Relationship Overview

```text
USERS
│
├── TRAFFIC_REPORTS
│
└── SYSTEM_LOGS

CAMERAS
│
├── VEHICLE_DETECTION
├── TRAFFIC_DENSITY
└── CONGESTION_ALERTS

SENSORS
│
└── Provide Traffic Data
```

---

## Database Tables Summary

| Table Name        | Description                                                |
| ----------------- | ---------------------------------------------------------- |
| users             | Stores Admin, Traffic Operator, and Traffic Police details |
| cameras           | Stores CCTV camera information                             |
| sensors           | Stores traffic sensor information                          |
| vehicle_detection | Stores vehicle detection records                           |
| traffic_density   | Stores calculated traffic density                          |
| congestion_alerts | Stores congestion alerts                                   |
| traffic_reports   | Stores generated traffic reports                           |
| system_logs       | Stores system activity logs                                |

---

## Database Features

* User Authentication and Role Management
* Camera and Sensor Management
* Vehicle Detection Storage
* Traffic Density Monitoring
* Congestion Alert Tracking
* Report Generation
* Activity Logging
* Real-Time Traffic Analytics

```
```
