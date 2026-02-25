# GeoTracker HeatMap — .NET MAUI Location Tracking App

GeoTracker HeatMap is a cross-platform .NET MAUI application that captures the user's GPS coordinates, stores them locally using SQLite, and visualizes the collected data as a heat map overlay on a map interface.

The project demonstrates real-time location acquisition, persistent storage, and spatial visualization using .NET MAUI Maps.

---

##  Project Overview

This application allows users to:

- Capture their current geographic location
- Save location history locally
- Render historical movement as a heat map
- Visualize path density using map overlays

Instead of traditional markers, the app uses semi-transparent circles to simulate a heat map effect, helping identify frequently visited areas.

---

##  How the Application Works

### 1. Location Tracking
The app requests runtime location permission using MAUI Essentials.  
When the user clicks the tracking button:

- GPS location is retrieved using `Geolocation.GetLocationAsync`
- Latitude and longitude are captured
- A timestamp is generated

### 2. Data Persistence (SQLite)
The captured coordinates are stored locally using SQLite.

The `LocationRepository` class:

- Creates database connection
- Ensures table creation
- Saves coordinates asynchronously
- Retrieves history for visualization

The `GeoPoint` model represents each record with:
- RecordId (Primary Key)
- Latitude
- Longitude
- Timestamp

### 3. Heat Map Visualization
The heat map is simulated using the MAUI Maps `Circle` element.

For each stored point:
- A semi-transparent circle is drawn
- Multiple overlapping circles create density effect
- This visually represents movement patterns

### 4. Map Interaction
After logging a new point:
- A heat circle is immediately rendered
- The map automatically moves to the user's current region

---


---

##  Features

- Real-time GPS tracking
- Local SQLite storage
- Heat map style visualization
- Cross-platform (Android & iOS)
- Clean architecture with repository pattern
- Async database operations
- Immediate visual feedback on tracking

---

##  Technologies Used

- .NET MAUI
- C#
- SQLite (sqlite-net-pcl)
- MAUI Maps
- MAUI Essentials (Geolocation & Permissions)

---

## Setup Instructions

### Prerequisites
- Visual Studio 2022 or later
- .NET 7 / .NET 8 MAUI workload
- Android Emulator or Physical Device

### Installation

1. Clone the repository
2. Open solution in Visual Studio
3. Restore NuGet packages:
   - Microsoft.Maui.Controls.Maps
   - sqlite-net-pcl
4. Build and Run

---

##  Usage

1. Grant location permission
2. Tap **Track Location** to save coordinates
3. Tap **Render Heat Map** to visualize history
4. Move and zoom the map to inspect density

---

##  Android Permissions

Add inside `Platforms/Android/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

```
---

## Learning Outcomes

### This project demonstrates:

- Device sensor integration

- Local mobile database design

- Map overlay visualization

- Repository pattern in MAUI

- Async programming

- Spatial data visualization concepts

---
## Future Improvements

- Background tracking

- True gradient heatmap rendering

- Path polyline drawing

- Export location history

- Cloud sync

- Battery optimized tracking

- Filtering by time range

---
## Author

Developed as a .NET MAUI assignment project focused on location tracking and spatial visualization.
