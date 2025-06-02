## Overview
These APIs provide store mapping functionality and enable navigation to specific products or promotions within the store.

## Endpoint: Get Store Map

### URL
```
GET /layout/map
```

### Description
Retrieves the complete store layout including aisle positions and connections between aisles. This data can be used to create a visual map of the store and calculate navigation paths.

### Headers
- `Authorization: Bearer TOKEN`

### Response
#### 200 OK
Returns the store map with positions and connections.

```json
{
  "positions": [
    {
      "id": 1,
      "x": 0,
      "y": 0,
      "is_walkable": true,
      "aisle_id": 1
    },
    {
      "id": 2,
      "x": 1,
      "y": 0,
      "is_walkable": true,
      "aisle_id": 2
    },
    {
      "id": 3,
      "x": 2,
      "y": 0,
      "is_walkable": true,
      "aisle_id": 3
    }
  ],
  "connections": [
    [1, 2],
    [2, 3],
    [1, 4],
    [4, 7]
  ]
}
```

- `positions`: Array of position objects representing the coordinates of each aisle
  - `id`: Unique identifier for the position
  - `x, y`: Coordinates in the grid
  - `is_walkable`: Whether this position can be walked through
  - `aisle_id`: The associated aisle ID
- `connections`: Array of pairs representing connected aisles (walkable paths between aisles)

### Example Usage

```javascript
fetch("https://api.duckycart.me/layout/map", {
  method: "GET",
  headers: {
    "Authorization": "Bearer " + userToken
  }
})
  .then(response => {
    if (!response.ok) {
      throw new Error("Failed to retrieve store map");
    }
    return response.json();
  })
  .then(mapData => {
    console.log("Store map:", mapData);
    
    // Initialize store map visualization
    initializeStoreMap(mapData.positions, mapData.connections);
  })
  .catch(error => {
    console.error("Error retrieving store map:", error);
  });
```

### When to Use
Call this API:
1. On initial app load to display the store layout
2. When the customer opens the map view
3. Before requesting navigation paths, to ensure map data is current

### UI Integration
Use the positions and connections data to:
- Create a 2D grid representation of the store
- Show aisles as nodes with their names/numbers
- Highlight walkable paths between aisles
- Display the customer's current position

## Endpoint: Navigate to Promotion

### URL
```
POST /layout/navigate
```

### Description
Calculates the optimal path from the customer's current location to the aisle containing a specific promotion. The path is optimized to pass through aisles with relevant promotions when possible.

### Request Body
```json
{
  "session_id": 35,
  "target_promotion_id": 42
}
```

- `session_id` (int): The customer's current session ID
- `target_promotion_id` (int): The ID of the promotion to navigate to

### Headers
- `Authorization: Bearer TOKEN`

### Response
#### 200 OK
Returns the calculated navigation path with details about each aisle along the path.

```json
{
  "path": [
    {
      "aisle_id": 1,
      "name": "Entrance",
      "x": 0,
      "y": 0,
      "promotions_count": 0
    },
    {
      "aisle_id": 2,
      "name": "Produce",
      "x": 1,
      "y": 0,
      "promotions_count": 5
    },
    {
      "aisle_id": 4,
      "name": "Dairy",
      "x": 3,
      "y": 0,
      "promotions_count": 7
    }
  ],
  "total_distance": 3,
  "total_promotions": 12,
  "target_promotion_id": 42,
  "target_aisle_id": 4
}
```

- `path`: Array of aisle objects representing the navigation path
  - `aisle_id`: ID of the aisle
  - `name`: Name of the aisle
  - `x, y`: Coordinates in the store layout
  - `promotions_count`: Number of active promotions in this aisle
- `total_distance`: Total distance to travel
- `total_promotions`: Total number of promotions along the path
- `target_promotion_id`: ID of the promotion being navigated to
- `target_aisle_id`: ID of the aisle containing the target promotion

#### 404 Not Found
```json
{
  "detail": "Could not create navigation path. Check that session has a location and promotion exists."
}
```

### Example Usage

```javascript
const sessionId = 35;
const promotionId = 42;

fetch("https://api.duckycart.me/layout/navigate", {
  method: "POST",
  headers: {
    "Authorization": "Bearer " + userToken,
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    session_id: sessionId,
    target_promotion_id: promotionId
  })
})
  .then(response => {
    if (!response.ok) {
      throw new Error("Failed to calculate navigation path");
    }
    return response.json();
  })
  .then(navigationData => {
    console.log("Navigation path:", navigationData);
    
    // Display navigation path on the store map
    highlightNavigationPath(navigationData.path);
    
    // Show turn-by-turn directions
    displayDirections(navigationData.path);
  })
  .catch(error => {
    console.error("Error calculating navigation path:", error);
  });
```

### When to Use
Call this API:
1. When a customer selects a promotion to navigate to
2. When a customer wants to find the shortest path to a specific product
3. When suggesting an optimized shopping route based on the customer's shopping list

### UI Integration
With the navigation response, you can:
- Highlight the path on the store map
- Show step-by-step directions
- Display the number of aisles to traverse
- Highlight other promotions along the way

---
