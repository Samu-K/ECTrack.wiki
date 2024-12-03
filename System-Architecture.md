# System Architecture

## High-Level Description
ECTrack is designed using the **Model-View-Controller (MVC)** architecture. This structure ensures separation of concerns, making the application easier to maintain, scale, and test.

### Key Components
- **Model**: Handles data processing and API integration.
- **View**: Displays the user interface using JavaFX.
- **Controller**: Manages interactions between the Model and View.

### Diagram
![High-level diagram of MVC architecture](https://github.com/Samu-K/ECTrack/blob/main/docs/images/proto_arch_diagram.png) \

## Component Relationships
- **View → Controller**: Sends user inputs for processing.
- **Controller → Model**: Requests or updates data.
- **Model → View**: Notifies changes to update the interface.

[Go to Boundaries and Interfaces](Boundaries-and-Interfaces)
