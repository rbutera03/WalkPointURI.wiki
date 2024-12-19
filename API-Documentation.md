## API Documentation

This page of the wiki outlines the Web APIs and our cloud functions. It includes details about API endpoints, request/response formats, and authentication mechanisms.<br />

### API Endpoints

**Mapbox Directions API**<br />
-Endpoint 1: https://api.mapbox.com/directions/v5/mapbox/walking/{start_lng},{start_lat};{end_lng},{end_lat}<br />
-Purpose: Fetches walking route data between a starting point and an ending point.<br />
-Request Method: GET<br />
-Parameters: 
          -geometries: Specifies the output geometry format. Value: geojson
          -access_token: The Mapbox API token


**Time API**<br />
-Endpoint 2: https://timeapi.io/api/time/current/zone<br />
-Purpose: Fetches the current time for a specified time zone.<br />
-Request Method: GET<br />
-Parameters: 
          -timeZone: Specifies the time zone. (Example: America/New_York)

**Weather API (Open-Meteo)**<br />
-Endpoint 3: https://api.open-meteo.com/v1/forecast<br />
-Purpose: Provides weather data, including the current weather, for a specified location.<br />
-Request Method: GET<br />
-Parameters: 
          -latitude: Latitude of the location (e.g., 41.4862).GET<br />
          -longitude: Longitude of the location (e.g., -71.5307).GET<br />
          -current_weather: Boolean to fetch current weather (true or false).GET<br />
          -temperature_unit: Unit of temperature (fahrenheit or celsius).GET<br />

### Request and Response Formats<br />
_Headers, parameters, and JSON schemas for each endpoint._<br />
**Mapbox Directions API**<br />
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
**Time API**<br />
-Method: GET<br />
-Headers: None Required<br />
-Query Parameters:<br />
```
GET https://timeapi.io/api/time/current/zone?timeZone=America%2FNew_York

```
-Response:  
Format: JSON  
```
{
  "year": 2024,
  "month": 12,
  "day": 18,
  "hour": 22,
  "minute": 33,
  "seconds": 44,
  "milliSeconds": 209,
  "dateTime": "2024-12-18T22:33:44.2095842",
  "date": "12/18/2024",
  "time": "22:33",
  "timeZone": "America/New_York",
  "dayOfWeek": "Wednesday",
  "dstActive": false
}
```
**Weather API (Open-Meteo)**<br />
-Method: GET<br />
-Headers: None Required<br />
-Query Parameters:<br />
```
GET https://api.open-meteo.com/v1/forecast?latitude=41.4862&longitude=-71.5307&current_weather=true&temperature_unit=fahrenheit

```
-Response:  
Format: JSON  
```
{
  "latitude": 41.48328,
  "longitude": -71.52188,
  "generationtime_ms": 0.06902217864990234,
  "utc_offset_seconds": 0,
  "timezone": "GMT",
  "timezone_abbreviation": "GMT",
  "elevation": 49,
  "current_weather_units": {
    "time": "iso8601",
    "interval": "seconds",
    "temperature": "°F",
    "windspeed": "km/h",
    "winddirection": "°",
    "is_day": "",
    "weathercode": "wmo code"
  },
  "current_weather": {
    "time": "2024-12-19T03:45",
    "interval": 900,
    "temperature": 48.9,
    "windspeed": 11.2,
    "winddirection": 303,
    "is_day": 0,
    "weathercode": 63
  }
}
```

### Authentication
**Mapbox Directions API:**<br />
Mechanism: API Key<br />
Details:<br />
    The widget uses a Mapbox Access Token (mapboxToken) embedded in the widget.<br />
    Tokens are managed within the application securely, ensuring proper access controls to prevent unauthorized usage.<br />

**Time API:**<br />
No authentication required.

**Weather API (Open-Metero):**<br />
No authentication required.