# Database Schema

### Database Diagram
![Visual Rep of collections and docs](https://i.postimg.cc/pdTdNFT8/Screenshot-2024-12-18-212342.png)

### Collections and Documents
Each collection and document within Firestore is structured as follows:
- Collection 1: Users
- Collection 2: Routes
- Collection 3: Buildings

### Firestore Database Documentation
## Collections Overview

# The database consists of three main collections: users, routes, and buildings. These collections work together to support user authentication, route management, and building location data.

### Collection Schemas

## Users Collection

# Stores authenticated user information and profile data.

# Fields:

* email (string): User's email address
* display_name (string): User's displayed name
* uid (string): Unique identifier for the user
* photo_url (string): Path to user's profile photo
* created_time (DateTime): Timestamp of account creation
* phone_number (string): User's contact number
* grade (string): User's grade level
* gender (string): User's gender
* status (string): User's current status
* survey_score (integer): User's survey results
* taken_survey (boolean): Indicates if user has completed the survey

## Routes Collection

# Contains route information linking buildings and users.

# Fields:

* start (string): Starting building name
* end (string): Destination building name
* routeName (string): Custom name for the route
* userID (Reference): Document reference to users collection
* weekDays (Array<string>): List of days the route is active
* startLat (double): Starting point latitude
* startLng (double): Starting point longitude
* endLat (double): Destination latitude
* endLng (double): Destination longitude

## Buildings Collection

# Stores location data for all buildings.

# Fields:

* name (string): Building name
* lat (double): Building latitude
* long (double): Building longitude

## Relationships

1. Users → Routes

* One-to-many relationship
* Each route document contains a reference to its owner in the users collection via userID
* Routes can be queried by userID to get all routes for a specific user


2. Buildings → Routes

* Referenced relationship
* Routes reference buildings by name in their start and end fields
* Building coordinates are stored in both collections for efficiency:

  * In the buildings collection for reference
  * In the routes collection for quick access during route operations

## Notes

* User authentication is handled through the users collection
* Routes are always associated with a single user through the document reference
* Building names serve as the linking key between buildings and routes
* Coordinate data is duplicated in routes for performance optimization

### JSON Schema
Standard JSON schema per 305Soft guidelines.