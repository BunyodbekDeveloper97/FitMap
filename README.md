# FitMap

FitMap is an interactive workout tracking web application that allows users to log running and cycling activities directly on a map. The application uses geolocation to detect the user's current position and stores workout data locally in the browser.

## Features

* Display current user location using Geolocation API
* Interactive map powered by Leaflet.js
* Add Running workouts
* Add Cycling workouts
* Automatic calculation of:

  * Pace (Running)
  * Speed (Cycling)
* Click workout to navigate to its location on the map
* Delete individual workouts
* Persistent data storage using Local Storage
* Mobile responsive design
* Collapsible sidebar for mobile devices
* Custom FitMap branding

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

```
FitMap/
│
├── index.html
├── style.css
├── script.js
│
├── FitMapIcon.png
├── fitmaplogo.png
├── fitmapicon.png
│
└── README.md
## Usage

1. Allow location access when prompted.
2. Click anywhere on the map.
3. Enter workout information.
4. Press Enter (Desktop) or tap the Add Workout button (Mobile).
5. View your workout in the sidebar and on the map.
6. Tap a workout to zoom to its location.
7. Use the delete button to remove a workout.

## Local Storage

All workouts are automatically saved in the browser's local storage and remain available after page refresh.

## Future Improvements

* Edit existing workouts
* Dark/Light mode
* Export workout data
* Statistics dashboard
* Workout filtering and sorting
* Cloud synchronization

## Author

Developed by RB.Group.Co

## License

This project is created for educational and portfolio purposes.
