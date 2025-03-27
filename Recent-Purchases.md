# API Documentation: User Sessions Endpoint

## Endpoint Details

- **URL**: `/user/sessions/{user_id}`
- **Method**: `GET`
- **Description**: Retrieves all sessions for a specific user with detailed cart information
- **Tags**: `user`

## Authentication

While not explicitly required in the endpoint definition, authentication is likely required based on the imports (`get_current_user`). Frontend should include:
- **Header**: `Authorization: Bearer {token}`

## Request Parameters

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `user_id` | integer | Yes | The ID of the user whose sessions are being retrieved |

## Response Structure

The response follows the `RecentSessionsResponse` schema, which contains an array of session details.

### Response Model

```typescript
interface RecentSessionsResponse {
  sessions: SessionDetailsResponse[];
}

interface SessionDetailsResponse {
  session_id: number;
  created_at: string;  // ISO 8601 format datetime
  items: CartItemResponse[];
  total_price: number;
  item_count: number;
}

interface CartItemResponse {
  session_id: number;
  item_id: number;
  quantity: number;
  saved_weight: number | null;
  product: {
    item_no_: string;
    description: string;
    description_ar: string;
    unit_price: number;
    product_size: string;
    barcode: string;
    image_url: string;
  } | null;
}
```

## Example Responses

### Success Response (200 OK)

```json
{
  "sessions": [
    {
      "session_id": 123,
      "created_at": "2025-03-27T12:34:56.789Z",
      "items": [
        {
          "session_id": 123,
          "item_id": 456,
          "quantity": 2,
          "saved_weight": 0.5,
          "product": {
            "item_no_": "P12345",
            "description": "Organic Apples",
            "description_ar": "تفاح عضوي",
            "unit_price": 10.99,
            "product_size": "1 kg",
            "barcode": "1234567890123",
            "image_url": "https://example.com/images/organic-apples.jpg"
          }
        },
        {
          "session_id": 123,
          "item_id": 457,
          "quantity": 1,
          "saved_weight": null,
          "product": {
            "item_no_": "P67890",
            "description": "Whole Grain Bread",
            "description_ar": "خبز الحبوب الكاملة",
            "unit_price": 5.49,
            "product_size": "450g",
            "barcode": "9876543210123",
            "image_url": "https://example.com/images/whole-grain-bread.jpg"
          }
        }
      ],
      "total_price": 27.47,
      "item_count": 2
    },
    {
      "session_id": 124,
      "created_at": "2025-03-26T09:15:30.123Z",
      "items": [
        {
          "session_id": 124,
          "item_id": 789,
          "quantity": 3,
          "saved_weight": null,
          "product": {
            "item_no_": "P24680",
            "description": "Milk",
            "description_ar": "حليب",
            "unit_price": 3.99,
            "product_size": "1L",
            "barcode": "5432167890123",
            "image_url": "https://example.com/images/milk.jpg"
          }
        }
      ],
      "total_price": 11.97,
      "item_count": 1
    }
  ]
}
```

### Error Responses

#### 404 Not Found
Returned when no sessions are found for the specified user.

```json
{
  "detail": "No recent sessions found"
}
```

#### 401 Unauthorized
Returned when authentication fails or is missing.

```json
{
  "detail": "Not authenticated"
}
```

#### 500 Internal Server Error
Returned when an unexpected server error occurs.

## Integration Notes for Frontend Developers

1. **Authentication**: Always include a valid JWT token in the Authorization header.
2. **Session History**: This endpoint returns all sessions for a user, making it suitable for displaying shopping history.
3. **Rendering Products**:
   - The `items` array contains all products in a session
   - Each item has complete product details in the `product` object
   - The `product` field could be `null` if the product data is not available
4. **Cart Totals**:
   - Use `total_price` for displaying the cart subtotal
   - Use `item_count` for displaying the number of items in the cart
5. **Empty State Handling**: If a user has no sessions, handle the 404 response gracefully in the UI.
6. **Image Rendering**: Product images are available in the `image_url` field within each product.
7. **Multilingual Support**: Product descriptions are available in both English (`description`) and Arabic (`description_ar`).

## Pagination

This endpoint currently does not support pagination. All sessions are returned in a single request.

## Use Cases

- Display user's shopping history
- Show detailed information about past purchases
- Calculate spending analytics for the user
- Implement re-order functionality from previous sessions

## Additional Notes

- Session cart items are grouped by session ID
- Cart items include both quantity-based items and weight-based items (`saved_weight`)
- All monetary values are in the default currency (presumably EGP)