# Drone Operations Platform

A complete real-time drone operations system for mission management, live video streaming, telemetry monitoring, and flight data analysis. Integrates an **Android pilot app** (Autel EVO II SDK), **Node.js backend server**, and **Next.js web dashboard**.

---

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Data Flow Diagrams](#data-flow-diagrams)
3. [WebSocket Protocol](#websocket-protocol)
4. [Video Frame Protocol](#video-frame-protocol)
5. [REST API Reference](#rest-api-reference)
6. [Process Flows](#process-flows)
7. [Component Details](#component-details)
8. [Quick Start](#quick-start)

---

## System Architecture

```
                                    DRONE OPERATIONS PLATFORM
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                         │
│  ┌──────────────────────┐                                    ┌──────────────────────┐  │
│  │     ANDROID APP      │                                    │     WEB DASHBOARD    │  │
│  │    (Pilot Device)    │                                    │    (Next.js 14)      │  │
│  ├──────────────────────┤                                    ├──────────────────────┤  │
│  │ • Autel EVO II SDK   │                                    │ • Live video player  │  │
│  │ • Video streaming    │        WebSocket (binary)          │ • Real-time telemetry│  │
│  │ • Telemetry @ 10Hz   │◄──────────────────────────────────►│ • Mission replay     │  │
│  │ • Mission control    │                                    │ • AOI drawing        │  │
│  │ • Camera switching   │         WebSocket (JSON)           │ • Target markers     │  │
│  │ • RC button mapping  │◄──────────────────────────────────►│ • Incident alerts    │  │
│  └──────────┬───────────┘                                    └──────────┬───────────┘  │
│             │                                                           │              │
│             │ ws://<server>:8080/drone                ws://<server>:8080/web           │
│             │                                                           │              │
│             └─────────────────────────┬─────────────────────────────────┘              │
│                                       │                                                 │
│                                       ▼                                                 │
│                        ┌──────────────────────────────┐                                │
│                        │       NODE.JS SERVER         │                                │
│                        │        (Port 8080)           │                                │
│                        ├──────────────────────────────┤                                │
│                        │ WebSocket Handler            │                                │
│                        │ ├─ Drone connections         │                                │
│                        │ ├─ Web client connections    │                                │
│                        │ └─ Message routing & relay   │                                │
│                        │                              │                                │
│                        │ Services                     │                                │
│                        │ ├─ MissionService            │                                │
│                        │ ├─ TelemetryService          │                                │
│                        │ ├─ VideoRecorderService      │                                │
│                        │ ├─ FlightRouteService        │                                │
│                        │ └─ IncidentService           │                                │
│                        │                              │                                │
│                        │ REST API (/api/*)            │                                │
│                        │ ├─ /missions                 │                                │
│                        │ ├─ /recordings               │                                │
│                        │ ├─ /markers                  │                                │
│                        │ └─ /settings                 │                                │
│                        └──────────────┬───────────────┘                                │
│                                       │                                                 │
│                    ┌──────────────────┼──────────────────┐                             │
│                    │                  │                  │                             │
│                    ▼                  ▼                  ▼                             │
│           ┌──────────────┐   ┌──────────────┐   ┌──────────────┐                       │
│           │  PostgreSQL  │   │    Redis     │   │    FFmpeg    │                       │
│           │   (5432)     │   │   (6379)     │   │  Transcoder  │                       │
│           ├──────────────┤   ├──────────────┤   ├──────────────┤                       │
│           │ • missions   │   │ • Session    │   │ • H.264→HLS  │                       │
│           │ • telemetry  │   │   cache      │   │ • Thumbnails │                       │
│           │ • recordings │   │ • Pub/sub    │   │ • MP4 muxing │                       │
│           │ • markers    │   │              │   │              │                       │
│           │ • incidents  │   │              │   │              │                       │
│           └──────────────┘   └──────────────┘   └──────────────┘                       │
│                                                                                         │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow Diagrams

### Live Mission Data Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   DRONE     │     │  ANDROID    │     │   SERVER    │     │  WEB UI     │
│  (Hardware) │     │    APP      │     │  (Node.js)  │     │ (Browser)   │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │                   │
       │  SDK Callbacks    │                   │                   │
       │──────────────────►│                   │                   │
       │  • Video frames   │                   │                   │
       │  • GPS data       │   WebSocket       │                   │
       │  • Gimbal angles  │   (Binary H.264)  │                   │
       │  • Battery %      │──────────────────►│   FFmpeg          │
       │  • Flight mode    │                   │──────────►HLS     │
       │                   │                   │   Segments        │
       │                   │   WebSocket       │                   │
       │                   │   (JSON Telemetry)│   WebSocket       │
       │                   │──────────────────►│   (JSON Relay)    │
       │                   │   @ 10Hz          │──────────────────►│
       │                   │                   │                   │
       │                   │                   │   HTTP            │
       │                   │                   │   (HLS Playlist)  │
       │                   │                   │◄──────────────────│
       │                   │                   │──────────────────►│
       │                   │                   │   (.m3u8 + .ts)   │
       │                   │                   │                   │
       │                   │   Camera Switch   │   Camera Switch   │
       │                   │◄──────────────────│◄──────────────────│
       │  SDK Command      │                   │                   │
       │◄──────────────────│                   │                   │
       │                   │                   │                   │
       ▼                   ▼                   ▼                   ▼
```

### Mission Lifecycle

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           MISSION LIFECYCLE                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │   IDLE      │───►│  STARTING   │───►│   ACTIVE    │───►│   ENDING    │  │
│  │             │    │             │    │             │    │             │  │
│  │ No mission  │    │ Connecting  │    │ Recording   │    │ Generating  │  │
│  │ Flight lock │    │ to server   │    │ Streaming   │    │ summary     │  │
│  └─────────────┘    └─────────────┘    └──────┬──────┘    └──────┬──────┘  │
│                                               │                   │         │
│                                               ▼                   ▼         │
│                                        ┌─────────────┐    ┌─────────────┐  │
│                                        │ MONITORING  │    │  COMPLETED  │  │
│                                        │             │    │             │  │
│                                        │ Telemetry   │    │ Route saved │  │
│                                        │ Incidents   │    │ Stats calc  │  │
│                                        │ AOI sync    │    │ Videos done │  │
│                                        └─────────────┘    └─────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## WebSocket Protocol

### Connection Endpoints

| Endpoint | Client Type | Purpose |
|----------|-------------|---------|
| `ws://<host>:8080/drone` | Android App | Video frames + telemetry + commands |
| `ws://<host>:8080/web` | Web Browser | Telemetry relay + control commands |

### Message Types (Drone → Server)

#### Telemetry (JSON) - Sent at 10Hz

```json
{
  "type": "telemetry",
  "timestamp": 1705234567890,
  "missionId": "uuid-v4-string",
  "gps": {
    "latitude": 37.7749,
    "longitude": -122.4194,
    "altitude": 45.5,
    "satellites": 14
  },
  "attitude": {
    "pitch": 2.5,
    "roll": -1.2,
    "yaw": 180.0
  },
  "gimbal": {
    "pitch": -45.0,
    "roll": 0.0,
    "yaw": 0.0
  },
  "flight": {
    "speedHorizontal": 5.2,
    "speedVertical": -0.5,
    "batteryPercent": 78,
    "flightMode": "GPS",
    "isFlying": true
  },
  "signal": {
    "strength": 95,
    "rcConnected": true
  }
}
```

#### Start Mission

```json
{
  "type": "start_mission",
  "name": "Search_Grid_Alpha",
  "description": "Area survey mission"
}
```

#### End Mission

```json
{
  "type": "end_mission",
  "missionId": "uuid-v4-string"
}
```

#### Camera Switch

```json
{
  "type": "camera_switch",
  "missionId": "uuid-v4-string",
  "cameraType": 1,
  "palette": 3
}
```

| cameraType | Value |
|------------|-------|
| RGB | 0 |
| Thermal | 1 |
| MSX | 2 |
| PIP | 3 |

| palette | Name |
|---------|------|
| 0 | White Hot |
| 1 | Black Hot |
| 2 | Rainbow |
| 3 | Ironbow |
| 4 | Lava |
| 5 | Arctic |
| 6 | Globow |
| 7 | Gradedfire |

#### Emergency Event

```json
{
  "type": "emergency",
  "missionId": "uuid-v4-string",
  "eventType": "low_battery",
  "description": "Battery at 15%",
  "timestamp": 1705234567890,
  "position": {
    "latitude": 37.7749,
    "longitude": -122.4194,
    "altitude": 45.5,
    "isFlying": true,
    "battery": 15,
    "flightMode": "GPS"
  }
}
```

#### Triangulate Request

```json
{
  "type": "triangulate",
  "missionId": "uuid-v4-string",
  "source": "pilot"
}
```

### Message Types (Server → Clients)

#### Telemetry Broadcast (to Web)

```json
{
  "type": "telemetry",
  "data": { /* same as telemetry above */ }
}
```

#### Mission Started

```json
{
  "type": "mission_started",
  "mission": {
    "id": "uuid-v4-string",
    "name": "Search_Grid_Alpha",
    "status": "active",
    "startedAt": "2024-01-14T10:30:00Z"
  }
}
```

#### Mission Ended

```json
{
  "type": "mission_ended",
  "missionId": "uuid-v4-string"
}
```

#### Drone Status (to Web on connect)

```json
{
  "type": "drone_status",
  "connected": true,
  "count": 1
}
```

#### New Marker

```json
{
  "type": "new_marker",
  "marker": {
    "id": "uuid-v4-string",
    "missionId": "uuid-v4-string",
    "latitude": 37.7750,
    "longitude": -122.4195,
    "droneLatitude": 37.7749,
    "droneLongitude": -122.4194,
    "droneAltitude": 45.5,
    "gimbalPitch": -45.0,
    "gimbalYaw": 0.0,
    "droneHeading": 180.0,
    "source": "pilot",
    "createdAt": "2024-01-14T10:35:00Z"
  }
}
```

### AOI (Area of Interest) Messages

#### AOI Add (Web → Server → Drone)

```json
{
  "type": "aoi_add",
  "aoi": {
    "id": "uuid-v4-string",
    "name": "Search Zone A",
    "color": "#FF5722",
    "fillOpacity": 0.3,
    "strokeOpacity": 0.8,
    "strokeWidth": 3,
    "priority": "high",
    "polygon": [
      { "latitude": 37.775, "longitude": -122.420 },
      { "latitude": 37.776, "longitude": -122.419 },
      { "latitude": 37.775, "longitude": -122.418 },
      { "latitude": 37.774, "longitude": -122.419 }
    ],
    "createdBy": "operator@example.com"
  }
}
```

#### AOI Sync (Server → Clients on connect)

```json
{
  "type": "aoi_sync",
  "aois": [ /* array of AOI objects */ ]
}
```

#### AOI Remove / Clear

```json
{ "type": "aoi_remove", "aoiId": "uuid-v4-string" }
{ "type": "aoi_clear" }
```

---

## Video Frame Protocol

Video frames are sent as **binary WebSocket messages** with an 8-byte header followed by raw H.264 NAL units.

### Frame Header Structure (8 bytes)

```
┌─────────┬─────────────┬─────────────┬──────────┬────────────────────────────┐
│ Byte 0  │   Byte 1    │   Byte 2    │  Byte 3  │        Bytes 4-7           │
├─────────┼─────────────┼─────────────┼──────────┼────────────────────────────┤
│  Flags  │ Camera Type │   Palette   │ Reserved │    Timestamp (32-bit BE)   │
└─────────┴─────────────┴─────────────┴──────────┴────────────────────────────┘
```

| Byte(s) | Field | Description |
|---------|-------|-------------|
| 0 | Flags | Bit 0: isKeyFrame (1=I-frame, 0=P/B-frame) |
| 1 | Camera Type | 0=RGB, 1=Thermal, 2=MSX, 3=PIP |
| 2 | Palette | Thermal palette index (0-7) |
| 3 | Reserved | Future use |
| 4-7 | Timestamp | 32-bit big-endian PTS |

### Frame Data

Bytes 8+ contain raw H.264 NAL units exactly as received from the Autel SDK codec.

### Server Processing

```
Incoming Frame
      │
      ▼
┌─────────────┐
│ Parse Header│
└──────┬──────┘
       │
       ├──────────────────────────────────────┐
       │                                      │
       ▼                                      ▼
┌─────────────────┐                  ┌─────────────────┐
│ Pilot View      │                  │ Camera-Specific │
│ Recording       │                  │ Recording       │
│ (what user sees)│                  │ (by camera type)│
└─────────────────┘                  └─────────────────┘
       │                                      │
       ▼                                      ▼
┌─────────────────┐                  ┌─────────────────┐
│ FFmpeg → MP4    │                  │ FFmpeg → MP4    │
│ + HLS segments  │                  │ + HLS segments  │
└─────────────────┘                  └─────────────────┘
```

---

## REST API Reference

Base URL: `http://<host>:8080/api`

### Missions

#### List Missions

```http
GET /api/missions?status=completed&limit=50&offset=0
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "a1b2c3d4-...",
      "name": "Morning Survey",
      "status": "completed",
      "startedAt": "2024-01-14T08:00:00Z",
      "endedAt": "2024-01-14T08:45:00Z",
      "stats": {
        "recordingCount": 3,
        "totalDuration": 2700,
        "telemetryCount": 27000
      }
    }
  ],
  "pagination": {
    "total": 45,
    "limit": 50,
    "offset": 0
  }
}
```

#### Create Mission

```http
POST /api/missions
Content-Type: application/json

{
  "name": "Search_Grid_Alpha",
  "description": "Northwest sector survey"
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "new-uuid-v4",
    "name": "Search_Grid_Alpha",
    "status": "active",
    "startedAt": "2024-01-14T10:30:00Z"
  }
}
```

#### Get Mission Details

```http
GET /api/missions/:id?recordings=true
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "name": "Search_Grid_Alpha",
    "status": "completed",
    "startedAt": "2024-01-14T10:30:00Z",
    "endedAt": "2024-01-14T11:15:00Z",
    "recordings": [
      {
        "id": "rec-uuid",
        "cameraType": "rgb",
        "filename": "pilot_view_1705234200.mp4",
        "durationSeconds": 2700,
        "fileSizeBytes": 1073741824,
        "hlsPath": "/hls/uuid/playlist.m3u8"
      }
    ],
    "stats": {
      "recordingCount": 2,
      "telemetryCount": 27000
    }
  }
}
```

#### End Mission

```http
PUT /api/missions/:id/end
```

#### Get Mission Telemetry

```http
GET /api/missions/:id/telemetry?limit=5000
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "timestamp": "2024-01-14T10:30:01Z",
      "gps": { "latitude": 37.7749, "longitude": -122.4194, "altitude": 5.0 },
      "attitude": { "pitch": 0, "roll": 0, "yaw": 90 },
      "gimbal": { "pitch": 0, "roll": 0, "yaw": 0 },
      "flight": { "speedHorizontal": 0, "speedVertical": 2.5, "batteryPercent": 100 }
    }
  ],
  "count": 5000
}
```

#### Get Flight Route (GeoJSON)

```http
GET /api/missions/:id/route/geojson
```

**Response:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [-122.4194, 37.7749, 5.0],
          [-122.4195, 37.7750, 10.0],
          [-122.4196, 37.7751, 15.0]
        ]
      },
      "properties": {
        "totalDistanceMeters": 1250.5,
        "maxAltitudeMeters": 45.0,
        "flightDurationSeconds": 2700
      }
    }
  ]
}
```

#### Get Mission Summary

```http
GET /api/missions/:id/summary
```

**Response:**
```json
{
  "success": true,
  "data": {
    "flightDurationSeconds": 2700,
    "totalDistanceMeters": 4500.5,
    "maxAltitudeMeters": 50.0,
    "maxSpeedMps": 12.5,
    "avgSpeedMps": 5.2,
    "startBatteryPercent": 100,
    "endBatteryPercent": 45,
    "cameraSwitches": 5,
    "telemetryPoints": 27000,
    "markersCreated": 3
  }
}
```

#### Get Mission Incidents

```http
GET /api/missions/:id/incidents
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "inc-uuid",
      "incidentType": "low_battery",
      "severity": "warning",
      "description": "Battery dropped below 20%",
      "latitude": 37.7755,
      "longitude": -122.4200,
      "altitude": 40.0,
      "batteryPercent": 18,
      "resolved": false,
      "createdAt": "2024-01-14T11:10:00Z"
    }
  ],
  "count": 1
}
```

### Recordings

#### List Mission Recordings

```http
GET /api/recordings/mission/:missionId
```

#### Stream Recording (supports range requests)

```http
GET /api/recordings/:id/stream
Range: bytes=0-1048575
```

#### Delete Recording

```http
DELETE /api/recordings/:id
```

### Markers

#### List Markers

```http
GET /api/markers?missionId=uuid
```

#### Create Marker

```http
POST /api/markers
Content-Type: application/json

{
  "missionId": "uuid",
  "latitude": 37.7750,
  "longitude": -122.4195,
  "droneLatitude": 37.7749,
  "droneLongitude": -122.4194,
  "droneAltitude": 45.5,
  "gimbalPitch": -45.0,
  "gimbalYaw": 0.0,
  "droneHeading": 180.0,
  "name": "Target 1",
  "markerType": "target",
  "source": "pilot"
}
```

### Health Check

```http
GET /api/health
```

**Response:**
```json
{
  "status": "healthy",
  "services": {
    "database": true,
    "websocket": true,
    "videoRecorder": true
  },
  "connections": {
    "drones": 1,
    "webClients": 3
  },
  "activeSessions": ["mission-uuid"]
}
```

---

## Process Flows

### Mission Start Flow

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                          MISSION START SEQUENCE                              │
└──────────────────────────────────────────────────────────────────────────────┘

 PILOT (Android)                SERVER                        WEB DASHBOARD
       │                           │                                │
  1.   │  Enter mission name       │                                │
       │  Enter server URL         │                                │
       │  Press "START MISSION"    │                                │
       │                           │                                │
  2.   │────WebSocket Connect─────►│                                │
       │    /drone endpoint        │                                │
       │                           │                                │
  3.   │    onConnected()          │                                │
       │◄──────────────────────────│                                │
       │                           │                                │
  4.   │──start_mission {name}────►│                                │
       │                           │                                │
  5.   │                           │  Create mission in DB          │
       │                           │  Generate UUID                 │
       │                           │  Start pilot_view recording    │
       │                           │  Start incident monitoring     │
       │                           │                                │
  6.   │                           │───mission_started {mission}───►│
       │◄──mission_started─────────│                                │
       │                           │                                │
  7.   │  Set home position        │                                │
       │  Enable flight controls   │                                │
       │  Start 10Hz telemetry     │                                │
       │  Start video streaming    │                                │
       │                           │                                │
  8.   │───telemetry (10Hz)───────►│───telemetry broadcast─────────►│
       │───video frames───────────►│───HLS stream──────────────────►│
       │                           │                                │
       ▼                           ▼                                ▼
    ACTIVE MISSION              RECORDING                    LIVE DISPLAY
```

### Target Triangulation Flow

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                       TARGET TRIANGULATION SEQUENCE                          │
└──────────────────────────────────────────────────────────────────────────────┘

 PILOT (Android)                SERVER                        WEB DASHBOARD
       │                           │                                │
  1.   │  Press C1 button          │                                │
       │  (or Triangulate btn)     │                                │
       │                           │                                │
  2.   │──triangulate {missionId}─►│                                │
       │    source: "pilot"        │                                │
       │                           │                                │
  3.   │                           │  Get latest telemetry          │
       │                           │  Calculate target position:    │
       │                           │                                │
       │                           │  target_lat = drone_lat +      │
       │                           │    (altitude * tan(gimbal_pitch))
       │                           │    * cos(heading + gimbal_yaw) │
       │                           │                                │
       │                           │  Store marker in DB            │
       │                           │                                │
  4.   │                           │───new_marker {marker}─────────►│
       │◄──triangulation_result────│                                │
       │                           │                                │
  5.   │  Flash crosshair          │                                │  Show marker on map
       │  Show toast               │                                │  Update marker count
       │                           │                                │
       ▼                           ▼                                ▼
```

### Mission End Flow

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                           MISSION END SEQUENCE                               │
└──────────────────────────────────────────────────────────────────────────────┘

 PILOT (Android)                SERVER                        WEB DASHBOARD
       │                           │                                │
  1.   │  Land drone               │                                │
       │  (flight.isFlying=false)  │                                │
       │                           │                                │
  2.   │  Press "END MISSION"      │                                │
       │  (only enabled when landed)                                │
       │                           │                                │
  3.   │──end_mission {missionId}─►│                                │
       │                           │                                │
  4.   │                           │  Stop pilot_view recording     │
       │                           │  Finalize video files          │
       │                           │  Generate flight route GeoJSON │
       │                           │  Calculate mission summary:    │
       │                           │    • Total distance            │
       │                           │    • Max altitude/speed        │
       │                           │    • Battery usage             │
       │                           │    • Camera switches           │
       │                           │  Store in DB                   │
       │                           │                                │
  5.   │                           │───mission_summary─────────────►│
       │                           │───mission_ended───────────────►│
       │◄──mission_ended───────────│                                │
       │                           │                                │
  6.   │  Disable flight controls  │                                │  Show summary
       │  Clear home position      │                                │  Update mission list
       │  Stop streaming           │                                │
       │                           │                                │
       ▼                           ▼                                ▼
    IDLE STATE               DATA PERSISTED              REVIEW MODE
```

### AOI (Area of Interest) Flow

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                         AOI DRAWING & SYNC FLOW                              │
└──────────────────────────────────────────────────────────────────────────────┘

 WEB OPERATOR                   SERVER                      PILOT (Android)
       │                           │                                │
  1.   │  Draw polygon on map      │                                │
       │  Set name, priority, color│                                │
       │  Press "Add Area"         │                                │
       │                           │                                │
  2.   │───aoi_add {aoi}──────────►│                                │
       │                           │                                │
  3.   │                           │  Store AOI in memory           │
       │                           │  (cleared on drone landing)    │
       │                           │                                │
  4.   │                           │───aoi_add {aoi}───────────────►│
       │                           │                                │
  5.   │                           │                                │  Render polygon
       │                           │                                │  on minimap
       │                           │                                │  Show toast
       │                           │                                │
       ▼                           ▼                                ▼
  
                    AOI LIFECYCLE
  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
  │   Created   │───►│   Active    │───►│   Cleared   │
  │  by web     │    │ during      │    │ on landing  │
  │  operator   │    │ mission     │    │ or mission  │
  └─────────────┘    └─────────────┘    │ end         │
                                        └─────────────┘
```

---

## Component Details

### Android App

**Location:** `app/src/main/java/com/autel/sdksample/streaming/`

| File | Purpose |
|------|---------|
| `StreamingActivity.java` | Main UI, camera controls, flight controls, minimap |
| `WebSocketStreamingService.java` | Binary video frame streaming over WebSocket |
| `TelemetryStreamingService.java` | JSON telemetry at 10Hz, AOI handling |
| `RTMPStreamingService.java` | Alternative RTMP streaming (YouTube, etc.) |

**Key Features:**
- Mission-gated flight controls (can't fly without mission)
- RC controller button mapping (C1=mark, C2=palette)
- Thermal camera with 8 palettes + FFC + gain toggle
- GPS anomaly detection (drift, low satellites)
- Route tracking with distance calculations
- Fullscreen Google Maps with route overlay

### Backend Server

**Location:** `server/src/`

| Directory | Purpose |
|-----------|---------|
| `api/` | REST endpoints (Express routers) |
| `db/` | PostgreSQL connection + schema |
| `services/` | Business logic (mission, telemetry, video, incidents) |
| `websocket/` | WebSocket handler and message routing |
| `types/` | TypeScript interfaces |

**Key Features:**
- Dual WebSocket endpoints (/drone, /web)
- Automatic video recording (pilot view + per-camera)
- FFmpeg transcoding to HLS
- Flight route generation as GeoJSON
- Incident tracking with last known position
- Graceful shutdown with data preservation

### Web Dashboard

**Location:** `web-ui/src/`

| Page | Route | Purpose |
|------|-------|---------|
| Live Dashboard | `/` | Real-time video + telemetry + controls |
| Mission History | `/missions` | Replay past missions |
| Areas | `/areas` | Draw AOI polygons |
| Targets | `/targets` | View triangulated markers |
| Incidents | `/incidents` | Emergency event log |
| Settings | `/settings` | Server configuration |

**Key Features:**
- HLS video player (hls.js)
- Mapbox GL flight path visualization
- WebSocket hook with auto-reconnect
- Mission replay with variable speed
- AOI drawing tools

---

## Quick Start

### Prerequisites

- Node.js 18+
- Docker & Docker Compose
- FFmpeg (in PATH)
- Android Studio

### 1. Start Database

```bash
cd server
docker-compose up -d

# Verify
docker ps
# Should show: postgres:15-alpine, redis:7-alpine
```

### 2. Start Server

```bash
cd server
npm install
npm run dev

# Output:
# ╔════════════════════════════════════════════════════════════╗
# ║           Drone Operations Platform Server                  ║
# ║  HTTP Server:    http://0.0.0.0:8080                        ║
# ║  WebSocket:      ws://0.0.0.0:8080/drone (for drone)        ║
# ║                  ws://0.0.0.0:8080/web (for web clients)    ║
# ╚════════════════════════════════════════════════════════════╝
```

### 3. Start Web Dashboard

```bash
cd web-ui
npm install
npm run dev

# Open http://localhost:3000
```

### 4. Configure Android App

1. Open project in Android Studio
2. Edit `StreamingActivity.java`:
   ```java
   streamUrlInput.setText("ws://YOUR_SERVER_IP:8080");
   ```
3. Build and install APK on device with drone connected

### 5. Run a Mission

1. Connect drone to Android device
2. Open app → "Streaming" screen
3. Enter server URL and mission name
4. Press **START MISSION**
5. Wait for "Flight ENABLED" indicator
6. Fly mission, mark targets with C1 button
7. Land drone, press **END MISSION**
8. View recordings and telemetry on web dashboard

---

## Network Ports

| Port | Protocol | Service |
|------|----------|---------|
| 8080 | HTTP/WS | Server (API + WebSocket) |
| 3000 | HTTP | Web Dashboard (dev) |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |

---

## Supported Hardware

- **Drones:** Autel EVO II V3 Series
- **Controllers:** V3 Remote Controller
- **Cameras:** RGB, FLIR Thermal (with MSX/PIP modes)

---

## License

Uses Autel Mobile SDK. See [developer.autelrobotics.com](https://developer.autelrobotics.com) for SDK terms.
