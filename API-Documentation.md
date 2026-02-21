Welcome to the VibeNVR API Wiki. This document provides a detailed technical reference for interacting with the VibeNVR backend services.

## 🔑 Authentication

VibeNVR uses two primary authentication methods: **JWT (JSON Web Tokens)** for session-based access and **API Tokens** for long-term integrations.

### 1. Bearer Token (JWT)
Used mostly by the frontend. Tokens are obtained via the login endpoint and usually expire after 7 days.
- **Header**: `Authorization: Bearer <your_jwt_token>`
- **Query Param** (Media only): `?token=<your_jwt_token>`

### 2. API Key (Personal Access Token)
Recommended for 3rd party integrations (Home Assistant, scripts, etc.).
- **Header**: `X-API-Key: <your_api_key>`
- **Scope**: Inherits permissions from the user who created it (mostly Admin).

---

## 🚀 Core API Endpoints

### 🔐 Authentication (`/auth`)

#### **POST** `/auth/login`
Authenticate and obtain a JWT access token.
- **Form Data**:
  - `username`: User's login
  - `password`: User's password
  - `totp_code`: (Optional) 2FA code if enabled
- **Response Example**:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

#### **GET** `/auth/me`
Retrieve profile information for the currently authenticated user.
- **Auth Required**: JWT or API Key
- **Response Example**:
```json
{
  "username": "admin",
  "email": "user@example.com",
  "role": "admin",
  "is_2fa_enabled": true,
  "id": 1
}
```

---

### 📷 Cameras (`/cameras`)

#### **GET** `/cameras`
List all configured cameras.
- **Auth Required**: JWT or API Key
- **Response Note**: Returns full details for JWT, and sanitized "Summary" for API Keys.
- **Response Example**:
```json
[
  {
    "id": 1,
    "name": "Entrance",
    "location": "Main Door",
    "is_active": true,
    "resolution_width": 1920,
    "resolution_height": 1080,
    "recording_mode": "Motion Triggered"
  }
]
```

#### **GET** `/cameras/{camera_id}/frame`
Download a live JPEG frame from the camera.
- **Query Parameter**: `token` (Required)
- **Example**: `GET /cameras/1/frame?token=...`

#### **POST** `/cameras/{camera_id}/snapshot`
Trigger a manual snapshot.
- **Auth Required**: Admin privileges.

---

### 🔔 Events (`/events`)

#### **GET** `/events`
List motion events and recordings.
- **Filters**: `camera_id`, `type` (video/snapshot), `date` (YYYY-MM-DD).
- **Response Example**:
```json
[
  {
    "id": 42,
    "camera_id": 1,
    "timestamp_start": "2026-02-21T12:00:00",
    "type": "video",
    "file_size": 10485760,
    "width": 1920,
    "height": 1080
  }
]
```

#### **GET** `/events/{event_id}/download`
Download the media file associated with an event.
- **Query Parameter**: `token` (Required)

---

### 📊 System & Stats (`/stats`)

#### **GET** `/stats`
Get comprehensive system health, storage, and resource usage.
- **Auth Required**: Bearer or API Key
- **Response Example**:
```json
{
  "active_cameras": 4,
  "storage": {
    "used_gb": 150.5,
    "total_gb": 1000.0,
    "percent": 15
  },
  "resources": {
    "cpu_percent": 12.5,
    "memory_mb": 450.2
  },
  "uptime": "5d 12h 30m"
}
```

#### **GET** `/stats/history`
Get event activity history for the last 24 hours (hourly buckets).

---

### 🛠 Settings (`/settings`)

#### **GET** `/settings`
Retrieve all global system settings (Admin only).

#### **PUT** `/settings/{key}`
Update a specific system setting.
- **Example Payload**: `"value": "30"`

---

## 🔗 Integration Examples

### Python (using Bearer Token)
```python
import requests

url = "http://localhost:8080/stats"
headers = {"Authorization": "Bearer YOUR_JWT_TOKEN"}
response = requests.get(url, headers=headers)
print(response.json())
```

### cURL (using API Key)
```bash
curl -X GET "http://localhost:8080/stats" \
     -H "X-API-Key: YOUR_VIBENVR_API_KEY"
```

### Using Shared URL (Media)
```html
<img src="http://localhost:8080/media/Camera1/2026-02-21/snap.jpg?token=YOUR_JWT" />
```

---

> [!TIP]
> Always use HTTPS in production environments.
> API Keys are only shown once during creation—store them securely.
