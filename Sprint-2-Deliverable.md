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

Context: This question allows the app to provide personalized recommendations for other artworks or exhibitions that align with the user’s preferences. By analyzing the user’s past searches, viewed artworks, and interactions within the app, the analytical engine can suggest similar or related pieces that the user might enjoy, enhancing their overall experience. This is a type 2 question because it focuses on improving the user experience by tailoring recommendations to individual user preferences. By providing personalized suggestions, the app can enhance user engagement and satisfaction, ultimately fostering a more meaningful and enjoyable interaction with the content.



This BQ was implemented for both Flutter and Kotlin app.

### Flutter app (_Implemented by Juan Camilo Neira Campos_)

https://github.com/user-attachments/assets/8d427232-af2a-4ea4-8701-bedbbd6fd276

### Kotlinn app (_Implemented by Dionny Cárdenas_)

## Without Log in

https://github.com/user-attachments/assets/351df966-5d71-4da0-b144-e080dc1fe84f

## With Login

https://github.com/user-attachments/assets/3eef7506-0036-4d14-aeb4-7adf6ad71bc4


## Type 3

### 3.1
_Implemented by Daniel Villar_

Question: What is the proportion of users who actively engage in the forum compared to those who simply open the forum feature, and how does this engagement index change over time?

Context: This question aims to measure the effectiveness of the forum feature in the app by calculating the ratio of users who participate (i.e., comment) compared to those who only open the forum without engaging. This "engagement index" provides valuable insights into how compelling and interactive the forum is for users. By tracking this index over time, the app can identify trends in user engagement, determine whether changes or improvements to the forum are having the desired effect, and make data-driven decisions to enhance user participation. This question is crucial for understanding user behavior and optimizing the forum's role in the app’s overall ecosystem. This is a type 3 question because it focuses on analyzing the performance and impact of a specific feature (the forum) to determine whether it meets user needs and expectations. The insights gained can guide decisions regarding enhancements, modifications, or potential removal of the feature based on user engagement trends.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c9f2a777-2d3a-4bf1-8d92-600a87660971" alt="BQ32" width="700"/>
</p>

### 3.2
_Implemented by David Santiago Vargas_

Question: How often do users complete the full audio description for a piece of art versus skipping or stopping early?

Context: This question focuses on understanding user engagement with the audio description feature, a critical aspect of the app's functionality, especially for visually impaired users. By analyzing how often users listen to the entire audio description versus abandoning it midway, the app can identify potential issues in content quality, length, or relevance. This data will help in refining the audio content to better match user expectations, thus enhancing the overall user experience and ensuring the app effectively serves its core audience. This is a type 3 question because it analyzes a specific feature (the audio description) to evaluate its effectiveness and user engagement. The findings will guide decisions regarding potential enhancements or adjustments needed to improve the feature's quality and relevance, ensuring it meets the needs of the intended user base.


<p align="center">
  <img src="https://github.com/user-attachments/assets/c5ff0683-bf96-4731-a2c8-ae624b7da0f0" alt="BQ32" width="700"/>
</p>

### 3.3 
_Implemented by Sebastian Guerrero_

Question: Which three core functionalities are being used, on average, the most in the last month?

Context: This question helps identify what are the top funtionalities being used, giving the developers an idea on what features they should center and develop more. This analysis can provide insights into user preferences and behaviors, helping to understand which features are most valuable to users. This information could guide future development efforts, such as enhancing popular features, ensuring they remain robust, and possibly expanding their capabilities based on their high usage. This is a type 3 question because it analyzes the usage patterns of specific features within the app. Understanding which functionalities are most frequently used allows the business to make informed decisions about resource allocation, feature enhancements, and future development, ensuring that the app evolves in line with user needs and preferences.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4a1fe817-cf19-44c2-ad92-52e6bdea5be1" alt="BQ33" width="700"/>
</p>


## Type 4

### 4.1

_Implemented by Santiago Najar_
Question: What is the most saved/liked artwork in a museum in the last month?

Context: This question focuses on how museum administrators can utilize the app's data to make informed decisions that enhance the overall visitor experience. By analyzing trends in user behavior, such as which exhibits are most interacted with, museums can optimize their exhibits and services to better meet the needs and interests of their visitors and can create souvenirs for specific atrwoks. This is a type 4 question because it explores how museums can leverage user interaction data to generate revenue and enhance their offerings. By understanding which artworks are most popular among visitors, museums can make strategic decisions that not only improve visitor satisfaction but also create opportunities for profit through targeted merchandise and exhibit improvements






# Analytics pipeline

![Analytics pipeline (AP)](https://github.com/user-attachments/assets/3a877ccf-f2e5-472f-975d-9087a281332e)
In our ArtLens application, we manage analytics through two distinct pipelines designed to address different types of business questions. These pipelines ensure the correct handling of data depending on the complexity of the analysis and the nature of the output required, with one pipeline fully integrated into the app's backend and another leveraging external tools for more complex data visualizations.

For business questions categorized as Type 2 and Type 4, which focus on optimizing user experience and providing insights into museum interactions, the pipeline is processed entirely within the app’s backend. The process starts when an HTTP request from the ArtLens app triggers data collection. This data is processed using a Django backend, where it undergoes a series of operations, beginning with various calculations to generate the required metrics. The data is then validated and cleaned to ensure consistency and remove any errors or anomalies. After cleaning, the data is normalized and transformed into a usable format that supports the necessary analytics. Finally, the transformed data is formatted in JSON and is ready for visualization directly within the ArtLens app. This approach allows for efficient data handling and real-time visualizations that are integrated seamlessly into the app’s interface.

On the other hand, business questions categorized as Type 1 and Type 3—which require more sophisticated reporting, such as detailed performance metrics or the tracking of real-time audio description performance—are handled by a more robust and scalable pipeline. In this case, data flows from the ArtLens app into Firestore, hosted on Google Cloud. Firestore serves as a real-time database, allowing us to manage large amounts of data dynamically. The data is then processed using BigQuery, which enables us to handle complex queries and large datasets with ease. After passing through BigQuery, the data undergoes validation and cleaning to ensure accuracy. Once validated, the data is further normalized and transformed, making it ready for the next steps. The curated data is then sent to Looker Studio, a powerful visualization platform. Looker Studio generates detailed dashboards and reports, which are used for both internal insights within the ArtLens app and external reports provided to third-party entities, such as museums. This allows stakeholders to gain valuable insights that can drive decisions on exhibit curation and visitor experiences.

This system ensures that straightforward data processing for user experience enhancements is handled efficiently within the app, while more advanced analytics and visualizations are managed using specialized tools, providing both flexibility and scalability for our analytics needs.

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
In this video, we demonstrate an innovative context-aware feature that allows users to view the three nearest museums based on their current location. As the user's position changes, the app recalculates the distances to nearby museums and updates the display accordingly. This means that if a user moves closer to a previously distant museum, it will appear on the screen, while one of the other museums may drop off the list, ensuring that users always see the top three closest options.

While the video illustrates how this dynamic updating works, please note that we do not show a user physically moving closer to another museum, as that would require a real-time demonstration of movement, which is not feasible for this recording. However, the functionality remains clear: as users navigate through their environment, the app continuously adapts to provide the most relevant and convenient museum options.

### Flutter

https://github.com/user-attachments/assets/c99999b6-8783-4bc9-ab9b-a67ebf73d336

### Kotlin


https://github.com/user-attachments/assets/f5a5e1e8-95e7-4b8c-8760-53b2db6330e9


## Are considered smart features: Text to speech of the artwork interpretation.

### Flutter

https://github.com/user-attachments/assets/36561a1c-ab32-4aa3-965e-524b060ff1a0


### Kotlin


https://github.com/user-attachments/assets/fa17dba9-c2b9-454e-af3d-c5cb739d53b4



## Allow users authentication: Log in and register a user.

### Flutter

https://github.com/user-attachments/assets/5ca7867d-6972-4bbd-8a0a-f7b8626b4fa4


### Kotlin


https://github.com/user-attachments/assets/69cc83b2-acb1-4ef3-bd11-32ed546849ce


## Use external services: Invoke the Django backend to get an artist and all his/her artworks (artist view). 

### Flutter


https://github.com/user-attachments/assets/a1521a1e-af53-4790-820e-d0540fa7c20d



### Kotlin

https://github.com/user-attachments/assets/39b002e4-45bf-4030-855d-29ae7fcca28a



# Ethics Video

_Video source: https://youtu.be/L05hknKTrq0_

[![Video Thumbnail](https://img.youtube.com/vi/L05hknKTrq0/1.jpg)](https://youtu.be/L05hknKTrq0)

# Sprint 2 Contributions

- **Daniel Villar**
  - Design and Implementation of UI
  - Architectural Design
  - Design and implementation of some endpoints in the the backend
  - Design and implementation of Analytics Pipeline
  - Feature Implementation: The functionality that is context aware using the map and getting the three nearest museums from the user (Flutter)
  - Feature Implementation: Implementation of Artwork view that answers type 2 questions: What is the detailed information of the artwork that is associated to the specific QR code that the user is scanning? (Flutter)
  - Implementation of Business Question 3.1
  - Documentation of the Wiki

- **Sebastian Guerrero**
  - Design and Implement the backend of the application
  - Deployment of backend in GCP
  - Design and implementation of analitycs pipeline
  - Implementation of BQ 3.3
  - Creation and configuration
  - Design and Implementation of UI
  - Architectural Design
  - Feature implementation in Kotlin of LogIn
  - Feature implementation in Kotlin of Create Account
  - Feature implementation in Kotlin of Scan Qr code
  - Documentation on project Wiki
 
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
  - Developed and implemented backend some endpoints for the application's entities
  - Architectural implementation (Kotlin)
  - Feature Implementation: Smart feature Text to speech of the artwork interpretation (Kotlin)
  - Feature Implementation: What are the artworks recommended to the user? (Kotlin)
  - Implementation of Business Question 2.1
  - Documentation on project Wiki

- **Santiago Najar**
  - Design and Creation of UI Kotlin
  - Architectural Design
  - Views in Kotlin details, list, etc.
  - Api connection with Google maps
  - Implementation buisness question 4.1
