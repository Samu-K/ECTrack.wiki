# Components and Responsibilities

## Overview
Below is a list of key components and their responsibilities:

### Backend
- **`ApiService`**: Handles API calls, retrieves data, and parses responses from the APIs.
- **`ApiData`**: Data object representing pricing, usage, and temperature information.
- **`QueryHandler`**: Processes queries and filters data for different time periods.
- **`MainApp`**: Initializes the application and manages the JavaFX lifecycle.

### Controllers
- **`LandingController`**: Manages the landing page and user interactions.
- **`MainController`**: Acts as the central hub for event handling and coordinating between components.
- **`QueryLoadController`**: Handles query-specific operations, such as fetching filtered data.

### View
- **JavaFX GUI**: Renders graphs (pricing, usage, and temperature trends) and manages user input controls.

[Go to Design Decisions](Design-Decisions)