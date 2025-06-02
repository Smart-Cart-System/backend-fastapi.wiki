# Promotions API

## Endpoint: Get All Active Promotions

### URL
```
GET /promotions/
```

### Description
Retrieves all active promotions across the entire store, regardless of aisle location. Use this endpoint when customers want to browse all available deals.

### Query Parameters
- `skip` (optional, int): Number of records to skip for pagination (default: 0)
- `limit` (optional, int): Maximum number of records to return (default: 100)

### Headers
- `Authorization: Bearer TOKEN`

### Response
#### 200 OK
Returns an array of all active promotions.

```json
[
  {
    "index": 42,
    "item_no_": 100087,
    "promotion_description": "Summer Sale",
    "discount_amount": 1.75,
    "promotion_starting_date": "2024-05-01",
    "promotion_ending_date": "2024-06-30",
    "product_description": "Organic Milk",
    "product_description_ar": "حليب عضوي",
    "unit_price": 8.5,
    "discounted_price": 6.75,
    "discount_percentage": 20.59,
    "image_url": "https://storage.example.com/products/100087.jpg",
    "aisle_id": 4,
    "aisle_name": "Dairy"
  },
  {
    "index": 56,
    "item_no_": 100092,
    "promotion_description": "Buy 1 Get 50% Off",
    "discount_amount": 2.25,
    "promotion_starting_date": "2024-05-15",
    "promotion_ending_date": "2024-06-15",
    "product_description": "Greek Yogurt",
    "product_description_ar": "زبادي يوناني",
    "unit_price": 4.5,
    "discounted_price": 2.25,
    "discount_percentage": 50.0,
    "image_url": "https://storage.example.com/products/100092.jpg",
    "aisle_id": 4,
    "aisle_name": "Dairy"
  }
]
```

### Example Usage

```javascript
fetch("https://api.duckycart.me/promotions/", {
  method: "GET",
  headers: {
    "Authorization": "Bearer " + userToken
  }
})
  .then(response => {
    if (!response.ok) {
      throw new Error("Failed to retrieve promotions");
    }
    return response.json();
  })
  .then(promotions => {
    console.log("All active promotions:", promotions);
    
    // Display all promotions on the UI
    displayAllPromotions(promotions);
  })
  .catch(error => {
    console.error("Error retrieving promotions:", error);
  });
```

### When to Use
Call this API:
1. When the customer clicks on the "All Promotions" tab
2. When displaying a comprehensive list of all deals in the store
3. When implementing search or filtering functionality for promotions

### UI Integration
Each promotion card should include:
- Product image and description
- Original and discounted prices
- Discount percentage displayed prominently
- Aisle location information
- **Navigate button** that opens a navigation popup when clicked, which will call the `/layout/navigate` endpoint to guide the customer to this promotion

## Endpoint: Get Session Location Promotions

### URL
```
GET /promotions/session/{session_id}
```

### Description
Retrieves promotions based on the customer's current location in the store. This endpoint returns all active promotions in the aisle where the customer is currently located.

### Path Parameters
- `session_id` (int): The ID of the customer's shopping session

### Query Parameters
- `skip` (optional, int): Number of records to skip for pagination (default: 0)
- `limit` (optional, int): Maximum number of records to return (default: 100)

### Headers
- `Authorization: Bearer TOKEN`

### Response
#### 200 OK
Returns an array of promotions from the customer's current aisle.

```json
[
  {
    "index": 42,
    "item_no_": 100087,
    "promotion_description": "Summer Sale",
    "discount_amount": 1.75,
    "promotion_starting_date": "2024-05-01",
    "promotion_ending_date": "2024-06-30",
    "product_description": "Organic Milk",
    "product_description_ar": "حليب عضوي",
    "unit_price": 8.5,
    "discounted_price": 6.75,
    "discount_percentage": 20.59,
    "image_url": "https://storage.example.com/products/100087.jpg",
    "aisle_id": 4,
    "aisle_name": "Dairy"
  }
]
```

#### 404 Not Found
```json
{
  "detail": "No location found for this session"
}
```

### Example Usage

```javascript
const sessionId = 35;

fetch(`https://api.duckycart.me/promotions/session/${sessionId}`, {
  method: "GET",
  headers: {
    "Authorization": "Bearer " + userToken
  }
})
  .then(response => {
    if (!response.ok) {
      throw new Error("Failed to retrieve nearby promotions");
    }
    return response.json();
  })
  .then(promotions => {
    console.log("Promotions around me:", promotions);
    
    // Display nearby promotions on the UI
    displayNearbyPromotions(promotions);
  })
  .catch(error => {
    console.error("Error retrieving nearby promotions:", error);
  });
```

### When to Use
Call this API:
1. When the customer clicks on the "Promotions Around Me" tab
2. After a customer's location is updated (via QR scan or automatic detection)
3. When the customer wants to see what deals are available in their current aisle

### UI Integration
For promotions around the customer:
- Display a "You are here" indicator along with the promotions
- Highlight that these items are in the customer's current aisle
- Show distance or "available now" status
- Include a "Navigate" button on each promotion card that opens a navigation popup

## Complete Promotion Integration Flow

### Promotion Browsing and Navigation Flow

1. Implement a tab-based interface with two options:
   - "All Promotions" - Calls `/promotions/` endpoint
   - "Promotions Around Me" - Calls `/promotions/session/{sessionId}` endpoint

2. For each promotion card, include a "Navigate to Item" button:
   ```javascript
   function navigateToPromotion(promotionId) {
     // Open navigation popup/modal
     openNavigationPopup();
     
     // Request navigation path
     fetch("https://api.duckycart.me/layout/navigate", {
       method: "POST",
       headers: {
         "Authorization": "Bearer " + userToken,
         "Content-Type": "application/json"
       },
       body: JSON.stringify({
         session_id: currentSessionId,
         target_promotion_id: promotionId
       })
     })
     .then(response => response.json())
     .then(navigationData => {
       // Display navigation path in the popup
       showNavigationPath(navigationData);
     });
   }
   ```

3. Implement real-time location updates to refresh "Promotions Around Me" when the customer moves:
   ```javascript
   // After processing a location update (QR code scan)
   function onLocationUpdated(newAisleId) {
     // Update UI to show current aisle
     updateCurrentAisleDisplay(newAisleId);
     
     // Refresh promotions around the customer
     if (isPromotionsAroundMeTabActive()) {
       refreshNearbyPromotions();
     }
   }
   ```

This implementation ensures customers can:
1. Browse all store promotions
2. See promotions specific to their current location
3. Navigate to any promotion with a single click
4. Get real-time updates when they move to a new aisle
## Endpoint: Get Aisle Promotions

### URL
```
GET /promotions/aisle/{aisle_id}
```

### Description
Retrieves all active promotions that are assigned to a specific aisle. Use this endpoint to display aisle-specific deals to customers.

### Path Parameters
- `aisle_id` (int): The unique identifier of the aisle.

### Headers
- `Authorization: Bearer TOKEN`

### Response
#### 200 OK
Returns an array of promotions available in the specified aisle.

```json
[
  {
    "index": 42,
    "item_no_": 100087,
    "promotion_description": "Summer Sale",
    "discount_amount": 1.75,
    "promotion_starting_date": "2024-05-01",
    "promotion_ending_date": "2024-06-30",
    "product_description": "Organic Milk",
    "product_description_ar": "حليب عضوي",
    "unit_price": 8.5,
    "discounted_price": 6.75,
    "discount_percentage": 20.59,
    "image_url": "https://storage.example.com/products/100087.jpg",
    "aisle_id": 4,
    "aisle_name": "Dairy"
  },
  {
    "index": 56,
    "item_no_": 100092,
    "promotion_description": "Buy 1 Get 50% Off",
    "discount_amount": 2.25,
    "promotion_starting_date": "2024-05-15",
    "promotion_ending_date": "2024-06-15",
    "product_description": "Greek Yogurt",
    "product_description_ar": "زبادي يوناني",
    "unit_price": 4.5,
    "discounted_price": 2.25,
    "discount_percentage": 50.0,
    "image_url": "https://storage.example.com/products/100092.jpg",
    "aisle_id": 4,
    "aisle_name": "Dairy"
  }
]
```

#### 404 Not Found
```json
{
  "detail": "Aisle not found"
}
```

### Example Usage

```javascript
const aisleId = 4;

fetch(`https://api.duckycart.me/promotions/aisle/${aisleId}`, {
  method: "GET",
  headers: {
    "Authorization": "Bearer " + userToken
  }
})
  .then(response => {
    if (!response.ok) {
      throw new Error("Failed to retrieve promotions");
    }
    return response.json();
  })
  .then(promotions => {
    console.log("Promotions for aisle:", promotions);
    
    // Display promotions on the UI
    if (promotions.length > 0) {
      displayPromotionCards(promotions);
    } else {
      showNoPromotionsMessage();
    }
  })
  .catch(error => {
    console.error("Error retrieving promotions:", error);
  });
```

### When to Use
Call this API:
1. When a customer enters a new aisle
2. After updating a customer's location
3. When the customer explicitly requests to see current aisle promotions
4. On initial app load to show promotions for the current aisle

### UI Integration
Display promotion cards with:
- Product image
- Description in appropriate language
- Original price vs. discounted price
- Discount percentage
- Promotion validity period

---
