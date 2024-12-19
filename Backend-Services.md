## Backend Services

### Authentication

* Firebase Authentication integrates with FlutterFlow to handle user sign-in and account management
* Supports multiple authentication methods including email/password, Google, and phone number verification
* Manages user sessions and secure token handling automatically
* FlutterFlow provides pre-built UI components and flows for auth screens

### Database Security

* Firestore security rules control read/write access to your database
* Rules can be based on user authentication status, user roles, data ownership
* FlutterFlow helps generate basic security rules but can be customized for more complex permissions

### Metrics/Analytics

* Firebase Analytics automatically tracks key events like app opens, screen views, and crashes
* Custom events can be defined in FlutterFlow to track specific user actions
* Provides insights on user engagement, retention, and behavior
* Data appears in Firebase Console with detailed reporting and filters

### Remote Configuration

* Allows changing app behavior and appearance without deploying updates
* Can target different user segments with specific configurations
* Useful for A/B testing, feature flags, and seasonal changes
* FlutterFlow provides UI to manage remote config parameters and conditions

## Custom Widgets & Custom Functions

### CustomMapWidget

* Implements dynamic route calculation using the Mapbox Directions API, allowing users to view optimized walking routes on the map. It displays route details, including distance in miles and estimated travel time in minutes.
* Leverages the Geolocator package to fetch and display the user's current location, enhancing the map's interactivity and user experience.
* Features an interactive map using Flutter Map and Leaflet integrations, enabling users to set start and end points dynamically or reset them by tapping on the map.
* Provides visual representation of routes with polyline layers, start and end markers, and an info panel displaying route details, updated in real time based on user input or geolocation changes.

### getWeatherImagePath

* The getWeatherImagePath function maps specific weather codes to corresponding image URLs or a default fallback image, enabling dynamic weather visualization within the app.
* The function handles a wide range of weather scenarios, ensuring robust support for different conditions, such as clear skies, drizzle, heavy snow, and thunderstorms, through a structured switch statement.

### getNextRoute64 / getNextRoute66 / getNextRoute69

* These three functions are the exact same except for different time/day schedules.
* The functions determines the next available bus time by comparing the current time against a predefined schedule, ensuring timely route information for different days (weekdays, Saturdays, and Sundays).
It utilizes helper functions to format time, determine the day type, and filter upcoming times, providing a clear and modular approach for processing bus schedules efficiently.