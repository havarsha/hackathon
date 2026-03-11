# hackathon
Disaster Response & Volunteer Coordination Platform
Overview

The Disaster Response & Volunteer Coordination Platform is a full-stack web application designed to help people coordinate efficiently during natural disasters such as floods, earthquakes, landslides, and fires.

The platform connects victims, volunteers, NGOs, and authorities in one centralized system to improve rescue response time and resource distribution.

The goal is to provide a simple, fast, and reliable platform where emergency requests can be raised, volunteers can respond quickly, and authorities can monitor disaster situations in real time.

Key Features
1. SOS Emergency System

Victims can send SOS emergency requests through the platform.

Features:

One-click SOS button

Automatic location capture using browser geolocation

Ability to add:

type of disaster

number of people affected

urgency level

additional notes

2. Live Disaster Map

The platform displays all SOS requests on an interactive map.

Color-coded markers help identify urgency levels:

🔴 Red – Critical

🟡 Yellow – Moderate

🟢 Green – Resolved

This helps volunteers and authorities quickly locate emergencies.

3. Volunteer Coordination

Volunteers can register and offer their services during disasters.

Volunteer features:

Skill registration (medical aid, rescue, transport, food distribution)

View nearby SOS requests

Accept and manage rescue tasks

Update task status

4. Real-Time Notifications

When a new SOS request is created:

Volunteers nearby receive alerts

Authorities are notified instantly

This ensures faster response time during emergencies.

5. Resource Tracking

Administrators can manage and monitor disaster relief resources.

Resources tracked include:

Food supplies

Drinking water

Medical aid

Shelter availability

This helps ensure resources are distributed efficiently.

6. Admin Dashboard

Authorities have access to a dashboard that displays:

Total emergency requests

Active volunteers

Resolved rescue cases

Resource distribution statistics

This dashboard provides a real-time overview of the disaster situation.

7. Image Upload for Damage Reporting

Victims can upload images showing the damage or their situation.

This helps volunteers and rescue teams better understand the severity of the situation before arriving.

8. Communication System

Victims and volunteers can communicate directly through the platform to coordinate rescue operations effectively.

9. Weather Integration

The platform integrates a weather API to display current weather conditions and disaster warnings.

This helps authorities monitor potential disaster risks.

10. Family Status Check System

During disasters, families often worry about the safety of their loved ones.

The platform includes a Family Status Check feature where users can mark themselves as SAFE.

Family members can search for them using:

Name

Phone number

Example result:

Name: Ramesh Kumar
Status: SAFE
Location: Relief Camp 2
Updated: 10 minutes ago

This feature helps reduce panic and improves communication during disasters.

Technology Stack
Frontend

React.js

HTML

CSS

JavaScript

Backend

Node.js

Express.js

Database

MongoDB

APIs Used

Google Maps API (for disaster map and location services)

Geolocation API (to capture user location)

Weather API (for disaster warnings)

System Architecture

User → Frontend (React)
Frontend → Backend API (Node.js / Express)
Backend → MongoDB Database
External APIs → Maps & Weather Data
