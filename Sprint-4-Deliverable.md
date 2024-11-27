# Table of Contents

# Value Proposition for ArtLens

## Addressing the Problem
ArtLens transforms the traditional museum experience by addressing the challenges of limited engagement, lack of personalization, and accessibility barriers. Visitors often struggle to connect deeply with artworks due to the passive nature of traditional museum visits. This issue is even more significant for individuals with visual impairments or auditory learning preferences. ArtLens solves these problems by making art more interactive, inclusive, and engaging for all audiences.

## ArtLens Features
ArtLens offers the following features to create a comprehensive and innovative user experience:

- **QR Code Scanning**: Instant access to detailed information about artworks by scanning QR codes.
- **Interactive Forums**: A discussion forum for each artwork, allowing users to share opinions and engage with a community of art enthusiasts.
- **Museum Map**: A map feature to discover nearby museums and their exhibitions.
- **Favorites**: The ability for users to save favorite artworks for easy access.
- **Text-to-Speech (TTS)**: Audio descriptions of artworks to improve accessibility for users with visual impairments.
- **Recommendation System**: Personalized suggestions based on users’ saved favorites, encouraging deeper engagement with art.
- **Comprehensive Search Bar**: Easily find artworks, artists, or museums by name.
- **Artist and Museum Pages**: Detailed information about artists and museums, including their most prominent works.

## Insights from Business Questions
Through ArtLens, we gather and analyze key data to answer important business questions, such as:

1. **User Preferences**: Identifying the most liked artworks, helping museums understand audience interests.
2. **Museum Popularity**: Determining which museums attract the most visitors, providing valuable insights for planning and promotions.
3. **Feature Impact**: Analyzing which features (e.g., QR scanning, forums, recommendations) drive the most engagement, guiding future enhancements.

These insights enable ArtLens to offer actionable data for museums, municipalities, and cultural organizations. For example:
- Museums  can create targeted merchandise for popular artworks based on user preferences.
- Cities can prioritize promotional campaigns or investment plans for the most visited museums, fostering cultural engagement.

## Revenue Model
ArtLens generates revenue through a combination of strategies designed to sustain and scale its operations:

1. **Freemium Model with In-App Purchases**: 
   - Essential features are free (e.g., QR code scanning, audio guides).
   - Premium features, such as personalized recommendations, offline access, and exclusive virtual tours, are available via a subscription or one-time purchase.
   - Users can pay to remove ads for an uninterrupted experience.

2. **Partnerships and Sponsorships**:
   - Collaborations with museums to offer exclusive content or feature their collections prominently.
   - Providing analytics and insights to museums for a fee, helping them improve engagement strategies.
   - Sponsored interactive experiences or branded virtual exhibitions.

3. **In-App Advertisements**:
   - Relevant and non-intrusive ads (e.g., art supplies, museum events) are displayed.
   - Users can opt to remove ads by upgrading to the premium version.

## ArtLens Value Proposition
ArtLens enhances the traditional museum experience by combining accessibility, personalization, and interactivity:

- **For Users**: ArtLens enables visitors to experience art on their terms—whether through reading, listening, or exploring personalized recommendations. The app fosters inclusivity, making art more accessible for diverse audiences, including individuals with visual impairments.
  
- **For Museums**: ArtLens provides museums with valuable visitor insights, helping them adapt to audience preferences and improve engagement. Additionally, ArtLens creates new revenue streams for museums through data-driven merchandise, targeted promotions, and premium features.

By bridging the gap between traditional museum experiences and modern technology, ArtLens redefines how people interact with art, creating meaningful and lasting connections for audiences and institutions alike.

# Profiling Scenarios (Flutter)
## Scenario 1- Create and account 
We selected the "Create an Account" scenario as a critical profiling scenario because it is a mandatory step for all users to access the app. Optimizing this flow ensures a smooth user experience from the start. Additionally, it allows us to analyze and improve key aspects such as GPU rendering, overdrawing, and memory management to ensure the process is efficient and performs well across all devices.
### Overdrawing Analysis

https://github.com/user-attachments/assets/b74bf91e-ab02-4252-97a5-2cad82f917bc



### GPU Rendering Analysis (before Micro-Optimization)
https://youtu.be/HnlOhmpBDow
### GPU Memory Management Analysis (before Micro-Optimization)

### Micro-Optimizations Applied
To improve the maintainability and performance of the codebase, the following micro-optimizations were applied:

1. **Removal of Unused Imports**: 
   - Removed unnecessary imports from `view_model/facade.dart`, including:
     - `import 'package:bloc/bloc.dart';`
     - `import '../entities/comment.dart';`
     - `import '../model/comments_service.dart';`

2. **Cleanup of Redundant Comments**:
   - Eliminated unnecessary comments that do not add value or clarity to the code, such as:
     - `//This is creating all cubits at once. This could have an impact in memory consumption when starting the app` (from `view_model/facade.dart`).

These optimizations streamline the codebase, making it cleaner and easier to maintain while ensuring only relevant and necessary elements are included. 
### GPU Rendering Analysis (after Micro-Optimization)

### GPU Memory Management Analysis (after Micro-Optimization)
## Scenario 2: Access the Favorites View and See the Details of One Artwork
We selected this scenario to evaluate how the app performs when transitioning between views and rendering dynamic content. Accessing the Favorites View and viewing the details of an artwork involves loading images and other detailed data, which allows us to analyze how the app handles view changes and the rendering of visual elements. Profiling this scenario helps ensure smooth navigation and efficient image handling for an optimal user experience.
### Overdrawing Analysis

https://github.com/user-attachments/assets/15fb6027-68af-493a-aee8-4559c383c5de

### GPU Rendering Analysis (before Micro-Optimization)
https://youtu.be/T0sP9aLQIfU
### GPU Memory Management Analysis (before Micro-Optimization)
### Micro-Optimizations Applied

The same micro-optimizations applied in **Scenario 1** were also implemented here because they were performed in shared code blocks, such as the facade, which impact all views of the app. These optimizations ensure consistent performance improvements across different features and functionalities, contributing to an efficient and responsive application overall.
### GPU Rendering Analysis (after Micro-Optimization)

### GPU Memory Management Analysis (after Micro-Optimization)

## Scenario 3: Access to the Map View
We selected this scenario to evaluate how the app performs when accessing external services, such as the Google Maps API, to render the map. This scenario helps us analyze the app's behavior in terms of data retrieval, rendering efficiency, and overall responsiveness when interacting with third-party services. Profiling this ensures a smooth and reliable user experience when using the map feature.
### Overdrawing Analysis

https://github.com/user-attachments/assets/9eb9c8d2-8f22-4f2c-bb8a-931ef7386987

### GPU Rendering Analysis (before Micro-Optimization)
https://youtu.be/T0sP9aLQIfU
### GPU Memory Management Analysis (before Micro-Optimization)
### Micro-Optimizations Applied

The same micro-optimizations applied in **Scenario 1** were also implemented here because they were performed in shared code blocks, such as the facade, which impact all views of the app. These optimizations ensure consistent performance improvements across different features and functionalities, contributing to an efficient and responsive application overall.
### GPU Rendering Analysis (after Micro-Optimization)

### GPU Memory Management Analysis (after Micro-Optimization)