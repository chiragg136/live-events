# INNOSKILL Event Finder

A web application that detects and displays live events within a 10km radius of the user's location. The app is specifically focused on INNOSKILL events at Manav Rachna International Institute of Research and Studies.

## Features

- **Location-Based Event Finding**: Displays events happening within a customizable radius (default 10km)
- **Voice Control**: Hands-free operation through voice commands
- **Real-Time Event Updates**: Automatically refreshes event data
- **Interactive Map**: Shows event locations on an easy-to-navigate map
- **Detailed Information**: View complete details about each event
- **Responsive Design**: Works on mobile, tablet, and desktop devices

## Technology Stack

- **Frontend**: React, TypeScript, Tailwind CSS, Shadcn UI
- **Backend**: Node.js, Express
- **Maps**: Leaflet for interactive maps
- **State Management**: React Context API
- **Data Handling**: TanStack Query

## Voice Commands

The application supports various voice commands:
- "Refresh events" - Refreshes the event list
- "Open settings" - Opens the settings panel
- "Close modal" - Closes any open modal window
- "Increase radius" - Increases the search radius
- "Decrease radius" - Decreases the search radius
- "Set radius to 5" - Sets the search radius to a specific value
- "List events" - Lists available events
- "Help" - Provides information about available commands

## Default Location

The application defaults to the location of Manav Rachna International Institute of Research and Studies (28.4513, 77.2866) but will attempt to use the user's current location if geolocation is available and permitted.

## Running the Application

```
npm run dev
```

This starts both the frontend and backend servers.