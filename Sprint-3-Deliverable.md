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


# Local Storage Strategies


# Multi-threading Strategies


# Caching Strategies 