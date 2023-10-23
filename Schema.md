# Rocky Road Trip Schema Documentation

Welcome to the MongoDB Schema Documentation for Rocky Road Trip! This document outlines the database schema, field types, and their relations.

## Table of Contents

1. [User Schema](#user-schema)
2. [Itinerary Schema](#itinerary-schema)
3. [Review Schema](#review-schema)

---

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

- **_id**: Auto-generated unique identifier for each user.
- **username**: String representing the user's chosen name.
- **email**: String representing the user's email for authentication.
- **password**: String representing the hashed password for authentication.
- **itineraries**: Array of ObjectIds that point to the `Itinerary` documents created by the user.

---

## Itinerary Schema

### Structure

```json
{
  "_id": "ObjectId",
  "name": "String",
  "startCity": "String",
  "endCity": "String",
  "middleCities": [
    {
      "city": "String",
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

- **_id**: Auto-generated unique identifier for each itinerary.
- **name**: String representing the name of the itinerary.
- **startCity**: String representing the starting city.
- **endCity**: String representing the ending city.
- **middleCities**: Array of Objects representing the middle cities and associated details.
- **author**: ObjectId that points to the User document of the itinerary's author.
- **reviews**: Array of ObjectIds that point to the `Review` documents associated with this itinerary.

---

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

- **_id**: Auto-generated unique identifier for each review.
- **rating**: Number representing the rating given.
- **comment**: String representing the review comment.
- **author**: ObjectId that points to the User document of the review's author.
- **itinerary**: ObjectId that points to the Itinerary document being reviewed.

## Sample Data for Rocky Road Trip MongoDB Collections

### User Document Example

```json
{
  "_id": "61616a111dcb184a0f192191",
  "username": "john_doe",
  "email": "john@example.com",
  "password": "hashed_password_here",
  "itineraries": ["61727b111dcb184a0f194567", "61828c111dcb184a0f195678"]
}
```
### Itinerary Document Example:

```json
{
  "_id": "61727b111dcb184a0f194567",
  "name": "West Coast Adventure",
  "startCity": "San Francisco",
  "endCity": "Los Angeles",
  "middleCities": [
    {
      "city": "Monterey",
      "activity": "Aquarium Visit",
      "hotel": "Some Hotel",
      "food": "Seafood Restaurant"
    },
    {
      "city": "Santa Barbara",
      "activity": "Beach Day",
      "hotel": "Beachside Inn",
      "food": "Mexican Restaurant"
    }
  ],
  "author": "61616a111dcb184a0f192191",
  "reviews": ["61929d111dcb184a0f196789"]
}
```

### Review Document example:

```json
{
  "_id": "61929d111dcb184a0f196789",
  "rating": 4,
  "comment": "Great itinerary, but would add more activities in Monterey.",
  "author": "61616a111dcb184a0f192192",
  "itinerary": "61727b111dcb184a0f194567"
}
``` 
