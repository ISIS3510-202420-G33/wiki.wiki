# Business Questions


# Analytics pipeline


# Architectural Design 

In our Flutter application, we employ a multi-tier architecture combined with a set of design patterns and tactics to ensure clean separation of concerns, scalability, and maintainability. Below, we describe the architecture and design patterns that we are using, accompanied by explanations for each one.

## 1. Multi-tier Architecture
We adopt a **multi-tier (n-tier) architecture** where the system is divided into distinct layers. In our case, we have two primary tiers:
- **Mobile (Flutter)**: The client-side of the application where the user interacts with the app.
- **External Services (Django)**: This layer handles external services such as backend APIs that manage data, authentication, and business logic.

The separation between the mobile app and external services allows for scalability, as changes to the backend can be made independently from the frontend. It also enhances security since the mobile app communicates with Django through clearly defined APIs.

## 2. Model-View-ViewModel (MVVM)
Within the Flutter application, we use the **MVVM pattern** to structure the internal layers of the mobile app:
- **Model**: Contains the business logic and data management. This layer interacts with the external services (Django) through the service adapter and performs data manipulation.
- **View**: Represents the user interface. It displays data from the ViewModel and handles user interactions.
- **ViewModel**: Acts as an intermediary between the Model and the View. It retrieves data from the Model and updates the View, ensuring that the UI remains in sync with the underlying business logic and state changes.

The **MVVM pattern** is chosen because it provides a clear separation between the UI and business logic, which improves testability and maintainability of the application.

## 3. Facade Pattern
Within the ViewModel, we implement the **Facade pattern** to simplify interactions with the services. The ViewModel provides a single interface for the View to interact with, abstracting the complexity of service calls and business logic.

By using the **Facade pattern**, we ensure that the View only communicates with the ViewModel, and the ViewModel encapsulates all the logic related to retrieving data, invoking business logic, and calling external services. This keeps the View layer clean and focused on UI-related concerns.

## 4. Service Adapter Pattern
In the Model layer, we implement the **Service Adapter pattern** to manage communication with external services, specifically our Django backend. The adapter centralizes all service requests, making it easier to handle changes to API endpoints or service logic without affecting the rest of the app.

The **Service Adapter** receives all requests from the ViewModel and handles API communication in one place, ensuring that service interaction is abstracted from the rest of the codebase.

## 5. Singleton Pattern
We apply the **Singleton pattern** for the Service Adapter class to ensure that only one instance of the Service Adapter is created and used throughout the application. This avoids unnecessary reinitialization and ensures that all parts of the app share the same service configuration and state.

Using the **Singleton pattern** reduces memory usage and guarantees a consistent state across the app when interacting with external services.

## 6. Observer Pattern
Flutter inherently uses the **Observer pattern**, specifically through state management solutions like **Cubit**. In this pattern:
- The **Cubit** acts as the subject, publishing state changes whenever the app's data or business logic changes.
- The **View** acts as the observer, reacting to these state changes and updating the UI accordingly.

This pattern allows for real-time updates in the UI whenever the underlying data changes, ensuring that the user experience is responsive and up to date.

---

## Rationale Behind the Design Choices

- **Multi-tier Architecture**: This architecture separates concerns between the frontend (Flutter) and backend (Django), making the system more modular, scalable, and maintainable.
- **MVVM**: We chose this pattern because it clearly separates the UI from the business logic, promoting testability and reducing complexity in the UI layer.
- **Facade Pattern**: The Facade pattern provides a simple interface for interacting with multiple services, improving the clarity of the ViewModel and reducing coupling between the View and Model.
- **Service Adapter Pattern**: This pattern centralizes service communication, reducing redundancy and simplifying maintenance when interacting with external APIs.
- **Singleton Pattern**: Using a Singleton for the Service Adapter ensures that all service-related operations are consistent across the app and reduces the overhead of creating multiple instances.
- **Observer Pattern**: Flutter’s built-in Observer pattern through state management tools like Cubit ensures efficient UI updates in response to changes in the app’s data, enhancing user experience.

By combining these design patterns, our application achieves a clean, modular, and scalable structure that is easy to maintain and extend as the system grows.




# List of Implemented Features

Implemented mobile app features:
o Use of at least one sensor in the phone: Scan a QR code.
o Answer type 2 questions: What are the saved/liked artworks by the user?
o Are context aware: What museums are close to the user?
o Are considered smart features: Text to speech of the artwork interpretation.
o Allow users authentication: Log in and register a user.
o Use external services: Invoke the Django backend to get an artist and all his/her artworks (artist view). 