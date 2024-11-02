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

## Scenario 3: Offline Access to Favorites List

  _Designed by: David Santiago Vargas Prada_

  - **ID:** 3
  
  - **Event description:** The user can access the favorites list at any time, regardless of the app's connection status. When offline, the favorites list is still displayed as it is stored locally. However, if the user attempts to view detailed information about an artwork or remove an item from the list, the interface will notify them that these actions cannot be performed without an internet connection.

  - **System response:** Display the favorites list using data and images stored locally. If the user tries to access detailed information about an artwork or delete an item from the list while offline, show a clear message indicating that an internet connection is required for these actions.

  - **Possible Anti-patterns:** #3 Non-Informative Message, #4 Lost Content,  #7 Unavailable functionality after connection recovery, #8 Unclear Behavior.

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** Local Database and File Storage.

  - **Stored data type:** Artwork details (titles, description, image) in the local database and artwork images as local files to ensure offline access to visuals.

  - **Additional notes:** This approach allows users to view their favorites list and artwork images offline, improving the user experience. The system will automatically notify the user if an internet connection is required for any additional actions like viewing details or deleting an item.



# Local Storage Strategies


# Multi-threading Strategies


# Caching Strategies 