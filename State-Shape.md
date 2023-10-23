## Redux State Shape for Rocky Road Trip

Designing an efficient Redux state shape is crucial for the seamless functionality and maintainability of the application. Below is a snapshot of what the Redux store might look like for Rocky Road Trip.

```json
{
  "entities": {
    "users": {
      "1": {
        "id": 1,
        "username": "JohnDoe",
        "email": "john.doe@example.com",
        "itineraries": [1]
      }
    },
    "itineraries": {
      "1": {
        "id": 1,
        "name": "Summer Trip",
        "startCity": "New York",
        "endCity": "San Francisco",
        "middleCities": [
          {
            "city": "Chicago",
            "activity": "Boat Ride",
            "hotel": "Hyatt",
            "food": "Pizza"
          }
        ],
        "author": 1,
        "reviews": [1]
      }
    },
    "reviews": {
      "1": {
        "id": 1,
        "rating": 5,
        "comment": "Fantastic!",
        "author": 1,
        "itinerary": 1
      }
    }
  },
  "ui": {
    "currentUserId": 1,
    "loading": false,
    "routePreview": {
      "startCity": "New York",
      "endCity": "San Francisco",
      "middleCities": ["Chicago"]
    }
  },
  "errors": {
    "login": [],
    "itineraryForm": [],
    "reviewForm": []
  }
}
