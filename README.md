# Mobile Weather App

A simple, single-page web application designed for mobile devices to display current weather, a 7-day forecast, and other meteorological data.

## Features

- **City Search**: Search for weather information for any city worldwide.
- **Current Weather**: Displays the current temperature, weather conditions (e.g., "clear sky"), wind speed, humidity, and atmospheric pressure.
- **7-Day Forecast**: Shows a summarized forecast for the next seven days, including the day of the week, an icon representing the weather, and the temperature.
- **Chance of Rain Chart**: A bar chart that visualizes the probability of rain for the upcoming days.
- **Interactive Map**: An embedded map from Leaflet that pinpoints the location of the searched city.
- **Saved Cities**: Automatically saves your searched cities to the browser's local storage for quick access in future sessions.

## Technologies Used

-   **HTML5**: For the basic structure of the application.
-   **CSS3**: For styling, using a modern, mobile-first, dark-themed design.
-   **JavaScript (ES6+)**: For application logic, including `async/await` for API calls.
-   **APIs & Libraries**:
    -   **OpenWeatherMap API**: To fetch weather and forecast data.
    -   **Leaflet.js**: For rendering the interactive map.
    -   **Chart.js**: To create the "Chance of rain" chart.

## Setup and Installation

1.  **Get an API Key**: You need an API key from [OpenWeatherMap](https://openweathermap.org/api).
2.  **Update the Code**: Open the `w.html` file and replace the placeholder value for the `API_KEY` constant with your own key.
    ```javascript
    const API_KEY = "YOUR_API_KEY_HERE";
    ```
3.  **Run the Application**: Simply open the `w.html` file in any modern web browser. No web server is required.

## File Structure

The entire application is contained within a single `w.html` file, which includes all the necessary HTML, CSS, and JavaScript code.
