# Table of Contents
- [Value Proposition for ArtLens](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#value-proposition-for-artLens)
   - [Addressing the Problem](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#addressing-the-problem)
   - [ArtLens Features](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#artLens-features)
   - [Insights from Business Questions](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#insights-from-business-questions)
   - [Revenue Model](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#revenue-model)
   - [ArtLens Value Proposition](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#artLens-value-proposition)
- [Profiling Scenarios (Flutter)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#profiling-scenarios-flutter)
   - [Scenario 1- Create an account](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#scenario-1--create-an-account)
      - [Overdrawing Analysis](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#overdrawing-analysis)
      - [GPU Rendering Analysis (before Micro-Optimization)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#gpu-rendering-analysis-before-micro-optimization)
      - [Memory Management Analysis (before Micro-Optimization)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#memory-management-analysis-before-micro-optimization)
      - [Micro-Optimizations Applied](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#micro-optimizations-applied)
      - [GPU Rendering Analysis (after Micro-Optimization)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#gpu-rendering-analysis-after-micro-optimization)
      - [Memory Management Analysis (after Micro-Optimization)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#memory-management-analysis-after-micro-optimization)
   - [Scenario 2: Access the Favorites View and See the Details of One Artwork](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#scenario-2-access-the-favorites-view-and-see-the-details-of-one-artwork)
      - [Overdrawing Analysis](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#overdrawing-analysis-1)
      - [GPU Rendering Analysis (before Micro-Optimization)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#gpu-rendering-analysis-before-micro-optimization-1)
      - [Memory Management Analysis (before Micro-Optimization)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#memory-management-analysis-before-micro-optimization-1)
      - [Micro-Optimizations Applied](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#micro-optimizations-applied-1)
      - [GPU Rendering Analysis (after Micro-Optimization)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#gpu-rendering-analysis-after-micro-optimization-1)
      - [Memory Management Analysis (after Micro-Optimization)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#memory-management-analysis-after-micro-optimization-1)
   - [Scenario 3: Access to the Map View](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#scenario-3-access-to-the-map-view)
      - [Overdrawing Analysis](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#overdrawing-analysis-2)
      - [GPU Rendering Analysis (before Micro-Optimization)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#gpu-rendering-analysis-before-micro-optimization-2)
      - [Memory Management Analysis (before Micro-Optimization)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#memory-management-analysis-before-micro-optimization-2)
      - [Micro-Optimizations Applied](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#micro-optimizations-applied-2)
      - [GPU Rendering Analysis (after Micro-Optimization)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#gpu-rendering-analysis-after-micro-optimization-2)
      - [Memory Management Analysis (after Micro-Optimization)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#memory-management-analysis-after-micro-optimization-2)

- [Profiling Scenarios (Kotlin)](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#profiling-scenarios-kotlin)
    - [Scenario 1 - Opening the app main menu](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#scenario-1--opening-the-app-main-menu)
    - [Scenario 2 - Artworks](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#scenario-2---artworks)
    - [Scenario 3 - Artwork detail](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#Scenario-3-ArtWork-Detail)
- Implemented Features
    - [Implemented Features Sprint 2](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#implemented-features-in-sprint-2)
    - [Implemented Features Sprint 3](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#implemented-features-in-sprint-3)
    - [Implemented Features Sprint 4](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#implemented-features-in-sprint-4)
- Implemented BQ
    - [BQ Sprint 2](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#implemented-bq-sprint-2)
    - [BQ Sprint 3](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#implemented-bq-sprint-3)
    - [BQ Sprint 4](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#implemented-bq-sprint-4)
- [Eventual Connectivity Strategies](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#eventual-connectivity-strategies)
- [Local Storage Strategies](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#local-storage-strategies)
- [Multi-threading Strategies](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#multi-threading-strategies)
- [Caching Strategies](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#caching-strategies) 
- [Sprint 4 Contributions](https://github.com/ISIS3510-202420-G33/wiki/wiki/Sprint-4-Deliverable#sprint-4-contributions) 

 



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
## Scenario 1- Create an account 
We selected the "Create an Account" scenario as a critical profiling scenario because it is a mandatory step for all users to access the app. Optimizing this flow ensures a smooth user experience from the start. Additionally, it allows us to analyze and improve key aspects such as GPU rendering, overdrawing, and memory management to ensure the process is efficient and performs well across all devices.
### Overdrawing Analysis

https://github.com/user-attachments/assets/b74bf91e-ab02-4252-97a5-2cad82f917bc

During the overdrawing analysis for the "Create an Account" scenario, all elements are consistently rendered in blue, indicating minimal overdraw and highly efficient rendering. The only exception is the on-screen keyboard, which appears green. However, this is the default behavior of the device’s keyboard and is unrelated to the app itself. This demonstrates that the app’s interface is well-optimized for this scenario.

### GPU Rendering Analysis (before Micro-Optimization)
The following analysis evaluates the **Create and account** in the app, focusing on performance bottlenecks during various steps. This analysis uses the Flutter DevTools profiling tool in the **Performance** section. Below is the accompanying video.

**LINK:** https://youtu.be/HnlOhmpBDow


#### 1. Access the User Creation View
**Observation:**
Upon accessing the user creation view, there is a noticeable delay in the frame rendering. The frames are significantly delayed during the initial load of the view, especially when switching between fields like from "User" to "Email".

**Performance Issue:**
- The initial rendering of the user creation view and transitions between fields causes high GPU usage and slow frame rendering.
- The UI thread struggles with handling the transitions, particularly when moving between input fields.

**Recommendation:**
- **Optimize Transitions:** Simplify the transition between fields and reduce UI complexity during field changes.
- **Lazy Loading:** Consider lazy loading non-essential UI elements to avoid overloading the GPU during transitions.

---

#### 2. Field Change (User to Email)
**Observation:**
Every time the user switches between input fields (e.g., from "Username" to "Email"), there is a noticeable frame drop. The UI thread appears to experience delays when moving focus from one field to the next.

**Performance Issue:**
- Field changes trigger unnecessary re-rendering and updates to the UI, leading to a spike in GPU usage and dropped frames.

**Recommendation:**
- **Reduce Repaints:** Implement a more efficient state management approach that minimizes unnecessary UI updates when switching fields.
- **Field Transition Optimization:** Consider using `TextFormField` with a minimal number of updates or caching the field widgets to avoid repetitive renders.

---

#### 3. Keyboard Dismissal
**Observation:**
When dismissing the keyboard after entering user details, there is a noticeable delay in frame rendering. The UI thread experiences a significant spike in GPU usage during this operation.

**Performance Issue:**
- The keyboard dismissal triggers a large number of UI updates and can lead to inefficient GPU rendering.

**Recommendation:**
- **Keyboard Dismissal Optimization:** Optimize the keyboard dismissal process by minimizing UI rebuilds after closing the keyboard. Use widgets like `AnimatedOpacity` to ensure smooth transitions without overloading the GPU.

---

#### 4. User Creation and Navigation Back to Home
**Observation:**
After the user creation is completed and the user navigates back to the home view, the transition is accompanied by significant frame drops. The delay in rendering becomes apparent during the redirection from the user creation view back to the home screen.

**Performance Issue:**
- The transition back to the home view involves a high GPU load, and the frames are delayed, resulting in a suboptimal user experience.
- The transition process may be exacerbated by unoptimized animations or background tasks running when the user navigates back.

**Recommendation:**
- **Simplify Animations:** Simplify or delay animations during the navigation back to the home view to reduce GPU load.
- **Preload Home View Components:** Preload the essential components of the home view in the background to ensure a smoother transition after user creation.

---

#### Overall Observations and Key Issues

The **GPU rendering analysis** revealed the following bottlenecks:
1. **Field Transition Delays:** Switching between input fields introduces GPU spikes due to inefficient rendering processes.
2. **Keyboard Dismissal:** Dismissing the keyboard results in frame drops because of excessive UI updates.
3. **Navigation to Home:** Transitioning back to the home screen after user creation causes significant frame delays.

---
### Memory Management Analysis (before Micro-Optimization)
The following analysis evaluates the **Create and account** in the app. This analysis uses the Flutter DevTools profiling tool in the **Performance** section. Below is the accompanying video.

**LINK:** https://youtu.be/Nq0DuL0ebPQ?si=vQRxhm5KUsoXK7di

The app demonstrates efficient memory management practices, as evidenced by the Memory Profiler data. Object allocation is lightweight, with classes like Color occupying minimal memory while maintaining functionality. Regular garbage collection (GC) events indicate that unused objects are being promptly cleaned up, preventing memory bloat or unnecessary retention of data. Objects are only created when necessary and disposed of appropriately when no longer needed. Overall, the app's memory allocation pattern, regular GC events, and efficient use of scoped objects suggest a robust memory management strategy with no apparent memory leaks or inefficiencies.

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


3. **Use of final for Efficiency** (The following are from `view/map_view.dart`)
  - Original Code
```dart
Location _locationController = Location();
final Completer<GoogleMapController> _mapController = Completer<GoogleMapController>();
```
   - Optimized Code
```dart
final Location _locationController = Location();
final Completer<GoogleMapController> _mapController = Completer<GoogleMapController>();
```
   - Explanation
     - Marking variables as final ensures they are immutable, enhancing readability and enabling compiler optimizations.

4. **Improved Connectivity Handling**
  - Original Code
```dart
final connectivityResult = await Connectivity().checkConnectivity();
isOnline = connectivityResult[0] != ConnectivityResult.none;
if (isOnline) {
  isFetched = true;
  getLocationUpdates();
} else {
  if (isFetched) {
    setState(() {
      isOnline;
    });
  } else {
    getLocationUpdates();
  }
}
```
   - Optimized Code
```dart
final connectivityResult = await Connectivity().checkConnectivity();
final isConnected = connectivityResult != ConnectivityResult.none;

setState(() {
  isOnline = isConnected;
});

if (isOnline && !isFetched) {
  isFetched = true;
  await getLocationUpdates();
}
```
   - Explanation
     - Simplified logic for better clarity and reduced redundant checks.
     - setState is only used when UI updates are needed.

5. **Parallel Async Execution with Future.wait**
  - Original Code
```dart
if (_currentP != null) {
  _cameraToPosition(_currentP!);
  fetchMuseums(_currentP!.latitude, _currentP!.longitude);
}
```
   - Optimized Code
```dart
if (_currentP != null) {
  await Future.wait([
    _cameraToPosition(_currentP!),
    fetchMuseums(_currentP!.latitude, _currentP!.longitude),
  ]);
}
```
   - Explanation
     - Future.wait allows multiple asynchronous tasks to run in parallel, improving performance by avoiding sequential waits.
6. **Better Readability with Local Variables**
  - Original Code
```dart
if (currentLocation.latitude != null && currentLocation.longitude != null) {
  setState(() {
    _currentP = LatLng(currentLocation.latitude!, currentLocation.longitude!);
    _cameraToPosition(_currentP!);
    fetchMuseums(currentLocation.latitude!, currentLocation.longitude!);
  });
}
```
   - Optimized Code
```dart
final latitude = currentLocation.latitude;
final longitude = currentLocation.longitude;
if (latitude != null && longitude != null) {
  final newPosition = LatLng(latitude, longitude);

  setState(() {
    _currentP = newPosition;
  });

  await Future.wait([
    _cameraToPosition(newPosition),
    fetchMuseums(latitude, longitude),
  ]);
}
```
   - Explanation
     - Introduced local variables (latitude and longitude) to enhance readability.
Only valid coordinates trigger downstream logic.
7. **Avoiding Redundant Object Creation**
  - Original Code
```dart
setState(() {
  _museumMarkers = museums.map((museum) {
    return Marker(
      markerId: MarkerId(museum.id.toString()),
      position: LatLng(double.parse(museum.latitude), double.parse(museum.longitude)),
      infoWindow: InfoWindow(title: museum.name),
    );
  }).toSet();
});
```
   - Optimized Code
```dart
final markers = museums.map((museum) => Marker(
  markerId: MarkerId(museum.id),
  position: LatLng(double.parse(museum.latitude), double.parse(museum.longitude)),
  infoWindow: InfoWindow(title: museum.name),
)).toSet();

setState(() {
  _museumMarkers = markers;
});
```
  - Explanation
    - Moved marker creation outside setState to avoid unnecessary computation during UI updates, improving performance and UI responsiveness.
8. **Simplified Circle Constructor**
  - Original Code
```dart
circles: _currentP != null
    ? {
        Circle(
          circleId: CircleId("_currentLocationCircle"),
          center: _currentP!,
          radius: 50,
          fillColor: Colors.blue.withOpacity(0.5),
          strokeColor: Colors.blue,
          strokeWidth: 2,
        ),
      }
    : {},
```
   - Optimized Code
```dart
circles: _currentP == null
    ? {}
    : {
        Circle(
          circleId: const CircleId("_currentLocationCircle"),
          center: _currentP!,
          radius: 50,
          fillColor: Colors.blue.withOpacity(0.5),
          strokeColor: Colors.blue,
          strokeWidth: 2,
        ),
      },
```
   - Explanation
     - Reversed the ternary condition for better clarity.
     - Added const to CircleId to enable compile-time optimizations.
9. **Improved Bottom Navigation Handling**
  - Original Code
```dart
void _onItemTapped(int index) {
  setState(() {
    _selectedIndex = index;
  });
  if (index == 0) {
    Navigator.pushNamedAndRemoveUntil(context, Routes.home, (route) => false);
  } else if (index == 1) {
    Navigator.pushNamed(context, Routes.camera);
  }
}
```
  - Optimized Code
```dart
void _onItemTapped(int index) {
  if (_selectedIndex == index) return;

  setState(() {
    _selectedIndex = index;
  });

  final route = index == 0 ? Routes.home : Routes.camera;
  Navigator.pushNamedAndRemoveUntil(context, route, (route) => false);
}
```
   - Explanation
     - Avoided unnecessary setState when the selected index hasn’t changed.
     - Centralized route selection for easier maintenance.
10. **Error Handling in fetchMuseums**
   - Original Code
```dart
final museums = await widget.appFacade.fetchMuseums(latActual, longActual);
setState(() {
  _museumMarkers = museums.map((museum) {
    return Marker(
      markerId: MarkerId(museum.id.toString()),
      position: LatLng(double.parse(museum.latitude), double.parse(museum.longitude)),
      infoWindow: InfoWindow(title: museum.name),
    );
  }).toSet();
});
```
   - Optimized Code
```dart
try {
  final museums = await widget.appFacade.fetchMuseums(latActual, longActual);
  final markers = museums.map((museum) => Marker(
    markerId: MarkerId(museum.id),
    position: LatLng(double.parse(museum.latitude), double.parse(museum.longitude)),
    infoWindow: InfoWindow(title: museum.name),
  )).toSet();

  if (mounted) {
    setState(() {
      _museumMarkers = markers;
    });
  }
} catch (e) {
  debugPrint('Error fetching museums: $e');
}
```
   - Explanation
     - Added try-catch for error handling to prevent crashes during API calls.
     - Verified mounted before calling setState to avoid UI updates when the widget is no longer active. 

These optimizations streamline the codebase, improving performance, readability, and maintainability while making it cleaner and easier to maintain. They ensure the Facade and the MapView classes are more robust, error-resistant, and only includes relevant and necessary elements.

### GPU Rendering Analysis (after Micro-Optimization)
Below is the accompanying video.

**LINK:** https://youtu.be/hQ7XGzt0ctY
Although the facade optimizations affect all views and functionalities, the changes are not noticeable in the Signup view. To further enhance GPU performance, consider these architectural adjustments:

Lazy Loading: Load the signup form in sections, only displaying what’s necessary at each step, reducing GPU load.

Asynchronous Validation: Move validations (e.g., email checks) to background tasks to prevent UI blocking and enhance performance.

GPU-Accelerated Animations: Use AnimatedBuilder or CustomPainter for smooth animations, optimizing GPU usage.

These optimizations would streamline the Signup view, improving performance while maintaining a smooth user experience.

### Memory Management Analysis (after Micro-Optimization)
Below is the accompanying video.

**LINK:** https://youtu.be/dzfvwWiJZgE?si=W04SiOXGpvkA_Huo

After implementing micro-optimizations in the application, the Memory Profiler reveals noticeable improvements in memory usage. The chart indicates a more consistent and stable memory allocation pattern, with fewer fluctuations compared to the previous state. Garbage collection (GC) events occur regularly, suggesting that unused objects are being effectively disposed of, keeping memory usage well-managed.

## Scenario 2: Access the Favorites View and See the Details of One Artwork
We selected this scenario to evaluate how the app performs when transitioning between views and rendering dynamic content. Accessing the Favorites View and viewing the details of an artwork involves loading images and other detailed data, which allows us to analyze how the app handles view changes and the rendering of visual elements. Profiling this scenario helps ensure smooth navigation and efficient image handling for an optimal user experience.
### Overdrawing Analysis

https://github.com/user-attachments/assets/15fb6027-68af-493a-aee8-4559c383c5de

In this scenario, overdrawing analysis shows that all views are rendered in blue, including during transitions between views and when loading images of artworks. This confirms that the app handles view changes and image rendering efficiently, maintaining a high level of performance without introducing unnecessary rendering layers.

### GPU Rendering Analysis (before Micro-Optimization)
The following analysis evaluates the **Access the Favorites View and See the Details of One Artwork** scenario in the app, focusing on performance bottlenecks during various steps. This analysis uses the Flutter DevTools profiling tool in the **Performance** section. Below is the accompanying video.

**LINK:** https://youtu.be/mevS4n-Wgc4

---

#### 1. Accessing the Favorites View
**Observation:**
Upon navigating to the Favorites view, there is a noticeable frame spike when the view first loads. The frames are delayed, and the GPU usage increases significantly during this transition.

**Performance Issue:**
- The initial load of the Favorites view causes a high GPU load, resulting in a noticeable delay in rendering.
- The transition from the previous view to the Favorites view involves resource-heavy operations that cause frame drops.

**Recommendation:**
- **Preload Favorite Items:** Preload the list of favorite items or assets in the background before the Favorites view is accessed to avoid delays.
- **Optimize Transitions:** Simplify the transition animation into the Favorites view to minimize GPU load and frame drops.

---

#### 2. Entering an Artwork Detail View
**Observation:**
When entering the detail view of an artwork from the Favorites view, there is another significant frame spike. The transition to the artwork detail view is delayed, causing high GPU usage during the load.

**Performance Issue:**
- The transition to the artwork detail view appears to be resource-heavy, resulting in slow frames and a peak in GPU usage.
- Complex animations or asset loading could be causing the delay during the transition.

**Recommendation:**
- **Optimize View Transition:** Simplify the transition animation to reduce GPU load.
- **Lazy Loading of Artwork Data:** Use lazy loading for artwork details to only load content when necessary, preventing unnecessary resource consumption during the transition.

---

#### 3. Expanding the Forum Section
**Observation:**
When expanding the forum section within the artwork detail view, there is another noticeable spike in frame rendering. This delay seems to occur specifically when the forum content is displayed or expanded.

**Performance Issue:**
- The forum section involves rendering additional elements and possibly heavy content like images or text, which results in GPU spikes and frame delays.
- Expanding the forum section may trigger a high number of UI updates, causing inefficient rendering processes.

**Recommendation:**
- **Optimize Forum Expansion:** Reduce the complexity of rendering the forum section by simplifying the layout or using virtualized lists to load content as needed.
- **Defer Rendering:** Consider deferring the rendering of non-essential forum content until it's visible, using techniques like lazy loading or on-demand loading.

---

#### 4. Scrolling Through the Favorites View
**Observation:**
Once the Favorites view is fully loaded, scrolling through the list of favorite artworks does not cause any noticeable performance issues. The frames are rendered smoothly, and the GPU load remains stable.

**Performance Issue:**
- No performance issues are observed when scrolling through the Favorites view once it has been loaded.

**Recommendation:**
- **Maintain Efficient Scrolling:** Ensure that the list of favorite artworks is rendered efficiently to prevent performance degradation during scrolling. This may involve using techniques like `ListView.builder` for efficient rendering of list items.

---

#### Overall Observations and Key Issues

The **GPU rendering analysis** revealed the following bottlenecks:
1. **Favorites View Initial Load:** The initial load of the Favorites view causes a noticeable GPU spike and frame delay.
2. **Artwork Detail View Transition:** Entering the artwork detail view causes a significant GPU load and frame delay.
3. **Forum Expansion:** Expanding the forum section within the artwork detail view triggers delays due to inefficient rendering of additional content.

---

### Memory Management Analysis (before Micro-Optimization)
The following analysis evaluates the **Access the Favorites View and See the Details of One Artwork** scenario in the app. This analysis uses the Flutter DevTools profiling tool in the **Performance** section. Below is the accompanying video.

**LINK:** https://youtu.be/c13ZLA4PDqM?si=wpQT7dGlxA8iBpuz

The app's memory management, while efficient in its baseline state, displayed room for improvement, particularly in resource-heavy areas like image handling and state updates. Lightweight object allocations and regular garbage collection (GC) events ensured unused objects were cleaned up promptly. However, frequent GC events and small memory fluctuations hinted at potential inefficiencies in object reuse and redundant memory allocations.

### Micro-Optimizations Applied

The same micro-optimizations applied in **Scenario 1** were also implemented here because they were performed in shared code blocks, such as the facade, which impact all views of the app. These optimizations ensure consistent performance improvements across different features and functionalities, contributing to an efficient and responsive application overall.
### GPU Rendering Analysis (after Micro-Optimization)
Below is the accompanying video.

**LINK:** https://youtu.be/w56NfQhd7G8
Although the facade optimizations impact all views and functionalities, the changes are not noticeable in the Favorites and Artwork Info views. To further enhance GPU performance, consider the following architectural adjustments:

Deferred Data Loading: Only fetch artwork details or favorite items when they are actually needed, preventing unnecessary GPU load when navigating between views.

Data Caching: Implement a local caching mechanism for artwork details and favorite items to avoid re-fetching data on each view load, minimizing GPU usage.

Optimized Image Handling: Compress and resize artwork images before rendering them, reducing the strain on the GPU when displaying large or high-resolution images.

Background Data Fetching: Fetch artwork data or favorites asynchronously, so the UI is not blocked while loading and can continue rendering smoothly.

These adjustments would ensure that the Favorites and Artwork Info views perform more efficiently, especially with regards to GPU usage, resulting in a smoother user experience.




### Memory Management Analysis (after Micro-Optimization)
Below is the accompanying video.

**LINK:** https://youtu.be/a4T8kO21744?si=Neztnw51lxvd_7GR

After implementing micro-optimizations, the Memory Profiler for the Favorite View highlights a significant improvement in memory stability and efficiency. The memory chart now exhibits a flatter trendline, with reduced fluctuations and less frequent GC events, reflecting lower memory churn and improved object reuse. While the Color class still consumes the most memory at 7.2 KB across 199 instances, the usage for other objects, such as JInheritedProviderScopeElement, remains lightweight and consistent. Compared to the pre-optimization state, the optimized profile shows smoother and more predictable memory behavior, eliminating inefficiencies and reducing strain on the system. These enhancements ensure better performance for dynamic views, resulting in a more stable, efficient, and scalable application.

## Scenario 3: Access to the Map View
We selected this scenario to evaluate how the app performs when accessing external services, such as the Google Maps API, to render the map. This scenario helps us analyze the app's behavior in terms of data retrieval, rendering efficiency, and overall responsiveness when interacting with third-party services. Profiling this ensures a smooth and reliable user experience when using the map feature.
### Overdrawing Analysis

https://github.com/user-attachments/assets/9eb9c8d2-8f22-4f2c-bb8a-931ef7386987

For the "Access to the Map View" scenario, the overdrawing analysis reveals that all elements remain blue, even when interacting with the map provided by the Google Maps API. This indicates that the app integrates external services effectively without introducing performance issues, ensuring smooth and optimized rendering for users.
### GPU Rendering Analysis (before Micro-Optimization)
The following analysis evaluates the **Access to the Map View** scenario in the app, focusing on performance bottlenecks related to GPU rendering. This analysis uses the Flutter DevTools profiling tool in the **Performance** section. Below is the accompanying video.

**LINK:** https://youtu.be/T0sP9aLQIfU

---

#### 1. Accessing the Map View
**Observation:**
Upon accessing the map view, several frames are significantly delayed, causing a noticeable performance spike. These delays occur primarily when the map is being loaded for the first time.

**Performance Issue:**
- The initial load of the map introduces a delay in rendering frames, resulting in a spike in GPU usage.
- The delays may be due to the time taken by Google Maps to load map data or the initialization of the map widget.

**Recommendation:**
- **Preload Map Data:** If possible, preload map data in the background before the map view is accessed to avoid delays when the view is first loaded.
- **Optimize Map Widget Initialization:** Consider optimizing the initialization of the map widget, such as loading only the necessary parts of the map initially or using lower resolution tiles when loading the map to reduce GPU load.

---

#### 2. Scrolling and Interacting with the Map
**Observation:**
Once the map is fully loaded, scrolling and interacting with the map work smoothly, with no noticeable performance issues or frame delays. This indicates that the major performance bottleneck occurs during the initial loading phase.

**Performance Issue:**
- No significant issues are observed while interacting or scrolling through the map after it has been loaded.

**Recommendation:**
- **Leverage Google Maps Performance Features:** Since scrolling performance is smooth, the issues may not be under the app’s control but are related to Google Maps' rendering. Ensure that the map's zoom levels and region of interest are appropriately set to avoid unnecessary rendering during interactions.
- **Minimize Overlays:** If overlays (e.g., markers, polylines) are being used, ensure that they are added efficiently to prevent unnecessary redraws or re-renders during interactions.

---

#### Overall Observations and Key Issues

The **GPU rendering analysis** revealed the following bottlenecks:
1. **Initial Map Load:** Significant GPU delays and frame drops occur during the initial load of the map view.
2. **Google Maps Interaction:** After the initial load, the map scroll and interactions are smooth, with no further rendering issues.

---

### Memory Management Analysis (before Micro-Optimization)
The following analysis evaluates the **Access to the Map View** scenario in the app, focusing on performance bottlenecks related to GPU rendering. This analysis uses the Flutter DevTools profiling tool in the **Performance** section. Below is the accompanying video.

**LINK:** https://youtu.be/NbPB6y86Lrw?si=w3hD5RrRgDL4cr4J

Before the micro-optimizations, the Map View in the Memory Profiler displayed some inefficiencies in memory management. The memory chart shows frequent garbage collection (GC) events, represented by purple triangles, and noticeable fluctuations in memory allocation, as indicated by the blue dots. These fluctuations suggest that objects were being frequently created and disposed of, leading to higher memory churn. While the Color class consumed the most memory (7.2 KB across 139 instances), other objects like JInheritedProviderScopeElement and SingleChildRenderObjectElement showed smaller, consistent memory usage. However, the overall memory profile hinted at opportunities for improvement, especially in optimizing object reuse and reducing redundant allocations, which could enhance performance and stability.

### Micro-Optimizations Applied

The same micro-optimizations applied in **Scenario 1** were also implemented here because they were performed in shared code blocks, such as the facade, which impact all views of the app. These optimizations ensure consistent performance improvements across different features and functionalities, contributing to an efficient and responsive application overall.

### GPU Rendering Analysis (after Micro-Optimization)
Below is the accompanying video.

**LINK:** https://youtu.be/q49HbtECxB4

In the Map View, the improvements are not immediately noticeable, but there is a slight enhancement in performance due to the additional optimizations. While the visual impact might be minimal, the code has been streamlined further, which contributes to a more efficient handling of location updates, markers, and map rendering. These changes help reduce unnecessary computations and improve responsiveness, even if the performance gains aren't overtly obvious to the user.


### Memory Management Analysis (after Micro-Optimization)
Below is the accompanying video.

**LINK:** https://youtu.be/rHkEZrzU8sI?si=_QF41JuURajq6GqE

Following the micro-optimizations, the Memory Profiler for the Map View shows significant improvements in stability and efficiency. The memory chart now displays a flatter and more consistent trendline, with fewer and more evenly spaced GC events, reflecting reduced memory churn. The blue dots, representing memory allocations, are more evenly distributed, indicating better control over object creation and reuse. The Color class still consumes 7.2 KB across 139 instances, and other classes retain lightweight memory usage, but the overall reduction in memory fluctuations and GC frequency demonstrates a more efficient management of resources. These optimizations result in a smoother and more predictable memory behavior, ensuring better performance and scalability for the Map View.

# Profiling Scenarios (Kotlin)
## Scenario 1- Opening the app, main menu.
In this analysis, we are examining the main menu view of the application, which is the first interface displayed to the user upon launching the app. This view serves as the central hub for navigation, offering users access to various key features and sections, such as exploring museums, viewing maps, discovering artists, and interacting with other functionalities of the application. The design is structured with a clear layout that combines navigational elements, a search bar, an interactive carousel for museums, and action buttons.

## OverDraw Analysis

<img src="https://github.com/user-attachments/assets/eb8d2472-f14d-46e9-a2a7-773156153c13" alt="imagen" width="300">


Overdraw occurs when multiple layers are rendered on top of each other unnecessarily, which can slow down rendering and reduce performance. Here’s a breakdown of potential overdrawn areas in this interface:

### Header Section:
- **Background**: The pastel green background might be overlaid on top of the lavender background, causing a redundant rendering of layers.
- **Icons and Text**: The back arrow and profile icon are likely drawn over the green background, but since they are relatively simple, the impact of overdraw here is minimal.

### Search Bar:
- **Layer Stacking**: The search bar is placed on top of the green background, with additional layers for the rounded rectangle shape, placeholder text, and potentially shadows. This area might involve multiple rendering passes due to the added text and styling.

### Museum Carousel:
- **Image Rendering**: The carousel images are clipped into circles or ellipses, likely requiring additional computation for masking. If the images are drawn over a non-transparent background or have padding between them, this could contribute to overdraw.
- **Background Color**: If there is a background color under the carousel images (such as lavender), it may be rendered redundantly underneath the images.

### Action Buttons:
- **Button Styling**: The buttons ("View Museums," "View Map," "View Artists") use multiple layers, including the base rectangle shape, text, and possibly shadows or border styles. If the pastel green background is not optimized and is rendered under the buttons, it adds another unnecessary layer of rendering.

### Bottom Navigation Bar:
- **Icons and Background**: The bottom navigation bar uses icons over a background. If the pastel green background extends behind the bar, there could be an overlap that adds to overdraw.

<img src="https://github.com/user-attachments/assets/c4ba4b86-dd9a-485f-9a88-591befa8875a" alt="imagen" width="300">

### **1. Box Background in Main Layout**
Box Background in Main Layout

- **Original Code**:
```kotlin
  Box(modifier = Modifier.fillMaxSize().background(Color.White)) {
```
- **Optimized Code**:
```kotlin
 Box(modifier = Modifier.fillMaxSize()) {
```
- Change: Removed the Color.White background from the Box.
- Reason: The child components already have their own backgrounds, making this redundant.

### **2. Header Section**
- **Original Code**:
```kotlin
 Row(
    modifier = Modifier
        .fillMaxWidth()
        .height(80.dp)
        .background(Color.White),
    verticalAlignment = Alignment.CenterVertically,
    horizontalArrangement = Arrangement.SpaceBetween
) {
```
- **Optimized Code**:
```kotlin
Row(
    modifier = Modifier
        .fillMaxWidth()
        .height(80.dp),
    verticalAlignment = Alignment.CenterVertically,
    horizontalArrangement = Arrangement.SpaceBetween
) {
```
- Change: Removed the Color.White background from the Row.
- Reason: The parent Box already has a white background.

### **3. Museum Carousel**
- Change:
    Reduced padding from 8.dp to 4.dp.
    Unified width and height into a single size(200.dp).

- Reason:
    Decreased overdraw between images.
    Simplified layout for consistency.

## CPU Analysis, GC
![imagen](https://github.com/user-attachments/assets/ee17adf2-99ec-4031-a1cd-db82e48192f7)

The provided memory profiling screenshot highlights the excellent performance and stability of the application's memory usage. Here are the key observations and explanations:

### 1. Stable Memory Consumption
- The graph demonstrates a consistent memory usage pattern, remaining within a stable range of approximately **272.4 MB** throughout the timeline.
- There are no sudden spikes or drops in memory, which indicates that the app efficiently handles memory allocation and deallocation.

### 2. No Garbage Collection Calls
- The absence of visible garbage collection (GC) events throughout the recording indicates that the app minimizes the creation of temporary objects and avoids unnecessary memory churn.
- This is a clear sign of well-optimized code, as excessive GC calls can degrade performance and cause UI stutters.

### 3. Balanced Memory Distribution
- The memory usage is well-distributed across various categories:
  - **Java Memory**: ~27.5 MB
  - **Native Memory**: ~103.4 MB
  - **Code**: ~20.4 MB
  - **Other Memory**: ~119.1 MB
- These allocations are proportional and optimized, with no single category dominating or causing bottlenecks.

### 4. Minimal Resource Leakage
- The steadily declining memory trend in the early timeline suggests that any unnecessary resources are released promptly, avoiding memory leaks.

### 5. Optimized Code Design
- The code minimizes overdraw, reducing unnecessary UI rendering computations, which contributes to lower memory usage.
- Efficient use of components, modifiers, and layouts ensures that the app avoids excessive memory allocation during interactions, such as navigating screens or interacting with UI elements like the carousel.

The graph demonstrates that the app is highly optimized, with stable memory usage, no garbage collection interruptions, and efficient memory allocation across categories. This indicates that the app can provide a smooth and responsive user experience without performance degradation or unnecessary memory consumption.


## Scenario 2 - Artworks

1. Overdrawing

Overdrawing occurs when the system renders the same pixels multiple times in a single frame, leading to performance issues such as increased CPU/GPU workload, higher battery consumption, and reduced frame rates. This can also cause excessive memory use, thermal issues, and poor scalability, especially on lower-end devices. To avoid overdrawing, it's important to optimize layouts, minimize unnecessary transparency, and remove invisible or overlapping views. By doing so, you can improve performance, battery life, and overall user experience.

In the following image we can see problems in the favorites artworks view with execive overdrawing in the cards.

<img src="https://github.com/user-attachments/assets/aa1a91f3-438d-44a3-97c3-43a708ebe81f" alt="image" width="300" />

First we can fix the navigation element at the top of the screen for this, we want to change the background color to a transparent background in the row that encapsulates the back button, title and user button the changes can be seen in the following code snippets found in the views/composables/LikedListScreen.kt.

- Original Code

``` kotlin
/ Barra superior con la flecha atrás y el título centrado
            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .height(80.dp)
                    .background(Color.White),
                verticalAlignment = Alignment.CenterVertically
            ) { ...}
```

- Optimized Code
```kotlin
// Barra superior con la flecha atrás y el título centrado
            Row(
                modif![image]()ier = Modifier
                    .fillMaxWidth()
                    .height(80.dp)
                    .background(Color.Transparent),
                verticalAlignment = Alignment.CenterVertically
            ) { ... }

```

Next we can also reduce the overdrawing in the card itself by also changing the default background to transparent in each card. This canges can be seen in the folowing code found in the views/composables/LikedListScreen.kt:

- Original Code
```kotlin
Card(
            modifier = Modifier
                .fillMaxWidth()
                .clickable { onClick() },
            elevation = 4.dp
        ) { ... }

```

- Optimized code
```kotlin
Card(
            modifier = Modifier
                .fillMaxWidth()
                .clickable { onClick() },
            elevation = 4.dp,
            backgroundColor = Color.Transparent
        ) { ... }
```


Now we can see the view has reduced the overdrawing, this way optimizing load times and using les processing power for redrawing the same pixels with the same color.

<img src="https://github.com/user-attachments/assets/4bd6133d-9973-4fef-8a5e-53e2f88d41a7" alt="image" width="300" />



2. Caching Structure 

In the following image we can see the memory usage before optimizations, we can see a spike wen we insert a new item to the cache and everytime there is a spike. For optimizing the cache used we changed from a hashmap datastructure to an arraymap. ArrayMap is often considered better than HashMap in Android development due to its lower memory usage and better performance in scenarios where the number of entries is small or fixed. Unlike HashMap, which uses more memory due to its overhead for resizing and storing entries, ArrayMap is optimized for lightweight storage with a simpler structure, making it more efficient for handling small datasets. This is particularly beneficial in resource-constrained environments like mobile apps, where memory and performance optimizations are crucial.

![image](https://github.com/user-attachments/assets/eba568ba-b713-4700-9e29-1b5458b2935a)

- Original code found in cache/ArtworkCache:
```kotlin
private val cache = HashMap<Int, ArtworkResponse>()
```

- Optimized code found in cache/ArtworkCache:
```kotlin
private val cache = ArrayMap<Int, ArtworkResponse>()
```

And finally we can see that we still get some memory usage but the spikes are way less noticable, each time a new element is added it does not create a spike very big but it remains fairly consistent.

![image](https://github.com/user-attachments/assets/9efe500d-6004-49ca-841a-993a43e92b84)


### 3. Unused Imports

Importing unused dependencies can negatively impact the performance, readability, and maintainability of your code. It increases the size of the compiled code, leading to longer build times and larger APKs or application bundles, which can affect app performance and user experience. Additionally, unused imports clutter the code, making it harder to understand and maintain, and can potentially introduce conflicts or security vulnerabilities. It's best practice to remove unnecessary dependencies to keep the code clean and efficient.

In the following image we can se that when we import a view with lots of unused imports there is a very big peak in cpu usage.

![image](https://github.com/user-attachments/assets/75a43e2f-dfe0-4502-9272-e938029581fe)

We can optimize this code by importing only the modules that we are using and deleting any unused ones. In the changes made it seems that we have more imports but this is not true, instead of importing all the modules of a dependency we are only importing the used modules, this is why the list seems larger

- Original code found in views/composables/likeslistscreen
```kotlin
import android.content.Context
import android.net.ConnectivityManager
import android.net.NetworkCapabilities
import androidx.compose.foundation.Image
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.*
import androidx.compose.material3.CardDefaults
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.livedata.observeAsState
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import coil.compose.rememberAsyncImagePainter
import com.artlens.R
import com.artlens.view.viewmodels.LikesViewModel
import androidx.compose.ui.platform.LocalContext
import com.artlens.data.models.ArtworkResponse
```

- Optimized code 
```kotlin
import android.content.Context
import android.net.ConnectivityManager
import android.net.NetworkCapabilities
import androidx.compose.foundation.Image
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.Button
import androidx.compose.material.ButtonDefaults
import androidx.compose.material.Card
import androidx.compose.material.Divider
import androidx.compose.material.IconButton
import androidx.compose.material.MaterialTheme
import androidx.compose.material.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.livedata.observeAsState
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import coil.compose.rememberAsyncImagePainter
import com.artlens.R
import com.artlens.data.models.ArtworkResponse
import com.artlens.view.viewmodels.LikesViewModel
```

Now we can see that the peak in the cpu usage is much lower and it takes much less tiem to execute and show the view

![image](https://github.com/user-attachments/assets/815c794b-6f22-42aa-8e5d-21e9b0b4b580)

## Scenario 3 ArtWork Detail

### Gpu Analysis
![imagen](https://github.com/user-attachments/assets/c0f9cc50-2d5f-4411-8814-7f688f89961f)

The overdraw analysis of the "Art Detail View" reveals inefficiencies in rendering, with multiple overlapping layers causing unnecessary GPU work. While the light green areas, like the background, indicate efficient rendering with no overdraw, most UI components, such as the header, artwork image, buttons, and bottom navigation bar, show light and dark red zones. These red areas highlight significant overdraw, where multiple layers are unnecessarily drawn over each other. This inefficient rendering leads to performance issues, especially on devices with lower processing power, and can be addressed by simplifying the layout structure.

The header, which includes the "ARTWORK" text and the profile icon, exhibits dark red overdraw, likely caused by overlapping background layers and shadow effects. Similarly, the artwork image itself has significant dark red areas, which suggest redundant background rendering or improper scaling of the image. Buttons, such as "Crash App Simulation" and "View Artist Detail," show similar issues, with overlapping shapes, padding, and shadow effects contributing to overdraw. Even the bottom navigation bar, with its icons and background, suffers from overlapping elements, which could be simplified to improve performance.

### CPU Analysis

![imagen](https://github.com/user-attachments/assets/0133f0eb-07af-45d1-8fec-94772d0500d3)

The memory consumption graph for the "Artwork Detail View" shows a steady and well-managed allocation of resources. The total memory usage stabilizes around 291 MB, with native memory occupying the largest portion at 119.6 MB, followed by "others" at 128.8 MB, and smaller contributions from Java (23.2 MB) and code (17.8 MB). The garbage collector (GC) activity is present but infrequent, indicating that the app is efficiently managing memory without unnecessary spikes or leaks. The flat behavior of the dashed line (allocated memory) further confirms that there are no major memory allocation issues or excessive memory churn when interacting with this view.

Given the data, there appears to be no significant optimization needed for this screen. The system effectively clears memory when needed, and no abnormal memory spikes or high GC activity are detected. This suggests that the view is well-optimized in terms of layout rendering, resource loading, and overall memory management. The steady-state behavior of the memory profile is a positive indicator of a stable and efficient implementation.

### Optimizations
![imagen](https://github.com/user-attachments/assets/fd072dcd-275e-499f-8bfd-5b7c09c9b3db)

- **Top Bar**

- before

```Kotlin
backgroundColor = Color.White
elevation = AppBarDefaults.TopAppBarElevation
```
- After

```Kotlin
backgroundColor = Color.White
elevation = 0.dp
```
Removed unnecessary shadow rendering to avoid overdraw, as the background color is already white.

- **Imports**
- before
![imagen](https://github.com/user-attachments/assets/bfa9e7ea-281f-47fa-bfdc-27b27bad9ab1)

- After
![imagen](https://github.com/user-attachments/assets/904f24cd-b305-4e98-bd61-29e334bb232b)



## Implemented Features in Sprint 2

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


## Implemented Features in Sprint 3

### Kotlin

#### Artists View

https://github.com/user-attachments/assets/c80b2882-76a1-47b8-ac56-b8cba2232556

#### Museum View

https://github.com/user-attachments/assets/124fe92c-b03e-4647-a7ad-bc0b845ea6a4

### Flutter

#### Search Bar

https://github.com/user-attachments/assets/29bbb247-076d-4da8-88e7-e6470b6d8528


## Implemented Features in Sprint 4

### Kotlin

#### Comments section in Artwork

https://github.com/user-attachments/assets/8e4dab2a-dfe2-453e-8f8f-4683b6ef5873

#### Search Bar 

https://github.com/user-attachments/assets/21c9ddad-8cca-442e-a958-57c87cc3416e

### Flutter

#### Artists View

https://github.com/user-attachments/assets/c82d7f6b-816a-4957-a551-77958b794d59

#### Museum View

https://github.com/user-attachments/assets/1acfaa3e-e12d-48fa-9f71-e856bfdf78aa

#### Museums View

https://github.com/user-attachments/assets/429fe236-f66e-4a43-8c6b-d613d6cd5d2b

#### Spotlight Artwork 

https://github.com/user-attachments/assets/59eb1fcd-d2b8-43b8-82c9-5b269a8d3ec5

## Implemented BQ Sprint 2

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

## Implemented BQ Sprint 3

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




## Implemented BQ Sprint 4

### Type 3
**Question:** How frequently has the Map functionality been used over time?

 _Implemented by Daniel Villar_

![image](https://github.com/user-attachments/assets/1e7c52a1-f35c-4814-a27f-e0eb6cdcc68f)


**Context:** This question helps assess the popularity and relevance of the map view within the application. By analyzing usage patterns, developers can gain insights into how often users rely on this feature to locate museums or explore nearby places. This data is crucial for prioritizing future enhancements, such as optimizing performance, improving user interaction, or adding features like more detailed map layers or custom markers to better serve user needs.


**Question:** Which three core functionalities are being used, on average, the least in the last month?

_Implemented by Sebastian Guerrero_

![image](https://github.com/user-attachments/assets/182aed6b-793a-44c2-bb12-1025fd9a545a)

**Context:** This question helps identify the least utilized features within the app, providing developers with insights into functionalities that may require optimization, better user onboarding, or potential removal. Understanding the low usage of certain features can help identify areas where users might face barriers or lack awareness of functionality, allowing the team to either improve usability or reallocate resources to more impactful features. This analysis provides a data-driven approach to evaluating the app's feature set and ensuring development efforts align with user needs and business goals. This is a type 3 question because it examines usage patterns to inform decisions about resource optimization and feature prioritization based on user behavior.



**Question:** How frequently has the scan QR code functionality been used over time?

_Implemented by Juan Camilo Neira Campos_

![image](https://github.com/user-attachments/assets/362a3f69-6cbf-4bed-90b0-bcf75638c6aa)

**Context:** This question helps identify the usage level of the scan QR code, providing insights into the importance of this feature for users. Analyzing this data can help understand user behavior and preferences, guiding future development efforts, such as improving the experience in this view or expanding its capabilities based on its frequency of use.

**Question:** How frequently do users interact with the main carrusel?

_Implemented by Santiago Najar_

**Context:** This question aims to help developers determine whether both apps, built with Kotlin and Dart, should include the main carousel feature. It serves as a form of A/B testing, as the Dart version currently lacks this functionality. The goal is to assess whether users are actively engaging with the carousel in the Kotlin app to decide if it’s worth implementing in the Dart version.

![imagen](https://github.com/user-attachments/assets/934cc022-4d47-4cb2-bd12-65900bd0c9a6)


**Question:** How frequently has the comments section been used over time?

_Implemented by Dionny S. Cárdenas_

**Context:** This question aims to help developers determine on the app built on Kotlin,how really are used the new feature Comments section. It makes to know if the users are really using the commentary section and sharing their thoughts. The goal is to find up how are the users engaged to read about the opinion of other people or sharing their owns.

![imagen](https://github.com/user-attachments/assets/c5bdf116-5a30-4d82-a26a-62f522496cf1)


### Type 4
**Question:** Which artworks are most frequently accessed through the favorites view over the last month?

_Implemented by David Santiago Vargas_

**Context:** This question helps identify the most popular artworks among users interacting with the favorites view. Analyzing the frequency of accesses per artwork provides insights into user preferences and behavior. Additionally, this data helps collect valuable information about the most engaging artworks, guiding future efforts such as curating content that resonates with users, optimizing the favorites experience, or developing marketing and exhibition strategies based on user interest trends.

![image](https://github.com/user-attachments/assets/d992cd35-9907-4a86-83d6-b5b283d5b8ac)

## Eventual connectivity strategies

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


  _Designed by: Santiago Najar, Dionny Cardenas y Sebastian Guerrero

We collaboratively developed several strategies to enhance our project's functionality. Santiago Najar was responsible for creating the composables, which are crucial for building the user interface components of our application. Dionny took on the task of implementing a broadcaster. This component continuously monitors the internet connectivity status, providing real-time updates to the rest of the system. Meanwhile, Sebastian focused on developing a crucial function that checks whether the cellphone is connected to the internet. This function returns a boolean value, serving as a fundamental checkpoint for enabling or disabling certain features in the app depending on the availability of an internet connection. Together, these elements contribute significantly to the robustness and user experience of our application.


## Scenario 9: Offline Museums List Attempt (Kotlin)
  - **ID:** 9
  
  - **Event description:** The user is attempting to see the museums list but connectivity is lost.

  - **System response:** Disable the "Museums List" view and display an informative message to the user indicating that an internet connection is required. Prompt the user to check their connection and retry once connectivity is restored.

  - **Possible Anti-patterns:** #3 Non-Informative Message, #7 Unavailable functionality after connection recovery.

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** NA

  - **Stored data type:** NA

  - **Additional notes:** The system detects when the connection is restored and automatically re-enables it.


## Scenario 10: Offline Artist List (Kotlin)
  - **ID:** 10
  
  - **Event description:** The user is attempting to see the artist list.

  - **System response:** Disable the "Artist List" view and display an informative message to the user indicating that an internet connection is required. Prompt the user to check their connection and retry once connectivity is restored.

  - **Possible Anti-patterns:** #3 Non-Informative Message, #7 Unavailable functionality after connection recovery.

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** NA

  - **Stored data type:** NA

  - **Additional notes:** The system detects when the connection is restored and automatically re-enables it.

## Scenario 11: Offline Map Attempt (Kotlin)
  - **ID:** 11
  
  - **Event description:** The user is attempting to see the museums that are close, but the connection is unavailable.

  - **System response:** Disable the "Map" view and display an informative message to the user indicating that an internet connection is required. Prompt the user to check their connection and retry once connectivity is restored.

  - **Possible Anti-patterns:** #3 Non-Informative Message, #7 Unavailable functionality after connection recovery.

  - **Caching and retrieving strategy:** Network Only.

  - **Storage type:** NA

  - **Stored data type:** NA

  - **Additional notes:** The system detects when the connection is restored and automatically re-enables it.


# Local Storage Strategies

## Flutter

We implemented a robust local storage strategy to enhance the offline experience, using **SharedPreferences**, **Hive**, and **local file storage** to manage essential data, images, and user preferences. This setup allows users to access critical features and content even without an internet connection.

### Key Components of Our Local Storage Strategy

1. **Artwork Data and Favorites with Hive**  
   - **Spotlight Artworks**: Using a dedicated **Hive box** (`spotlightArtworks`), we store a selection of spotlight artworks locally, allowing users to view spotlighted artwork even when offline in key views.
  
   - **Favorites**: The **favoritesArtworks** Hive box stores the user’s favorite artworks, enabling the app to display favorites offline. This approach enhances user engagement by keeping these personal selections accessible at any time.

2. **Metadata and Last Update Tracking with Hive**  
   The **metadata** Hive box stores important metadata, including the last refresh date of specific datasets. This allows the app to determine whether the locally stored data is still valid or needs refreshing upon reconnection, balancing data freshness with efficient storage use.

3. **Image Files with Local Storage**  
   To provide a complete offline experience, **images for spotlight artworks and favorites are stored as local files**. This setup enables the app to display artwork visuals without relying on remote sources, offering a quick and reliable display of artwork images even without internet connectivity.

### Benefits of Our Strategy

- **Reliable Offline Access**: By caching artwork data in Hive and storing images as local files, the app ensures that essential content and visuals are available offline, allowing users to interact with key content seamlessly.
- **Optimized Data Freshness and Consistency**: Metadata tracking enables efficient content updates, only refreshing data when necessary.

By combining **Hive** for structured data storage, and **local file storage** for images, we create a user-friendly, resilient app that performs well both online and offline. This hybrid approach supports essential functionalities, allowing users to engage with the app's core features reliably and efficiently.



# Multi-threading Strategies

## Flutter

### Simple Asynchronous Operations with Future

For simpler asynchronous needs, such as checking initial connectivity status and listening for connectivity changes, we use a standard `Future`. For example, in the `_checkConnectivity` method, `Future` is used to await the result of the connectivity check before updating the UI. This straightforward approach enables seamless handling of network status changes without blocking other interactions, further enhancing app reliability.

### API Calls with Isolates

Additionally, an isolate is used to handle POST requests. This allows API calls to execute on a separate thread, preventing the user interface from freezing during slow network operations. By employing `compute` to invoke a method that performs the POST request, we ensure that the application remains responsive even during prolonged network wait times.


## Kotlin


We employed various multithreading methods in our application to improve performance and user experience by efficiently managing background tasks and UI updates.

### Scenario 1: Recommendations (Kotlin)
Design by Dionny Cardenas

  - **ID:** 1

  - **Event Description:** The user seeks recommendations, which triggers the app to fetch data using a backend service. During this process, the UI for the recommendations list is also being prepared.

  - **System Response:** Dionny implemented an advanced multithreading approach using Kotlin's coroutines. By switching from LiveData to MutableLiveData, the application can now handle variable updates dynamically, essential for writing data within coroutines. This mutable nature is crucial as the data initially starts as null and is later fetched asynchronously using the .IO dispatcher. Once the data is retrieved, it is posted to the main thread by updating the MutableLiveData, ensuring the UI can reactively display the updated recommendations.

  - **Additional** Implementation Details: Dionny also incorporated the suspend keyword in our services, enhancing the efficiency of our coroutine execution by allowing them to pause and resume without blocking the main thread.

  - **Benefits:** The integration of MutableLiveData and the use of suspend functions in our services significantly improve the responsiveness and reliability of our application, ensuring data is handled efficiently in a multithreaded environment.

### Scenario 2: Artist View (Kotlin)
Design by Santiago Najar

  - **ID:** 2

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


## Kotlin

## Scenario 1: Details (Kotlin)
Design by Dionny Cardenas, Santiago Najar y Sebastian Guerrero

  - **ID:** 1

  - **Event Description:** To enhance user experience and decrease loading times, the app implements caching strategies for detail views of artists, artworks, and museums. When a user revisits a detail page they have previously accessed, the app retrieves the information from cache.

  - **System Response:** Upon the user’s first visit to a detail page, the app triggers an API call to fetch the required information. For any subsequent visits to the same detail page, the app retrieves the data from a cache maintained during the session. This prevents unnecessary network calls and leverages locally stored data to deliver content quickly.

  - **Additional** The caching mechanism is supported by a session-based strategy where data is stored in memory. This temporary cache holds detail information that users access during their session, ensuring that returning to a previously visited detail page does not require a repeat of the initial data retrieval process. The cache is structured to recognize user requests for the same content within a session and serves data directly from memory.


  - **Benefits:** The primary advantage of implementing this caching approach is significantly improved loading times for returning to detail pages. This results in a smoother, more efficient navigation experience for the user, reduces server load, and minimizes data usage, which is particularly advantageous for users with limited bandwidth. Additionally, this strategy conserves resources on the device and enhances the overall performance of the app.

# Ethics Video

_Video source: https://youtu.be/baXnAzXPK6k_

[![Video Thumbnail](https://img.youtube.com/vi/baXnAzXPK6k/1.jpg)](https://youtu.be/baXnAzXPK6k)

# Sprint 4 Contributions

## Flutter

### Daniel Villar González
- BQ type 3
- Value proposition
- Fix some bugs
- Design, implement and justify micro-optimization strategies
- GPU rendering analysis
- GPU rendering analysis videos
- Wiki

### Santiago Vargas

- BQ type 4
- Value proposition
- Fix some bugs
- Overdrawing analysis
- Overdrawing  analysis videos
- Definition of profiling scenarios.
- Wiki

### Juan Camilo Neira
- BQ type 3
- Value proposition
- Fix some bugs
- Design, implement and justify micro-optimization strategies
- Memory rendering analysis
- Memory rendering analysis videos
- Wiki

## Kotlin
### Santiago Najar
 BQ type 3
- Value proposition
- Fix some bugs
- Design, implement and justify micro-optimization strategies
- GPU rendering analysis
- GPU rendering analysis videos
- Wiki

### Dionny Cardenas
- BQ type 3
- Value proposition
- Design, implement and justify micro-optimization strategies
- View Comments Section implementation
- Recording features
- Wiki
- Edit Ethics Video

### Sebastian Guerrero
- BQ type 3
- Value proposition
- Fix some bugs
- Design, implement and justify micro-optimization strategies
- GPU rendering analysis
- GPU rendering analysis videos
- View search implementation
- Wiki

