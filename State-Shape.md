## Redux State Shape for Rocky Road Trip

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
```
* Entities: This slice is responsible for holding the actual data of our application.

* Users: Contains user data and a list of itineraries created by the user.
Itineraries: Holds the data for each road trip itinerary.
Reviews: Houses reviews made on itineraries.
UI: This slice manages the UI state of the application.

* currentUserId: The ID of the user currently logged in.
loading: Boolean that manages the loading state.
routePreview: Holds the data for the itinerary that is being created.
Errors: Manages the error messages for different features in our application.
