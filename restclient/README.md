# RestClient Android App

This is an Android application that consumes a REST API for managing bank accounts with CRUD operations. It supports both JSON and XML data formats using Retrofit.

## Features

- Display list of bank accounts
- Add new accounts
- Update existing accounts
- Delete accounts
- Switch between JSON and XML data formats

## Project Structure

- `app/src/main/java/ma/projet/restclient/` - Main application code
  - `entities/` - Data models (Compte, CompteList)
  - `api/` - Retrofit service interface
  - `config/` - Retrofit configuration
  - `repository/` - Data repository layer
  - `adapter/` - RecyclerView adapter
  - `MainActivity.java` - Main activity
- `app/src/main/res/` - Resources
  - `layout/` - XML layouts
  - `values/` - Strings and colors
  - `xml/` - Network security config

## Setup

1. Open the project in Android Studio
2. Ensure you have the REST server running on `http://10.0.2.2:8082`
3. Build and run the app on an emulator or device

## Dependencies

The app uses the following libraries:
- Retrofit for HTTP requests
- Gson for JSON parsing
- Simple XML for XML parsing
- Material Components for UI

## Testing

To test the app:
1. Start the REST server
2. Run the app
3. Switch between JSON and XML formats
4. Perform CRUD operations on accounts

Note: The Java errors shown in the IDE are due to missing Android SDK dependencies. They will resolve once the project is opened in Android Studio with proper SDK setup.
