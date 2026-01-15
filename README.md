# Weather Information Service

This is a simple Spring Boot application that provides a REST API to fetch weather information for a given city.

## Project Overview

The application has a single API endpoint that takes a city name as a query parameter. It uses an external weather API to fetch the data and then returns a structured JSON response.

**Technologies Used:**

*   Java
*   Spring Boot
*   Gradle
*   RestTemplate

## API Documentation

### Get Weather by City

Fetches weather information for a specified city.

*   **Endpoint:** `GET /api/weather`
*   **Request:**
    *   **Query Parameter:** `city` (string, required) - The name of the city for which to fetch the weather.
    *   **Example:** `GET /api/weather?city=London`
*   **Response:**
    *   **Success (200 OK):**
        ```json
        {
            "status": "OK",
            "code": 200,
            "message": "Weather data for city: London",
            "error": false,
            "data": {
                "latitude": 51.52,
                "longitude": -0.11,
                "temperature": 10.0,
                "windSpeed": 15.0,
                "humidity": 80
            }
        }
        ```
    *   **Error (400 Bad Request):** If the `city` parameter is missing.
        ```json
        {
            "timestamp": "2024-01-01T12:00:00.000+00:00",
            "status": 400,
            "error": "Bad Request",
            "message": "City is required",
            "path": "/api/weather"
        }
        ```

## How to Run

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/Weather-Information-Service.git
    cd Weather-Information-Service/WeatherApi
    ```

2.  **Configure API Key:**
    *   Open the `src/main/resources/application.yaml` file.
    *   Set the `weather.api.base-url` and `weather.api.key` properties with your weather API provider's information.

    ```yaml
    weather:
      api:
        base-url: "http://api.weatherapi.com/v1/current.json" # Or your provider's URL
        key: "YOUR_API_KEY"
    ```

3.  **Build the application:**
    ```bash
    ./gradlew build
    ```

4.  **Run the application:**
    ```bash
    java -jar build/libs/WeatherApi-0.0.1-SNAPSHOT.jar
    ```

The application will start on port 8080 (or as configured in `application.yaml`).
