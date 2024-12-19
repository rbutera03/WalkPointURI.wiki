## API Documentation

This page of the wiki outlines the Web APIs and our cloud functions. It includes details about API endpoints, request/response formats, and authentication mechanisms.

### API Endpoints

Mapbox Directions API
-Endpoint 1: https://api.mapbox.com/directions/v5/mapbox/walking/{start_lng},{start_lat};{end_lng},{end_lat}
-Purpose: Fetches walking route data between a starting point and an ending point.
-Request Method: GET
-Parameters: 
          -geometries: Specifies the output geometry format. Value: geojson
          -access_token: The Mapbox API token


### Request and Response Formats
Headers, parameters, and JSON schemas for each endpoint.
Mapbox Directions API
-Method: GET
-Headers: None Required
-Query Parameters:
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
The app uses email/password for user authentication and manages API keys.