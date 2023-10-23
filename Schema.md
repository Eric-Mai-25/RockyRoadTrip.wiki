# Rocky Road Trip Schema Documentation

Welcome to the MongoDB Schema Documentation for Rocky Road Trip! This document outlines the database schema, field types, and their relations.

## Table of Contents
- [User Schema](#user-schema)
- [Itinerary Schema](#itinerary-schema)
- [Review Schema](#review-schema)
- [City Schema](#city-schema)

## User Schema

### Structure
```json
{
  "_id": "ObjectId",
  "username": "String",
  "email": "String",
  "password": "String",
  "itineraries": [
    {
      "type": "ObjectId",
      "ref": "Itinerary"
    }
  ]
}
```

### Fields
- `_id`: Auto-generated unique identifier for each user.
- `username`: String representing the user's chosen name.
- `email`: String representing the user's email for authentication.
- `password`: String representing the hashed password for authentication.
- `itineraries`: Array of ObjectIds that point to the Itinerary documents created by the user.

## Itinerary Schema

### Structure
```json
{
  "_id": "ObjectId",
  "name": "String",
  "startCity": {
    "type": "ObjectId",
    "ref": "City"
  },
  "endCity": {
    "type": "ObjectId",
    "ref": "City"
  },
  "middleCities": [
    {
      "city": {
        "type": "ObjectId",
        "ref": "City"
      },
      "activity": "String",
      "hotel": "String",
      "food": "String"
    }
  ],
  "author": {
    "type": "ObjectId",
    "ref": "User"
  },
  "reviews": [
    {
      "type": "ObjectId",
      "ref": "Review"
    }
  ]
}
```

### Fields
- `_id`: Auto-generated unique identifier for each itinerary.
- `name`: String representing the name of the itinerary.
- `startCity`: ObjectId that points to the City document representing the starting city.
- `endCity`: ObjectId that points to the City document representing the ending city.
- `middleCities`: Array of Objects, each containing an ObjectId that links to a City document and associated details like activity, hotel, and food.
- `author`: ObjectId that points to the User document of the itinerary's author.
- `reviews`: Array of ObjectIds that point to the Review documents associated with this itinerary.

## Review Schema

### Structure
```json
{
  "_id": "ObjectId",
  "rating": "Number",
  "comment": "String",
  "author": {
    "type": "ObjectId",
    "ref": "User"
  },
  "itinerary": {
    "type": "ObjectId",
    "ref": "Itinerary"
  }
}
```

### Fields
- `_id`: Auto-generated unique identifier for each review.
- `rating`: Number representing the rating given.
- `comment`: String representing the review comment.
- `author`: ObjectId that points to the User document of the review's author.
- `itinerary`: ObjectId that points to the Itinerary document being reviewed.

## City Schema

### Structure
```json
{
  "_id": "ObjectId",
  "name": "String",
  "activities": ["String"],
  "hotels": ["String"],
  "restaurants": ["String"]
}
```

### Fields
- `_id`: Auto-generated unique identifier for each city.
- `name`: String representing the name of the city.
- `activities`: Array of Strings representing available activities in the city.
- `hotels`: Array of Strings representing available hotels in the city.
- `restaurants`: Array of Strings representing available restaurants in the city.


# Rocky Road Trip Schema Examples

## User Document Example

```json
{
  "_id": "61616a111dcb184a0f192191",
  "username": "john_doe",
  "email": "john@example.com",
  "password": "hashed_password_here",
  "itineraries": ["61727b111dcb184a0f194567", "61828c111dcb184a0f195678"]
}
```

## Itinerary Document Example

```json
{
  "_id": "61727b111dcb184a0f194567",
  "name": "West Coast Adventure",
  "startCity": "5fa12345dcb184a0f1111111",
  "endCity": "5fa67890dcb184a0f1222222",
  "middleCities": [
    {
      "city": "5fb12345dcb184a0f1333333",
      "activity": "Aquarium Visit",
      "hotel": "Some Hotel",
      "food": "Seafood Restaurant"
    },
    {
      "city": "5fc67890dcb184a0f1444444",
      "activity": "Beach Day",
      "hotel": "Beachside Inn",
      "food": "Mexican Restaurant"
    }
  ],
  "author": "61616a111dcb184a0f192191",
  "reviews": ["61929d111dcb184a0f196789"]
}
```

## Review Document Example

```json
{
  "_id": "61929d111dcb184a0f196789",
  "rating": 4,
  "comment": "Great itinerary, but would add more activities in Monterey.",
  "author": "61616a111dcb184a0f192192",
  "itinerary": "61727b111dcb184a0f194567"
}
```

## City Document Example

```json
{
  "_id": "5fa12345dcb184a0f1111111",
  "name": "San Francisco",
  "activities": ["Golden Gate Bridge", "Alcatraz"],
  "hotels": ["Hotel 1", "Hotel 2"],
  "restaurants": ["Restaurant A", "Restaurant B"]
}
```
