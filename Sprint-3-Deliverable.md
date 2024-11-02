# Table of Contents

- [List of Implemented Features](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-3-Deliverable#list-of-implemented-features)
- [List of Implemented Business Questions](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-3-Deliverable#list-of-implemented-business-questions)
- [Eventual Connectivity Stategies](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-3-Deliverable#eventual-connectivity-stategies)
- [Local Storage Strategies](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-3-Deliverable#local-storage-strategies)
- [Multi-threading Strategies](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-3-Deliverable#multi-threading-strategies)
- [Caching Strategies](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-3-Deliverable#caching-strategies)


# List of Implemented Features

# List of Implemented Business Questions

## Type 3
_Implemented by Santiago Vargas_

Question: How are searches distributed among museums, artists, and artworks within the main menu search bar?

Context: This question aims to assess the effectiveness and impact of the main menu search bar feature by analyzing how searches are divided among museums, artists, and artworks. Understanding this distribution provides valuable insight into whether the search bar is fulfilling user needs or if adjustments are necessary to enhance its relevance and accessibility. The findings will support decisions on potential updates or improvements to the search functionality, ensuring it aligns with user expectations and improves the overall user experience.


## Type 4
_Implemented by Daniel Villar_

Question: What are the most visited museums in the last month?

Context: Currently, this question is classified as Type 4 because the insights generated can support broader decision-making and cultural planning. For example, by analyzing which museums receive the most visitors, local authorities and cultural organizations can use this data to promote less-visited museums, helping balance visitor distribution and ensuring all cultural sites receive adequate attention. Additionally, recognizing the most successful museums enables continued support for these institutions, potentially using them as models to improve other sites. At present, to determine whether a person has visited a museum, we rely on their capturing an artwork within the museum; this serves as an indicator that they were onsite, as we currently have no other way to confirm a visitor's presence. While it remains a Type 4 question for now, future functionality could make it Type 2 as well. With the addition of personalized recommendations and trending exhibits based on museum visits, users would directly benefit by discovering popular and noteworthy locations, ultimately enhancing their in-app experience through customized content and suggestions.
 
![image](https://github.com/user-attachments/assets/40adda42-d08c-473f-9572-8c734bb44f25)

### 4.2
_Implemented by Juan Camilo Neira Campos_

**Question:** Which artworks have seen the highest increase in visitor engagement after being promoted through the app in the last month?

**Context:** This question helps museum administrators understand the impact of the app's promotional features. By analyzing which artworks have seen significant increases in engagement (e.g., visits, likes, comments) after being featured or promoted through the app, museums can identify successful promotional strategies. This data can inform future marketing efforts, helping museums to boost visitor numbers to specific exhibits and maximize the impact of their promotional activities.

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

# Local Storage Strategies

## Flutter

In our application, implementing local storage strategies is essential for enhancing offline functionality and providing a seamless user experience, even in the absence of an internet connection. Here’s a detailed breakdown of our local storage implementation:

- **Objective**: The primary goal of our local storage strategy is to ensure uninterrupted access to critical features and data, even when users are offline. This includes maintaining access to user-related information, favorite artworks, and visual assets in protected views.

### Advantages:

1. **Enhanced Offline Access**: By utilizing a local database in **Hive**, we handle scenarios of no connectivity effectively, allowing users to access essential data without internet connection. This ensures smoother interactions across the app, even in offline conditions.

2. **User Convenience**: Through **DataPreferences**, we store key user-related information, such as login details, to prevent the need for repeated logins every time the app is opened. This provides a more convenient and faster access experience for users.

3. **Local Image Management**: Storing artwork images locally allows users to view their favorite artworks and related visuals within protected views, even when offline. This approach enhances the user experience by ensuring access to visual content without reliance on constant connectivity.


This local storage approach significantly enhances the app’s usability and reliability, allowing users to navigate and enjoy the app’s core features regardless of network availability.



# Multi-threading Strategies

## Flutter

Our architecture in Flutter primarily relies on promises, implemented with asynchronous `Future` operations, to make various requests to the backend. However, since heavier tasks like downloading images locally can cause UI performance issues, we use an **isolate strategy** for these tasks. This approach ensures that the main UI thread is not blocked by tasks unrelated to immediate user interactions, thereby maintaining a smooth and responsive experience. By handling these heavier operations in isolates, we effectively separate intensive processes from the user interface, enhancing overall app performance.



# Caching Strategies 