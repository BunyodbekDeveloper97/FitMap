# FitMap 🗺️🏃

FitMap is an interactive workout tracking web application that allows users to log running and cycling activities directly on a map. The application uses the Geolocation API to detect the user's current location and stores workout data locally in the browser using Local Storage.

## Desktop Preview

![Desktop View](images/desktop-view.png)

## Mobile Preview

![Mobile View 1](images/mobile-view-1.png)

![Mobile View 2](images/mobile-view-2.png)

![Mobile View 3](images/mobile-view-3.png)

## Features

* 📍 Detect current user location using Geolocation API
* 🗺️ Interactive map powered by Leaflet.js
* 🏃 Create running workouts
* 🚴 Create cycling workouts
* ⚡ Automatic pace calculation for running workouts
* 🚴 Automatic speed calculation for cycling workouts
* 📌 Workout markers displayed on the map
* 🎯 Click a workout to navigate to its location
* 🗑️ Delete individual workouts
* 💾 Persistent data storage using Local Storage
* 📱 Fully responsive mobile design
* 📂 Collapsible sidebar for mobile devices
* 🎨 Custom FitMap branding and UI

## Technologies Used

* HTML5
* CSS3
* JavaScript (ES6+)
* Object-Oriented Programming (OOP)
* Geolocation API
* Local Storage API
* Leaflet.js
* OpenStreetMap

## Project Structure

```text
FitMap/
│
├── index.html
├── style.css
├── script.js
├── README.md
│
├── images/
│   ├── desktop-view.png
│   └── mobile-view.png
│
├── FitMapIcon.png
├── fitmaplogo.png
└── fitmapicon.png
```

## Usage

1. Allow location access when prompted.
2. Click anywhere on the map.
3. Enter workout information.
4. Press **Enter** on desktop or tap **Add Workout** on mobile.
5. View your workout in the sidebar and on the map.
6. Click a workout to zoom to its location.
7. Use the delete button to remove a workout.

## Local Storage

All workouts are automatically saved in the browser's Local Storage and remain available after page refresh or browser restart.

## Future Improvements

* Edit existing workouts
* Workout statistics dashboard
* Search and filter workouts
* Sorting functionality
* Dark / Light mode
* Charts and analytics
* Export workout data
* User authentication
* Cloud database integration
* Progressive Web App (PWA)
* Live GPS workout tracking

## Author

Developed by **RB.Group.Co**

## License

This project is created for educational, learning, and portfolio purposes.
