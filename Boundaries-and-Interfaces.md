# Boundaries and Interfaces

## Internal Interfaces
### MVC Interactions
The application uses internal interfaces to manage communication between components:
1. **Model → Controller**: Provides data upon request.
2. **Controller → View**: Updates the UI based on user interactions.

### Diagram
![Internal Interfaces Diagram](../images/internal_interfaces.png)

## External Interfaces
### ENTSO-E API
- **Purpose**: To fetch electricity pricing and usage data.
- **Input**: API requests in XML format.
- **Output**: Parsed electricity data for visualization.
- **Integration**: The `ApiService` class handles data retrieval and parsing.

[Go to Components and Responsibilities](Components-and-Responsibilities)
