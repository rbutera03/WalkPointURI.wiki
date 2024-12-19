## API Documentation

This page of the wiki outlines the Web APIs and our cloud functions. It includes details about API endpoints, request/response formats, and authentication mechanisms.<br />

### API Endpoints

Mapbox Directions API
-Endpoint 1: https://api.mapbox.com/directions/v5/mapbox/walking/{start_lng},{start_lat};{end_lng},{end_lat}<br />
-Purpose: Fetches walking route data between a starting point and an ending point.<br />
-Request Method: GET<br />
-Parameters: 
          -geometries: Specifies the output geometry format. Value: geojson
          -access_token: The Mapbox API token


### Request and Response Formats<br />
Headers, parameters, and JSON schemas for each endpoint.<br />
Mapbox Directions API<br />
-Method: GET<br />
-Headers: None Required<br />
-Query Parameters:<br />
```
{
  "geometries": "geojson",
  "access_token": "your-mapbox-access-token"
}
```
-Response:  
Format: JSON  
```
{
  "routes": [
    {
      "geometry": {
        "coordinates": [
          [lng, lat],
          ...
        ],
        "type": "LineString"
      },
      "distance": 1234.5, // in meters
      "duration": 456.7  // in seconds
    }
  ]
}

```

### Authentication
Mapbox Directions API:
Mechanism: API Key
Details:
    The widget uses a Mapbox Access Token (mapboxToken) embedded in the widget.
    Tokens are managed within the application securely, ensuring proper access controls to prevent unauthorized usage.
The app uses email/password for user authentication and manages API keys.