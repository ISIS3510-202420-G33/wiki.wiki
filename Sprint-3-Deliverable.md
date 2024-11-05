# Table of Contents

- [List of Implemented Features](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-3-Deliverable#list-of-implemented-features)
- [List of Implemented Business Questions](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-3-Deliverable#list-of-implemented-business-questions)
- [Eventual Connectivity Stategies](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-3-Deliverable#eventual-connectivity-stategies)
- [Local Storage Strategies](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-3-Deliverable#local-storage-strategies)
- [Multi-threading Strategies](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-3-Deliverable#multi-threading-strategies)
- [Caching Strategies](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-3-Deliverable#caching-strategies)


# List of Implemented Features
## Sprint 2

## Scan a QR code
### Flutter
https://github.com/user-attachments/assets/6a169a43-9144-46ea-9f53-3cd8917a6f9b

### Kotlin

https://github.com/user-attachments/assets/f899c2e1-f648-49ac-a871-8b24af0a278f

## What are the saved/liked artworks by the user?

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


## Forum just for Flutter



## Implemented Features in Sprint 3
### Flutter

#### Search Bar

https://github.com/user-attachments/assets/29bbb247-076d-4da8-88e7-e6470b6d8528

#### Artists View

https://github.com/user-attachments/assets/c82d7f6b-816a-4957-a551-77958b794d59

#### Museum View

https://github.com/user-attachments/assets/1acfaa3e-e12d-48fa-9f71-e856bfdf78aa

#### Museums View

https://github.com/user-attachments/assets/429fe236-f66e-4a43-8c6b-d613d6cd5d2b

#### Spotlight Artwork 

https://github.com/user-attachments/assets/59eb1fcd-d2b8-43b8-82c9-5b269a8d3ec5

### Kotlin


# List of Implemented Business Questions

## Type 1
### _Implemented by Santiago Najar_

Question: How many times has the app crashed during audio use in the last month?

Context: This question is crucial for assessing the stability and performance of the app's audio component, which is critical for its overall functionality. By understanding how often and under what circumstances the app crashes during audio use, we aim to identify any patterns or issues that might be impacting performance. Currently, we simulate crashes using a test button to measure and debug in a controlled environment, but in a real-world scenario, this would involve monitoring actual user interactions.

The app records the date each crash occurs and aggregates this data to summarize it by day. This allows us to observe trends and determine what might be causing the crashes. Switching from simulated to real data would require only a minor adjustment, specifically changing one line of code to capture genuine crash events rather than simulated ones.

![image](https://github.com/user-attachments/assets/86405b7e-394a-4a9f-9d42-b70b8a49bb9e)


### _Implemented by Sebastian Guerrero_

Question: How many times, in the past two months, did users experience crashes or slowdowns when listening to the audio descriptions of artworks?

Context: This question centers on the app's core functionality of providing real-time audio descriptions, which is crucial for enhancing accessibility. By analyzing telemetry data related to performance issues during audio playback, the business can prioritize fixes that ensure smoother and more consistent experiences for all users, regardless of device or platform. Improving this core feature will significantly impact user satisfaction, particularly for visually impaired users or those who prefer auditory content.

![image](https://github.com/user-attachments/assets/0f926820-e8bc-47f4-8794-b343f6b28600)


## Type 3
### _Implemented by Santiago Vargas_

Question: How are searches distributed among museums, artists, and artworks within the main menu search bar?

Context: This question aims to assess the effectiveness and impact of the main menu search bar feature by analyzing how searches are divided among museums, artists, and artworks. Understanding this distribution provides valuable insight into whether the search bar is fulfilling user needs or if adjustments are necessary to enhance its relevance and accessibility. The findings will support decisions on potential updates or improvements to the search functionality, ensuring it aligns with user expectations and improves the overall user experience.

![image](https://github.com/user-attachments/assets/50a1a9d3-bbae-4c3e-9620-2856e4bfbc75)



## Type 4

### _Implemented by Daniel Villar_

Question: What are the most visited museums in the last month?

Context: Currently, this question is classified as Type 4 because the insights generated can support broader decision-making and cultural planning. For example, by analyzing which museums receive the most visitors, local authorities and cultural organizations can use this data to promote less-visited museums, helping balance visitor distribution and ensuring all cultural sites receive adequate attention. Additionally, recognizing the most successful museums enables continued support for these institutions, potentially using them as models to improve other sites. At present, to determine whether a person has visited a museum, we rely on their capturing an artwork within the museum; this serves as an indicator that they were onsite, as we currently have no other way to confirm a visitor's presence. While it remains a Type 4 question for now, future functionality could make it Type 2 as well. With the addition of personalized recommendations and trending exhibits based on museum visits, users would directly benefit by discovering popular and noteworthy locations, ultimately enhancing their in-app experience through customized content and suggestions.
 
![image](https://github.com/user-attachments/assets/40adda42-d08c-473f-9572-8c734bb44f25)

### _Implemented by Juan Camilo Neira Campos_

**Question:** How has visitor engagement changed for each artwork after being promoted through the app compared to before promotion?

**Context:** This analysis provides insights into the effectiveness of promotion for driving visitor engagement with specific artworks. By comparing engagement metrics (such as average time spent viewing, number of visits, and interactions) before and after an artwork is promoted, museums can measure the direct impact of their promotional strategies. Understanding which artworks experience the greatest boost in engagement can help administrators refine their approach to selecting featured pieces, optimizing promotional timing, and tailoring content to visitor interests. This data-driven approach enables museums to make informed decisions that enhance visitor experience, increase engagement with underrepresented artworks, and strategically allocate marketing resources to maximize their reach and impact.

![image](https://github.com/user-attachments/assets/1acf47ae-8e68-4117-87ec-169534e2a49e)

## Type * 
### _Implemented by Dionny S. Cárdenas_
### *.2
**Question:** What specific exhibits can the museum curate based on user engagement with the app’s recommended artworks? (Type 3/4)

**Context:** In the context of modern museum curation, leveraging data from digital platforms can greatly enhance the visitor experience and ensure exhibits are more aligned with audience interests. The app in question offers personalized artwork recommendations to users based on their preferences. By analyzing user engagement—such as which recommended styles, movements, or artists they interact with most—museums can gain valuable insights into the types of artworks that resonate with their audience. This information can then be used to guide decisions about future exhibits, ensuring they reflect the public’s evolving tastes and interests.

![imagen](https://github.com/user-attachments/assets/ec7d47c0-bd00-43ec-813d-a9aa7322ca18)


# Eventual Connectivity Stategies

## Scenario 1: Offline LogIn Attempt (Flutter)

  _Designed by: David Santiago Vargas Prada_

  - **ID:** 1
  
  - **Event description:** The user is attempting to log in by entering their email and password, but the request fails due to a lack of internet connectivity.

  - **System response:** Disable the "Log In" button and display an informative message to the user indicating that an internet connection is required to log in. Prompt the user to check their connection and retry once connectivity is restored.

  - **Possible Anti-patterns:** #3 Non-Informative Message, #7 Unavailable functionality after connection recovery.

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** NA

  - **Stored data type:** NA

  - **Additional notes:** The system detects when the connection is restored and automatically re-enables it.

## Scenario 2: Offline Account Creation Attempt (Flutter)

  _Designed by: David Santiago Vargas Prada_

  - **ID:** 2
  
  - **Event description:** The user is attempting to create a new account by filling out the registration form, but the request fails due to lack of internet connectivity.

  - **System response:** Disable the "Create Account" button and display an informative message to the user, explaining that an internet connection is necessary to complete the registration process. Suggest they reconnect and retry once they have an active connection.

  - **Possible Anti-patterns:** #3 Non-Informative Message, #7 Unavailable functionality after connection recovery.

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** NA.

  - **Stored data type:** NA.

  - **Additional notes:** Display a clear message indicating that registration can only be completed online. Once connectivity is restored, allow the user to proceed with account creation by re-enabling the "Create Account" button.

## Scenario 3: Offline Access to Favorites List (Flutter)

  _Designed by: David Santiago Vargas Prada_

  - **ID:** 3
  
  - **Event description:** The user can access the favorites list at any time, regardless of the app's connection status. When offline, the favorites list is still displayed as it is stored locally. However, if the user attempts to view detailed information about an artwork or remove an item from the list, the interface will notify them that these actions cannot be performed without an internet connection.

  - **System response:** Display the favorites list using data and images stored locally. If the user tries to access detailed information about an artwork or delete an item from the list while offline, show a clear message indicating that an internet connection is required for these actions.

  - **Possible Anti-patterns:** #3 Non-Informative Message, #4 Lost Content,  #7 Unavailable functionality after connection recovery, #8 Unclear Behavior.

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** Local Database and File Storage.

  - **Stored data type:** Artwork details (titles, description, image) in the local database and artwork images as local files to ensure offline access to visuals.

  - **Additional notes:** This approach allows users to view their favorites list and artwork images offline, improving the user experience. The system will automatically notify the user if an internet connection is required for any additional actions like viewing details or deleting an item.

## Scenario 4: Offline Access to Museums List with Connectivity Monitoring (Flutter)

**Designed by:** Juan Camilo Neira Campos

**ID:** 4

**Event description:** The user opens the `MuseumsView` while offline. The list of museums does not load, and a message “No internet connection. Waiting for connection...” is displayed. When the internet connection is restored, the app fetches and displays the list of museums automatically, showing a green confirmation message, "Connection restored." If the connection is lost again while viewing the list, the user can still see the museums but cannot click on them.

**System response:** 
- **Without internet**: Display “No internet connection. Waiting for connection…” and disable interactions.
- **When connection is restored**:
  - Automatically fetch and display the list of museums.
  - Show a green message, "Connection restored."
  - Enable clicking on museums once data is loaded.
- **If connection is lost again** while data is displayed: Museums remain visible, but clicking is disabled.

**Possible Anti-patterns:** 
- #3 Non-Informative Message.
- #4 Lost Content.
- #7 Unavailable functionality after connection recovery.

**Caching and retrieving strategy:** Network Only.

**Storage type:** NA.

**Stored data type:** NA.

**Additional notes:** This setup dynamically manages the display and interactivity of the list based on connection status, enhancing the user experience with clear visual feedback and functionality control.

## Scenario 5: Offline Access to Artists List with Connectivity Monitoring (Flutter)

**Designed by:** Juan Camilo Neira Campos

**ID:** 5

**Event description:** The user opens the `ArtistsView` without an internet connection. A message displays “No internet connection. Waiting for connection…”. Upon reconnection, the app automatically fetches and displays the list of artists, enabling interactivity and showing a green message, "Connection restored." If the connection is lost again while viewing the list, artists remain visible, but clicking on any artist is disabled.

**System response:** 
- **Without internet**: Display “No internet connection. Waiting for connection…” and disable artist interactivity.
- **When connection is restored**:
  - Automatically fetch and display the list of artists.
  - Show a green message, "Connection restored."
  - Enable clicking on artist entries once data is loaded.
- **If connection is lost again** while viewing the list: Artists remain displayed, but clicking is disabled.

**Possible Anti-patterns:** 
- #3 Non-Informative Message.
- #4 Lost Content.
- #7 Unavailable functionality after connection recovery.

**Caching and retrieving strategy:** Network Only.

**Storage type:** NA.

**Stored data type:** NA.

**Additional notes:** This approach ensures that users receive dynamic feedback on connectivity status, allowing them to view available content and restoring interactivity seamlessly upon reconnection. The app remains intuitive by re-enabling functionality automatically when online.

## Scenario 6: Offline Access to Trending View with Connectivity Monitoring (Flutter)

**Designed by:** Juan Camilo Neira Campos

**ID:** 6

**Event description:** The user opens the `TrendingView` without an internet connection. The `Spotlight` section displays previously cached artworks from local storage (`Hive.box`), allowing users to see basic details even offline. However, clicking on an artwork is disabled until the connection is restored. The `Based on your favorites` section does not display any data and shows a message “No internet connection. Waiting for connection…”. Upon reconnection, the system automatically fetches updated recommendations and enables interactivity.

**System response:** 
- **Spotlight section**:
  - **Without internet**: Display cached artworks from local storage.
  - **When connection is restored**:
    - Fetch updated artworks and enable interaction.
    - Show a green message, "Connection restored."
  - **If connection is lost again**: Previously loaded artworks remain visible, but clicking on any artwork is disabled.
- **Based on your favorites section**:
  - **Without internet**: Display “No internet connection. Waiting for connection…” and disable interactions.
  - **When connection is restored**:
    - Automatically fetch recommendations based on user favorites.
    - Show a green message, "Connection restored."
    - Enable interaction once data is loaded.
  - **If connection is lost again**: Recommendations remain visible but interaction is disabled.

**Possible Anti-patterns:** 
- #3 Non-Informative Message.
- #4 Lost Content.
- #7 Unavailable functionality after connection recovery.

**Caching and retrieving strategy:**
- **Spotlight section**: Cache artwork data in local storage using `Hive.box` for offline access.
- **Based on your favorites section**: Network Only; requires internet for real-time recommendations.

**Storage type:** Local Database (Hive) for `Spotlight`; NA for `Based on your favorites`.

**Stored data type:** 
- **Spotlight section**: Artwork details (title, description, image) in local storage for offline access.
- **Based on your favorites section**: Data fetched in real-time from network.

**Additional notes:** This setup ensures the `Spotlight` section remains available offline, providing a consistent user experience. For the `Based on your favorites` section, clear messaging guides the user regarding the connectivity requirements for access. The system automatically updates both sections and re-enables interactivity when the connection is restored.

## Scenario 7: Offline Map Access Attempt (Flutter)

**Designed by:** Daniel Villar

**ID:** 7

**Event description:** The user opens the Map View to see their current location and nearby museums, but the request fails due to a lack of internet connectivity.

**System response:** 
Display an informative message indicating that an internet connection is required to load the map and nearby museums. The message should instruct the user to check their connection and retry once connectivity is restored. The map and museum data will remain hidden until a connection is detected.

**Possible Anti-patterns:** 
- #3 Non-Informative Message: Ensure the message clearly explains the need for internet connectivity to access map features.
- #7 Unavailable Functionality after Connection Recovery: Re-enable map loading and museum fetching as soon as connectivity is restored.


**Caching and retrieving strategy:** Network Only. No map or museum data is loaded without an active connection, and no cached data is displayed.

**Storage type:** NA

**Stored data type:** NA

**Additional notes:** A connectivity listener is in place to monitor when the connection is restored. Once detected, the map view automatically attempts to retrieve the user’s location and nearby museum data without requiring further user action



## Scenario 8: Offline Camera Access Attempt (Flutter)

**Designed by:** Daniel Villar

**ID:** 8

**Event description:** The camera view is disabled if there is no internet connection. If connectivity is absent, the camera does not activate, and a message appears indicating that an internet connection is required to scan QR codes.

**System response:** 
Display a connection error message and do not activate the camera to prevent unsuccessful QR readings without internet.

**Possible Anti-patterns:** 
- #3 Non-Informative Message: Alert the user with a clear message that the scanning feature requires an internet connection.
- #4 Lost Content: The scan attempt is omitted if there is no connection.
- #7 Unavailable Functionality after Connection Recovery: The system will automatically refresh the view when the connection is restored.
- #8 Unclear Behavior: Provide a clear message about the connection requirement.


**Caching and retrieving strategy:** Network Only.

**Storage type:** None for this view (no offline access for QR scanning).

**Stored data type:** None; only the camera and connection status message are displayed.

**Additional notes:** This approach ensures an error-free experience with no failed scan attempts, enhancing the user experience when offline.


## Scenario 9: Home Attempt to Access Search Bar (Flutter)

**Designed by:** Daniel Villar

**ID:** 9

**Event description:** When the user is on the home page and there's no internet connection, the search bar button is disabled, and a message appears notifying the user that there is no connection.

**System response:** 
The system detects the absence of an internet connection and automatically disables the search bar button. A pop-up is displayed when the user press the search bar button, informing the user that the connection is unavailable.

**Possible Anti-patterns:** 
- Error Obsession: Focusing too much on error handling without clear benefits to the user.
- Greedy Catching: Handling all network-related exceptions in a way that may create redundant checks, rather than allowing the app to manage network states naturally.
- Ignoring Feedback: If the message is too subtle, the user might not notice it and try to interact with the search button multiple times.

**Caching and retrieving strategy:** Network Only.

**Storage type:** None.

**Stored data type:** None.

**Additional notes:** This approach ensures that users are immediately aware of the connectivity issue, reducing frustration by clearly indicating why the search function is unavailable. This proactive handling of connectivity helps improve user experience by minimizing unproductive interactions.


## Scenario 10: Search Bar View Protected (Flutter)

**Designed by:** Daniel Villar

**ID:** 10

**Event description:** In the Search Bar view, a message appears notifying the user that an internet connection is required, and all functionalities in the view are disabled. If the connection is restored, all functionalities are re-enabled automatically.

**System response:** 
The system detects the lack of an internet connection, displays a message indicating that internet access is required, and disables all interactive elements on the page. Once the connection is re-established, the message disappears, and all functionalities are restored without needing further user interaction.

**Possible Anti-patterns:** 
- Greedy Catching: Overly broad handling of connection-related issues, which could prevent functionalities from being restored seamlessly.
- Error Obsession: Focusing excessively on notifying the user about the lack of connection might detract from the overall user experience if not handled subtly.
- Feedback Ignorance: If the reconnection message is not prominent enough, users might remain unaware that functionalities are restored.

**Caching and retrieving strategy:** Network Only.

**Storage type:** None for this view (no offline access for QR scanning).

**Stored data type:** None; only the camera and connection status message are displayed.

**Additional notes:** This approach provides a clear and immediate indication of connectivity requirements, minimizing user frustration. By restoring functionalities automatically when internet access is regained, the system maintains a seamless experience, allowing users to resume their tasks without manual intervention.

  _Designed by: Santiago Najar, Dionny Cardenas y Sebastian Guerrero

We collaboratively developed several strategies to enhance our project's functionality. Santiago Najar was responsible for creating the composables, which are crucial for building the user interface components of our application. Dionny took on the task of implementing a broadcaster. This component continuously monitors the internet connectivity status, providing real-time updates to the rest of the system. Meanwhile, Sebastian focused on developing a crucial function that checks whether the cellphone is connected to the internet. This function returns a boolean value, serving as a fundamental checkpoint for enabling or disabling certain features in the app depending on the availability of an internet connection. Together, these elements contribute significantly to the robustness and user experience of our application.

## Scenario 11: Offline LogIn Attempt (Kotlin)
  - **ID:** 11
  
  - **Event description:** The user is attempting to log in by entering their email and password, but the request fails due to a lack of internet connectivity.

  - **System response:** Disable the "Log In" view and display an informative message to the user indicating that an internet connection is required to log in. Prompt the user to check their connection and retry once connectivity is restored.

  - **Possible Anti-patterns:** #3 Non-Informative Message, #7 Unavailable functionality after connection recovery.

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** NA

  - **Stored data type:** NA

  - **Additional notes:** The system detects when the connection is restored and automatically re-enables it.

## Scenario 12: Offline Artist List (Kotlin)
  - **ID:** 12
  
  - **Event description:** The user is attempting to see the artist list.

  - **System response:** Disable the "Artist List" view and display an informative message to the user indicating that an internet connection is required. Prompt the user to check their connection and retry once connectivity is restored.

  - **Possible Anti-patterns:** #3 Non-Informative Message, #7 Unavailable functionality after connection recovery.

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** NA

  - **Stored data type:** NA

  - **Additional notes:** The system detects when the connection is restored and automatically re-enables it.

## Scenario 13: Offline Map Attempt (Kotlin)
  - **ID:** 13
  
  - **Event description:** The user is attempting to see the museums that are close, but the connection is unavailable.

  - **System response:** Disable the "Map" view and display an informative message to the user indicating that an internet connection is required. Prompt the user to check their connection and retry once connectivity is restored.

  - **Possible Anti-patterns:** #3 Non-Informative Message, #7 Unavailable functionality after connection recovery.

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** NA

  - **Stored data type:** NA

  - **Additional notes:** The system detects when the connection is restored and automatically re-enables it.

## Scenario 14: Offline Museums List Attempt (Kotlin)
  - **ID:** 14
  
  - **Event description:** The user is attempting to see the museums list but connectivity is lost.

  - **System response:** Disable the "Museums List" view and display an informative message to the user indicating that an internet connection is required. Prompt the user to check their connection and retry once connectivity is restored.

  - **Possible Anti-patterns:** #3 Non-Informative Message, #7 Unavailable functionality after connection recovery.

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** NA

  - **Stored data type:** NA

  - **Additional notes:** The system detects when the connection is restored and automatically re-enables it.


# Local Storage Strategies

## Flutter

We implemented a robust local storage strategy to enhance the offline experience, using **SharedPreferences**, **Hive**, and **local file storage** to manage essential data, images, and user preferences. This setup allows users to access critical features and content even without an internet connection.

### Key Components of Our Local Storage Strategy

1. **User Preferences with SharedPreferences**  
   We utilize **SharedPreferences** to store lightweight user data, such as the `userId`, which helps identify the current user. By saving this data locally, we eliminate the need for users to repeatedly log in, providing a faster and more seamless experience each time the app is opened.

2. **Artwork Data and Favorites with Hive**  
   - **Spotlight Artworks**: Using a dedicated **Hive box** (`spotlightArtworks`), we store a selection of spotlight artworks locally, allowing users to view spotlighted artwork even when offline in key views.
  
   - **Favorites**: The **favoritesArtworks** Hive box stores the user’s favorite artworks, enabling the app to display favorites offline. This approach enhances user engagement by keeping these personal selections accessible at any time.

3. **Metadata and Last Update Tracking with Hive**  
   The **metadata** Hive box stores important metadata, including the last refresh date of specific datasets. This allows the app to determine whether the locally stored data is still valid or needs refreshing upon reconnection, balancing data freshness with efficient storage use.

4. **Image Files with Local Storage**  
   To provide a complete offline experience, **images for spotlight artworks and favorites are stored as local files**. This setup enables the app to display artwork visuals without relying on remote sources, offering a quick and reliable display of artwork images even without internet connectivity.

### Benefits of Our Strategy

- **Enhanced User Convenience**: SharedPreferences stores user IDs for smoother logins and faster access to personalized features.
- **Reliable Offline Access**: By caching artwork data in Hive and storing images as local files, the app ensures that essential content and visuals are available offline, allowing users to interact with key content seamlessly.
- **Optimized Data Freshness and Consistency**: Metadata tracking enables efficient content updates, only refreshing data when necessary.

By combining **SharedPreferences** for user data, **Hive** for structured data storage, and **local file storage** for images, we create a user-friendly, resilient app that performs well both online and offline. This hybrid approach supports essential functionalities, allowing users to engage with the app's core features reliably and efficiently.



# Multi-threading Strategies

## Flutter

Our architecture in Flutter primarily relies on promises, implemented with asynchronous `Future` operations, to make various requests to the backend. However, since heavier tasks like downloading images locally can cause UI performance issues, we use an **isolate strategy** for these tasks. This approach ensures that the main UI thread is not blocked by tasks unrelated to immediate user interactions, thereby maintaining a smooth and responsive experience. By handling these heavier operations in isolates, we effectively separate intensive processes from the user interface, enhancing overall app performance.

### Local Image Downloads with Isolates

To manage local image downloads efficiently, we also leverage isolates for these processes. Since downloading images can be time-consuming, running it on a separate isolate prevents delays or interruptions in the user interface. By isolating this background task, we ensure it does not interfere with immediate user interactions, as the download process does not directly impact user input or feedback.

### Managed Future for Connectivity Notifications

In the QR scanning feature, we implemented a managed `Future` with a 3-second delay for the "no internet connection" message. Without this delay, the message would display repeatedly for each scan attempt, potentially disrupting the user experience. By using `Future.delayed(Duration(seconds: 3))`, we control the frequency of this notification, allowing it to reappear only after a 3-second interval if connectivity is still unavailable.

### Simple Asynchronous Operations with Future

For simpler asynchronous needs, such as checking initial connectivity status and listening for connectivity changes, we use a standard `Future`. For example, in the `_checkConnectivity` method, `Future` is used to await the result of the connectivity check before updating the UI. This straightforward approach enables seamless handling of network status changes without blocking other interactions, further enhancing app reliability.

### API Calls with Isolates

Additionally, an isolate is used to handle POST requests. This allows API calls to execute on a separate thread, preventing the user interface from freezing during slow network operations. By employing `compute` to invoke a method that performs the POST request, we ensure that the application remains responsive even during prolonged network wait times.


## Kotlin


We employed various multithreading methods in our application to improve performance and user experience by efficiently managing background tasks and UI updates.

### Scenario 1: MuseumDetail (Kotlin)
Design by Sebastian Guerrero

  - **ID:** 1

  - **Event Description:** The user requests details about an museums. The application needs to retrieve this data from external services while concurrently preparing the UI to display this information.

  - **System Response:** The system utilizes Kotlin's coroutines with dispatchers for input/output operations, allowing data retrieval on a secondary thread. Simultaneously, the UI is being prepared on the main thread. Once the data is available, it is seamlessly integrated into the UI.

  - **Benefits:** This approach enhances the user experience by loading data in the background, making the process seem instantaneous and smooth.

### Scenario 2: Recommendations (Kotlin)
Design by Dionny Cardenas

  - **ID:** 2

  - **Event Description:** The user seeks recommendations, which triggers the app to fetch data using a backend service. During this process, the UI for the recommendations list is also being prepared.

  - **System Response:** Dionny implemented an advanced multithreading approach using Kotlin's coroutines. By switching from LiveData to MutableLiveData, the application can now handle variable updates dynamically, essential for writing data within coroutines. This mutable nature is crucial as the data initially starts as null and is later fetched asynchronously using the .IO dispatcher. Once the data is retrieved, it is posted to the main thread by updating the MutableLiveData, ensuring the UI can reactively display the updated recommendations.

  - **Additional** Implementation Details: Dionny also incorporated the suspend keyword in our services, enhancing the efficiency of our coroutine execution by allowing them to pause and resume without blocking the main thread.

  - **Benefits:** The integration of MutableLiveData and the use of suspend functions in our services significantly improve the responsiveness and reliability of our application, ensuring data is handled efficiently in a multithreaded environment.

### Scenario 3: Artist View (Kotlin)
Design by Santiago Najar

  - **ID:** 3

  - **Event Description:** The user seeks artist detail, which triggers the app to fetch data using a backend service. During this process, the UI for the recommendations list is also being prepared.

  - **System Response:** The system utilizes Kotlin's coroutines with dispatchers for input/output operations, allowing data retrieval on a secondary thread. Simultaneously, the UI is being prepared on the main thread. Once the data is available, it is seamlessly integrated into the UI.


  - **Benefits:** This approach enhances the user experience by loading data in the background, making the process seem instantaneous and smooth.

# Caching Strategies 

## Flutter

To further enhance the performance and efficiency of our application, we implemented a caching strategy that reduces redundant network calls to our backend (Django). By caching certain types of data locally, we ensure that users experience faster load times and reduced data usage, especially for frequently accessed content.

There are some key components in our strategy:

1. **Cache Manager with DefaultCacheManager**  
   We use **DefaultCacheManager** from the `flutter_cache_manager` package to cache data for **artist**, **museum**, and **artwork** entities. By caching this data locally, we avoid making repeated requests to our Django backend for the same information, which optimizes app performance and improves the user experience.

   - **Artist Data**: When artist data is fetched from the backend, it is cached using `_cacheManager`, allowing the app to retrieve artist information quickly from the cache during subsequent visits instead of making new network requests.
   - **Museum Data**: Museum details are also stored in the cache, so users can browse museum information offline or with reduced load times when revisiting.
   - **Artwork Data**: Artwork details, including images and descriptions, are cached. This approach reduces the load on the backend and ensures that users can access artwork data without delay, even if they frequently revisit certain artworks.

2. **Reduced Backend Dependency**  
   With caching in place, our app does not need to call the Django backend every time for artist, museum, and artwork data. This significantly reduces network dependency, enabling faster data retrieval and a more responsive app experience, especially in scenarios where network conditions are unreliable.

3. **Efficient Data Management and Offline Access**  
   Cached data allows users to continue accessing previously loaded content offline or in low-connectivity situations. By retaining information on artists, museums, and artworks locally, we provide continuity of experience for users, enabling them to explore core features without constantly requiring internet access.

There are some benefits in our strategy:
- **Improved Load Times**: By retrieving data from the cache, users experience faster load times, especially when revisiting frequently accessed content.
- **Reduced Network Load**: The app reduces the number of requests sent to the backend, decreasing network usage and improving performance in both the app and server.
- **Seamless Offline Experience**: Cached data provides an offline fallback, allowing users to continue browsing stored content even when connectivity is limited or unavailable.

By leveraging **DefaultCacheManager** for caching artist, museum, and artwork data, we optimize our app’s performance, reduce redundant network calls, and create a more consistent experience for users. This caching approach ensures that the app remains responsive and user-friendly while minimizing dependency on constant connectivity.

## Kotlin


## Scenario 1: Images (Kotlin)
Design by Dionny Cardenas, Santiago Najar y Sebastian Guerrero

  - **ID:** 1

  - **Event Description:** As users navigate through the app or search within it, they encounter various sections where images are displayed. Managing these images efficiently is crucial for performance.

  - **System Response:** Se utilizó coil para manejar TODAS las fotos que se obtienen en la aplicación en todas
las screen. Se utilizó RememberAsync que guarda las fotos en caché durante la sesión.

  - **Additional** The team implemented Coil, a Kotlin-based image loading library, to handle image retrieval and caching across all screens of the application. To optimize memory usage and speed up image display, RememberAsync is used to cache the images during the session. This function memorizes the images once loaded, preventing repeated downloads and reducing latency.


  - **Benefits:** The primary benefit of using Coil combined with RememberAsync is significantly faster navigation and improved app responsiveness. Users experience quicker load times for images, smoother transitions between screens, and reduced data usage, which is particularly beneficial for those on limited data plans or slower network connections. This caching strategy enhances the overall user experience by providing a seamless visual experience without delays in image loading.

## Scenario 2: Details (Kotlin)
Design by Dionny Cardenas, Santiago Najar y Sebastian Guerrero

  - **ID:** 2

  - **Event Description:** To enhance user experience and decrease loading times, the app implements caching strategies for detail views of artists, artworks, and museums. When a user revisits a detail page they have previously accessed, the app retrieves the information from cache.

  - **System Response:** Upon the user’s first visit to a detail page, the app triggers an API call to fetch the required information. For any subsequent visits to the same detail page, the app retrieves the data from a cache maintained during the session. This prevents unnecessary network calls and leverages locally stored data to deliver content quickly.

  - **Additional** The caching mechanism is supported by a session-based strategy where data is stored in memory. This temporary cache holds detail information that users access during their session, ensuring that returning to a previously visited detail page does not require a repeat of the initial data retrieval process. The cache is structured to recognize user requests for the same content within a session and serves data directly from memory.


  - **Benefits:** The primary advantage of implementing this caching approach is significantly improved loading times for returning to detail pages. This results in a smoother, more efficient navigation experience for the user, reduces server load, and minimizes data usage, which is particularly advantageous for users with limited bandwidth. Additionally, this strategy conserves resources on the device and enhances the overall performance of the app.


# Ethics Video

_Video source: https://youtu.be/44lG-VvjDrs

[![Video Thumbnail](https://img.youtube.com/vi/44lG-VvjDrs/1.jpg)](https://youtu.be/44lG-VvjDrs)



# Sprint 3 Contributions

## Flutter

### Daniel Villar González
- BQ type 4
- Map, QR, Home and Search Bar connectivity scenarios 
- Multithreading: future, managed future and isolate
- Fix some bugs
- Future delayed for some labels
- Local storage
- Cache
- Wiki

### Santiago Vargas
- Search Bar widget
- Museum view
- Local Storage Hive for Favorites view
- Login, Sign Up and Favorites Eventual connectivity scenarios 
- Multithreading promises and isolate
- Fix some bugs
- Cache
- Connectivity Cubit
- Business Question 3.4

### Juan Camilo Neira
- Fix bugs
- Museums view
- Artists view
- Spotlight feature in trending view 
- Cache for artwork, artist and museum
- Local storage for spotlight artwork
- Eventual connectivity scenarios
- Fix mistakes from sprint 2
- Business question 4.2
- Optimize code

## Kotlin
### Santiago Najar
- Block views with compose
- Develope cache strategies with images
- Multithreading with IO artistviewmodel
- Fix maps bugs
- Business question 1.1

### Dionny Cardenas
- Implement brodcast service
- Develope cache strategies with images
- Develope cache strategies with Map
- Multithreading with IO recommendations
- Fix Bugs
- Fix architecture
- Business question 5.2
- Video edit
- Wiki Usage

### Sebastian Guerrero
- Implement network function
- Develope cache strategies with images
- Develope cache strategies with Map
- Multithreading with IO 
- Fix bugs Login
- Fix architecture
- Local Storage with Room
- Local Storage with shared preferences
- Wiki Usage
- Business question 1.2

