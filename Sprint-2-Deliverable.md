# Table of Contents

- [List of Implemented Business Questions](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-2-Deliverable#list-of-implemented-business-questions)
  - [Type 2](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-2-Deliverable#type-2)
  - [Type 3](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-2-Deliverable#type-3)
  - [Type 4](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-2-Deliverable#type-4)
- [Analytics pipeline](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-2-Deliverable#analytics-pipeline)
- [Arquitectural Design](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-2-Deliverable#architectural-design)
- [List of Implemented Features](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-2-Deliverable#list-of-implemented-features)
- [Ethics Video](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-2-Deliverable#ethics-video) 
- [Sprint 2 Contributions](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-2-Deliverable#sprint-2-contributions)


# List of Implemented Business Questions
Some of the **business questions** were implemented through an **analytics pipeline** connected to **Firebase**, which uses a **Firestore database**. This pipeline communicates with **Looker Studio**, our main visualization tool for all business questions that are not directly visible to the user within the app.

For a comprehensive view of our analytics, you can explore the following report:

[View Analytics Report in Looker Studio](https://lookerstudio.google.com/reporting/e7933023-63cb-4985-b239-d853eedf02f4)

This setup allows us to gather, process, and visualize critical insights that help drive decision-making and continuous improvement of the app.

## Type 2

### 2.1
Question: What other artworks or exhibitions might interest the user based on his/her previous searches and interactions?

Context: This question allows the app to provide personalized recommendations for other artworks or exhibitions that align with the user’s preferences. By analyzing the user’s past searches, viewed artworks, and interactions within the app, the analytical engine can suggest similar or related pieces that the user might enjoy, enhancing their overall experience.

This BQ was implemented for both Flutter and Kotlin app.

### Flutter app (_Implemented by Juan Camilo Neira Campos_)

https://github.com/user-attachments/assets/8d427232-af2a-4ea4-8701-bedbbd6fd276

## Type 3

### 3.1
_Implemented by Daniel Villar_

Question: What is the proportion of users who actively engage in the forum compared to those who simply open the forum feature, and how does this engagement index change over time?

Context: This question aims to measure the effectiveness of the forum feature in the app by calculating the ratio of users who participate (e.g., comment, or like) compared to those who only view or open the forum without engaging. This "engagement index" provides valuable insights into how compelling and interactive the forum is for users. By tracking this index over time, the app can identify trends in user engagement, determine whether changes or improvements to the forum are having the desired effect, and make data-driven decisions to enhance user participation. This question is crucial for understanding user behavior and optimizing the forum's role in the app’s overall ecosystem.

### 3.2
_Implemented by David Santiago Vargas_

Question: How often do users complete the full audio description for a piece of art versus skipping or stopping early?

Context: This question focuses on understanding user engagement with the audio description feature, a critical aspect of the app's functionality, especially for visually impaired users. By analyzing how often users listen to the entire audio description versus abandoning it midway, the app can identify potential issues in content quality, length, or relevance. This data will help in refining the audio content to better match user expectations, thus enhancing the overall user experience and ensuring the app effectively serves its core audience.


<p align="center">
  <img src="https://github.com/user-attachments/assets/c5ff0683-bf96-4731-a2c8-ae624b7da0f0" alt="BQ32" width="700"/>
</p>

### 3.3 
_Implemented by Sebastian Guerrero_

Question: Which three core functionalities are being used, on average, the most in the last month?

Context: This question helps identify what are the top funtionalities being used, giving the developers an idea on what features they should center and develop more. This analysis can provide insights into user preferences and behaviors, helping to understand which features are most valuable to users. This information could guide future development efforts, such as enhancing popular features, ensuring they remain robust, and possibly expanding their capabilities based on their high usage.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4a1fe817-cf19-44c2-ad92-52e6bdea5be1" alt="BQ33" width="700"/>
</p>


## Type 4

### 4.1
Question: What is the most saved/liked artwork in a museum in the last month?

Context: This question focuses on how museum administrators can utilize the app's data to make informed decisions that enhance the overall visitor experience. By analyzing trends in user behavior, such as which exhibits are most interacted with, museums can optimize their exhibits and services to better meet the needs and interests of their visitors and can create souvenirs for specific atrwoks.


# Analytics pipeline

![Analytics pipeline (AP) (1)](https://github.com/user-attachments/assets/6fb9501b-8850-4400-ab45-cf5f20e45f60)

In our ArtLens application, we manage analytics through two distinct pipelines that address different types of business questions. These pipelines are specifically designed to handle various use cases based on the nature of the data and the outputs required. The system is divided into two workflows: one that processes data within the backend of the app and another that leverages external tools for more advanced visualizations.

For business questions categorized as Type 2 and Type 4, which focus on optimizing user experience and enhancing museum interactions based on user feedback, the entire process is handled internally within the backend of the app. The pipeline begins with an HTTP request from the ArtLens app, where relevant data is captured and transmitted to the backend, managed by Django. The data, formatted in JSON, goes through a validation and cleaning process to ensure accuracy and consistency. Once the data is validated and cleaned, it is normalized and transformed to prepare it for visualization. The cleaned and structured data is curated to meet the specific goals of the analysis. Ultimately, the curated data is used to generate visualizations that are directly integrated into the ArtLens app, ensuring a streamlined approach to improving user experiences without requiring complex dashboards.

For business questions categorized as Type 1 and Type 3, which require more advanced data analysis, such as performance metrics and real-time audio descriptions across different devices, we use a more robust pipeline. In this workflow, the data starts within the ArtLens app and is stored in Firestore, which is hosted on Google Cloud. Firestore acts as a scalable real-time database to manage large volumes of data effectively. From there, the data flows into BigQuery, Google Cloud’s powerful data warehouse solution, where it can handle complex queries and process large datasets efficiently. After this, the data undergoes validation and cleaning, ensuring it is accurate and consistent before moving further. Once cleaned, the data is normalized and transformed into a usable format, which supports the subsequent stages of analysis and visualization. The transformed data is curated to fit the specific requirements of the analytics reports. Finally, the curated data is passed to Looker Studio, where detailed and comprehensive dashboards and reports are generated. These reports are used both internally within the ArtLens app for optimizing app performance and externally for third-party entities, such as museums, which can use the insights to enhance exhibit curation and improve visitor experiences.

By dividing the pipeline in this manner, we ensure that simpler data operations are handled efficiently within the app itself, while more complex analyses are performed using advanced external tools that are designed to handle large-scale data visualization.

# Architectural Design 

## Flutter Architecture

<p align="center">
  <img src="https://github.com/user-attachments/assets/8de089d4-5c9e-48d5-877a-533cf9ddfd1b" alt="Architectural design (AD) - Página 2" width="500"/>
</p>

## Kotlin Architecture

<p align="center">
  <img src="https://github.com/user-attachments/assets/5cb1cf81-2381-428c-8bc7-bc099c6f17d2" alt="kot diagram" width="500"/>
</p>

---

We employ a multi-tier architecture combined with a set of design patterns and tactics to ensure clean separation of concerns, scalability, and maintainability. Below, we describe the architecture and design patterns that we are using, accompanied by explanations for each one.

## 1. Multi-tier Architecture
We adopt a **multi-tier (n-tier) architecture** where the system is divided into distinct layers. In our case, we have two primary tiers:
- **Mobile**: The client-side of the application where the user interacts with the app.
- **External Services (Django)**: This layer handles external services such as backend APIs that manage data, authentication, and business logic.

The separation between the mobile app and external services allows for scalability, as changes to the backend can be made independently from the frontend. It also enhances security since the mobile app communicates with Django through clearly defined APIs.

## 2. Model-View-ViewModel (MVVM)
Within the Flutter and Kotlinn application, we use the **MVVM pattern** to structure the internal layers of the mobile app:
- **Model**: Contains the business logic and data management. This layer interacts with the external services (Django) through the service adapter and performs data manipulation.
- **View**: Represents the user interface. It displays data from the ViewModel and handles user interactions.
- **ViewModel**: Acts as an intermediary between the Model and the View. It retrieves data from the Model and updates the View, ensuring that the UI remains in sync with the underlying business logic and state changes.

The **MVVM pattern** is chosen because it provides a clear separation between the UI and business logic, which improves testability and maintainability of the application.

## 3. Facade Pattern
Within the ViewModel, we implement the **Facade pattern** to simplify interactions with the services. The ViewModel provides a single interface for the View to interact with, abstracting the complexity of service calls and business logic.

By using the **Facade pattern**, we ensure that the View only communicates with the ViewModel, and the ViewModel encapsulates all the logic related to retrieving data, invoking business logic, and calling external services. This keeps the View layer clean and focused on UI-related concerns.

## 3.B Factory Pattern.

**In Kotlin**, ViewModels allow us to pass a facade as a dependency to avoid the ViewModel itself being responsible for instantiating services or managing API communications. This approach follows the separation of concerns principle, ensuring that the ViewModel only handles presentation logic, while API interactions and business logic are managed by the facade.

To achieve this, we use a ViewModelFactory, which is responsible for creating the necessary ViewModels for each Activity and passing them a single instance of the facade. This ensures that there is only one instance of the facade (singleton) for all ViewModels in the application, enabling efficient reuse of services and avoiding duplication of API instances and connections.

Thanks to this structure, the ViewModels don't need to worry about creating or fetching data themselves; they receive LiveData directly from the facade, allowing data changes to automatically flow into the UI.

## 4. Service Adapter Pattern
In the Model layer, we implement the **Service Adapter pattern** to manage communication with external services, specifically our Django backend. The adapter centralizes all service requests, making it easier to handle changes to API endpoints or service logic without affecting the rest of the app.

The **Service Adapter** receives all requests from the ViewModel and handles API communication in one place, ensuring that service interaction is abstracted from the rest of the codebase.

* In Kotlin, the ViewModels do not communicate with the services directly; they communicate with the [facade](#3-facade-pattern), which connects to all the services in case multiple ones are needed within a unique ViewModel. Additionally, the facade also enables a singleton pattern (explained in detail in its section), which directly instantiates the APIs and services that handles the communication with the backend.

## 5. Singleton Pattern
We apply the **Singleton pattern** for the Service Adapter class to ensure that only one instance of the Service Adapter is created and used throughout the application. This avoids unnecessary reinitialization and ensures that all parts of the app share the same service configuration and state.

Using the **Singleton pattern** reduces memory usage and guarantees a consistent state across the app when interacting with external services.

* In Kotlin, the Singleton pattern is implemented through the FacadeProvider, which centralizes the creation of APIs and services. This ensures that there is a single instance of the facade, shared across all ViewModels, optimizing resource usage and maintaining data consistency. Additionally, the use of `by lazy` ensures that the facade is instantiated only when needed, improving efficiency. The connections made through Retrofit, such as the APIs for artists, artworks, museums, users, and comments, are instantiated only once. This means that instead of creating multiple connections to the same services each time a ViewModel needs to interact with the backend (for example, to retrieve artist data), those connections are reused, enhancing the application's performance.

## 6. Observer Pattern
Flutter inherently uses the **Observer pattern**, specifically through state management solutions like **Cubit**. In this pattern:
- The **Cubit** acts as the subject, publishing state changes whenever the app's data or business logic changes.
- The **View** acts as the observer, reacting to these state changes and updating the UI accordingly.

In Kotlin, **LiveData** in the ViewModel represents the state or data that changes. This LiveData emits notifications to any registered observer (such as viewModels and activities) when the data changes.

This pattern allows for real-time updates in the UI whenever the underlying data changes, ensuring that the user experience is responsive and up to date.

## Rationale Behind the Design Choices

- **Multi-tier Architecture**: This architecture separates concerns between the frontend (Flutter/Kotlin) and backend (Django), making the system more modular, scalable, and maintainable.
- **MVVM**: We chose this pattern because it clearly separates the UI from the business logic, promoting testability and reducing complexity in the UI layer. In both Kotlin and Flutter, the ViewModel handles the logic and the View observes changes in data, ensuring that the UI reacts dynamically to changes in state.
- **Facade Pattern**: The Facade pattern provides a simple interface for interacting with multiple services, improving the clarity of the ViewModel and reducing coupling between the View and Model.
- **Factory**: In Kotlin, the Factory pattern is essential for creating ViewModels. This allows us to pass dependencies, such as the Facade, into each ViewModel during their creation.
- **Service Adapter Pattern**: This pattern centralizes service communication, reducing redundancy and simplifying maintenance when interacting with external APIs (e.g., Django backend). Both applications use this pattern to manage API interactions.
- **Singleton Pattern**: Using a Singleton for the applications ensures that all service-related operations are consistent across the app and reduces the overhead of creating multiple instances.
- **Observer Pattern**: Flutter’s built-in Observer pattern through state management tools like Cubit ensures efficient UI updates in response to changes in the app’s data, enhancing user experience. In kotlin, we use LiveData to ensures the pattern.

By combining these design patterns, our applications achieves a clean, modular, and scalable structure that is easy to maintain and extend as the system grows.

## Backend

We developed a backend using Django and containerized it with Docker to ensure consistency and portability. Once the container was ready, we deployed it on a virtual machine hosted in Google Cloud Platform (GCP). This approach allowed us to leverage the scalability and flexibility of GCP while keeping the deployment process efficient and streamlined through Docker.

## Unified Modeling Language (UML)

<p align="center">
  <img src="https://github.com/user-attachments/assets/f5aa49cb-5a19-4670-b605-d01f754f3732" alt="UMLMoviles drawio" width="500"/>
</p>


The UML diagram provides a clear representation of the database schema designed for the Django backend using SQLite as the underlying database. This schema focuses on managing entities related to artworks, museums, artists, users, and user interactions in a system that could serve an art-related or cultural heritage application. The diagram illustrates the relationships between these entities and their interactions, which help define the structure and flow of data within the application.

Entity Relationships:
* Museum: The Museum entity plays a central role in the application as it represents the institutions where artworks are housed. Each museum is associated with multiple artworks, reflecting the real-world scenario where a museum can display numerous pieces of art. The relationship between Museum and Artwork is one-to-many, meaning that one museum can have many associated artworks, but each artwork belongs to a single museum. This relationship allows the system to organize artworks by their location and institution.

* Artist: The Artist entity represents the creators of the artworks in the system. Similar to the relationship between Museum and Artwork, the relationship between Artist and Artwork is one-to-many, meaning an artist can create many artworks, but each artwork is created by a single artist. This helps the system manage the association between each artwork and its creator, enabling the display of all works by a particular artist.

* Artwork: The Artwork entity is at the core of the system, acting as the main object that users interact with. It holds data on individual pieces of art, and it is linked to both the Museum and Artist entities. This structure allows the system to organize each artwork by both its creator and the museum where it is displayed. Additionally, each artwork can receive comments from users, reflecting a many-to-one relationship with the Comment entity, where many users can leave feedback or thoughts on a single piece of art.

* User: The User entity represents individuals who engage with the system. Users can interact with the artworks by viewing and leaving comments on them. The relationship between User and Comment is one-to-many, where one user can leave multiple comments, but each comment is associated with a single user. This allows the system to track user engagement and foster a community around the artwork, encouraging discussions and shared insights.

* Comment: The Comment entity enables interaction between users and artworks. Users can leave comments on artworks, creating a social element within the application. This many-to-one relationship between Comment and Artwork allows multiple users to leave comments on a single artwork, fostering engagement. Additionally, each comment is tied to a specific user, maintaining the link between user contributions and the artworks they engage with.


# List of Implemented Features

Implemented mobile app features:
* Use of at least one sensor in the phone: Scan a QR code.
* Answer type 2 questions: What are the saved/liked artworks by the user?
* Are context aware: Which 3 museums are closest to the user's current position?
* Are considered smart features: Text to speech of the artwork interpretation.
* Allow users authentication: Log in and register a user.
* Use external services: Invoke the Django backend to get an artist and all his/her artworks (artist view). 


## Use of at least one sensor in the phone: Scan a QR code.

### Flutter
https://github.com/user-attachments/assets/6a169a43-9144-46ea-9f53-3cd8917a6f9b

### Kotlin

https://github.com/user-attachments/assets/f899c2e1-f648-49ac-a871-8b24af0a278f

## Answer type 2 questions: What are the saved/liked artworks by the user?

### Flutter

https://github.com/user-attachments/assets/075949d7-b453-46df-8c0d-7ae4a5360c71


### Kotlin


https://github.com/user-attachments/assets/f6e1a5de-dff3-4e31-8eaf-d1aa01283af0



## Are context aware: Which 3 museums are closest to the user's current position?

### Flutter

https://github.com/user-attachments/assets/c99999b6-8783-4bc9-ab9b-a67ebf73d336

### Kotlin


## Are considered smart features: Text to speech of the artwork interpretation.

### Flutter

https://github.com/user-attachments/assets/36561a1c-ab32-4aa3-965e-524b060ff1a0


### Kotlin


https://github.com/user-attachments/assets/fa17dba9-c2b9-454e-af3d-c5cb739d53b4



## Allow users authentication: Log in and register a user.

### Flutter

https://github.com/user-attachments/assets/5ca7867d-6972-4bbd-8a0a-f7b8626b4fa4


### Kotlin

## Use external services: Invoke the Django backend to get an artist and all his/her artworks (artist view). 

### Flutter


https://github.com/user-attachments/assets/a1521a1e-af53-4790-820e-d0540fa7c20d



### Kotlin


# Ethics Video

# Sprint 2 Contributions

- **Daniel Villar**
  - Design and Implementation of UI
  - Architectural Design
  - Design and implementation of some endpoints in the the backend
  - Design and implementation of Analytics Pipeline
  - Feature Implementation: The functionality that is context aware using the map and getting the three nearest museums from the user (Flutter)
  - Feature Implementation: Implementation of Artwork view and the functionality that answers type 2 questions: What is the detailed information of the artwork that is associated to the specific QR code that the user is scanning? (Flutter)
  - Implementation of Business Question 3.1

- **Sebastian Guerrero**
  - Design and Implementation of UI
  - Architectural Design
 
- **Juan Camilo Neira Campos**
  - Design and Implementation of UI
  - Architectural Design
  - Design and implementation of Django backend
  - Design and implementation of Analytics Pipeline
  - Feature Implementation: Scan a QR code (Flutter)
  - Feature Implementation: Get an artist and all his/her artworks (Flutter)
  - Implementation of Business Question 2.1 in the Flutter app

- **Santiago Vargas**
  - Design and Implementation of UI 
  - Architectural Design
  - Design and implementation of Analytics Pipeline
  - Feature Implementation: Smart feature Text to speech of the artwork interpretation (Flutter)
  - Feature Implementation: Login and Sign up authentication (Flutter)
  - Feature Implementation: What are the saved/liked artworks by the user? (Flutter)
  - Implementation of Business Question 3.2

- **Dionny Cárdenas**
  - Design and Creation of UI
  - Architectural Design

- **Santiago Najar**
  - Design and Creation of UI
  - Architectural Design

