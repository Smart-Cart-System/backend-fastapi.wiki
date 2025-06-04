## Overview

The Product Recommendations API provides personalized product suggestions for users. In the current implementation, it returns random products, but it's designed to be extended with more sophisticated recommendation algorithms.

## Endpoints

### 1. Get Product Suggestions

#### URL
```
GET /products/suggestions/{user_id}
```

#### Description
Retrieves personalized product suggestions for a specific user. Users can only access their own suggestions, while admin users can access suggestions for any user.

#### Path Parameters
- `user_id` (int): The ID of the user to get suggestions for

#### Query Parameters
- `count` (int, optional): Number of products to suggest (min: 3, max: 10, default: 8)

#### Headers
```
Authorization: Bearer TOKEN
```

#### Response
**200 OK**: Returns a list of suggested products
```json
{
  "products": [
    {
      "item_no_": 100087,
      "description": "Organic Milk",
      "description_ar": "حليب عضوي",
      "unit_price": 8.50,
      "barcode": 6223000110324,
      "image_url": "https://storage.example.com/products/100087.jpg",
      "product_size": "1L"
    },
    {
      "item_no_": 100092,
      "description": "Greek Yogurt",
      "description_ar": "زبادي يوناني",
      "unit_price": 4.50,
      "barcode": 6223000110355,
      "image_url": "https://storage.example.com/products/100092.jpg",
      "product_size": "500g"
    }
    // More products...
  ],
  "count": 8
}
```

**401 Unauthorized**: When trying to access suggestions for another user without admin privileges
```json
{
  "detail": "Unauthorized: You can only access your own product suggestions"
}
```

**401 Unauthorized**: Invalid or expired token
```json
{
  "detail": "Could not validate credentials"
}
```

## Schemas

### 1. SuggestedProductsResponse
Fields:
- `products` (array): List of product objects
- `count` (int): Number of products returned

### 2. Product
Fields:
- `item_no_` (int): Product identifier
- `description` (str): Product name/description in English
- `description_ar` (str, optional): Product name/description in Arabic
- `unit_price` (float): Product price
- `barcode` (int): Product barcode number
- `image_url` (str, optional): URL to product image
- `product_size` (str, optional): Size/quantity information

## Frontend Integration Guide

### Fetching Suggestions

```javascript
// Get product suggestions for the current user
const userId = localStorage.getItem('user_id');
const count = 8; // Number of suggestions to get

fetch(`/products/suggestions/${userId}?count=${count}`, {
  method: 'GET',
  headers: {
    'Authorization': `Bearer ${localStorage.getItem('access_token')}`
  }
})
.then(response => {
  if (!response.ok) {
    throw new Error(`Error: ${response.status}`);
  }
  return response.json();
})
.then(data => {
  // Process and display suggested products
  displaySuggestions(data.products);
})
.catch(error => {
  console.error('Failed to fetch product suggestions:', error);
});
```

### Displaying Suggestions

```javascript
function displaySuggestions(products) {
  const suggestionContainer = document.getElementById('suggestion-container');
  suggestionContainer.innerHTML = '';
  
  products.forEach(product => {
    // Create product card
    const card = document.createElement('div');
    card.className = 'product-card';
    
    // Add product image
    const img = document.createElement('img');
    img.src = product.image_url || 'default-product.jpg';
    img.alt = product.description;
    card.appendChild(img);
    
    // Add product details
    const details = document.createElement('div');
    details.className = 'product-details';
    
    const name = document.createElement('h3');
    name.textContent = product.description;
    details.appendChild(name);
    
    const price = document.createElement('p');
    price.textContent = `$${product.unit_price.toFixed(2)}`;
    price.className = 'product-price';
    details.appendChild(price);
    
    const addButton = document.createElement('button');
    addButton.textContent = 'Add to Cart';
    addButton.onclick = () => addToCart(product.item_no_);
    details.appendChild(addButton);
    
    card.appendChild(details);
    suggestionContainer.appendChild(card);
  });
}
```

## Best Practices

### Performance Optimization
- Cache suggestions for short periods to improve response times
- Implement pagination if displaying many products
- Lazy-load product images for better performance

### User Experience
- Refresh suggestions periodically to keep content fresh
- Allow users to dismiss or mark suggestions as "not interested"
- Show "loading" indicators while fetching suggestions

### Error Handling
- Handle token expiration by refreshing or redirecting to login
- Display friendly error messages if suggestions can't be loaded
- Provide fallback content if no suggestions are available

### Data Usage
- Use the provided bilingual descriptions based on user preferences
- Display prices in the appropriate currency format
- Show product sizes to help with purchasing decisions

### Admin Use Case
For admin users building dashboards:
```javascript
// Admin can get suggestions for any user
function getUserSuggestions(userId) {
  return fetch(`/products/suggestions/${userId}?count=8`, {
    headers: {
      'Authorization': `Bearer ${adminToken}`
    }
  })
  .then(response => response.json());
}
```

## Future Enhancements
The current API returns random products, but future versions will include:

1. Personalized suggestions based on purchase history
2. Category-based recommendations
3. "Frequently bought together" suggestions
4. Seasonal and promotional recommendations
5. Popularity-based suggestions