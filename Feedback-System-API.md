## Overview
The Feedback System API allows customers to provide feedback about their shopping experience through a two-step process: first selecting a satisfaction level (sad, neutral, happy), then providing specific feedback based on their selection.

## Endpoint: Get Available Feedback Items

### URL
```
GET /feedback/items
```

### Description
Retrieves the available feedback options that customers can select. These items are pre-defined in the system and categorized by satisfaction level.

### Query Parameters
- `category` (optional): Filter feedback items by category (`sad`, `neutral`, or `happy`)

### Headers
- `Authorization: Bearer TOKEN`

### Response
#### 200 OK
Returns an array of feedback item options.

```json
[
  {
    "id": 1,
    "text": "I had trouble finding items.",
    "category": "sad"
  },
  {
    "id": 2,
    "text": "The cart was slow or unresponsive.",
    "category": "sad"
  },
  {
    "id": 8,
    "text": "Faster response from the cart.",
    "category": "neutral"
  },
  {
    "id": 12,
    "text": "It saved me time during shopping.",
    "category": "happy"
  }
]
```

### Example Usage

```javascript
// Get all feedback items
fetch("https://api.duckycart.me/feedback/items", {
  method: "GET",
  headers: {
    "Authorization": "Bearer " + userToken
  }
})
  .then(response => response.json())
  .then(items => {
    console.log("All feedback items:", items);
  });

// Get category-specific feedback items
const category = "happy"; // or "sad" or "neutral"
fetch(`https://api.duckycart.me/feedback/items?category=${category}`, {
  method: "GET",
  headers: {
    "Authorization": "Bearer " + userToken
  }
})
  .then(response => response.json())
  .then(items => {
    console.log(`${category} feedback items:`, items);
    // Display checkboxes for these items
    displayFeedbackOptions(items);
  });
```

### When to Use
Call this API:
1. After the customer selects a satisfaction level (sad, neutral, happy)
2. To load all possible feedback options for the feedback UI
3. When implementing the second step of the feedback flow

### UI Integration
Use this data to:
- Display checkboxes for the appropriate category after emoji selection
- Pre-populate feedback options based on satisfaction level
- Dynamically adjust the UI based on available feedback items

## Endpoint: Submit Feedback

### URL
```
POST /feedback/
```

### Description
Submits the customer's feedback including their satisfaction level, selected feedback items, and any additional comments.

### Request Body
```json
{
  "session_id": 35,
  "satisfaction": "happy",
  "selected_item_ids": [12, 14, 15],
  "additional_comments": "I really enjoyed using the smart cart. It helped me find products on sale."
}
```

- `session_id` (int): The ID of the customer's shopping session
- `satisfaction` (string): The customer's overall satisfaction level (`sad`, `neutral`, or `happy`)
- `selected_item_ids` (array): IDs of the selected feedback items
- `additional_comments` (string, optional): Any additional comments provided by the customer

### Headers
- `Authorization: Bearer TOKEN`

### Response
#### 201 Created
Returns the created feedback record with details.

```json
{
  "id": 42,
  "session_id": 35,
  "satisfaction": "happy",
  "additional_comments": "I really enjoyed using the smart cart. It helped me find products on sale.",
  "created_at": "2024-05-28T15:30:45",
  "selected_items": [
    {
      "id": 12,
      "text": "It saved me time during shopping.",
      "category": "happy"
    },
    {
      "id": 14,
      "text": "The screen and interface were easy to use.",
      "category": "happy"
    },
    {
      "id": 15,
      "text": "It was fun and innovative to use.",
      "category": "happy"
    }
  ]
}
```

#### 400 Bad Request
```json
{
  "detail": "Feedback already exists for this session"
}
```

#### 403 Forbidden
```json
{
  "detail": "You are not authorized to submit feedback for this session"
}
```

### Example Usage

```javascript
const sessionId = 35;
const satisfaction = "happy"; // "sad", "neutral", or "happy"
const selectedItemIds = [12, 14, 15]; // IDs from the feedback items endpoint
const comments = "I really enjoyed using the smart cart. It helped me find products on sale.";

fetch("https://api.duckycart.me/feedback/", {
  method: "POST",
  headers: {
    "Authorization": "Bearer " + userToken,
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    session_id: sessionId,
    satisfaction: satisfaction,
    selected_item_ids: selectedItemIds,
    additional_comments: comments
  })
})
  .then(response => {
    if (!response.ok) {
      throw new Error("Failed to submit feedback");
    }
    return response.json();
  })
  .then(feedbackData => {
    console.log("Feedback submitted:", feedbackData);
    // Show thank you message
    displayThankYouMessage();
  })
  .catch(error => {
    console.error("Error submitting feedback:", error);
  });
```

### When to Use
Call this API:
1. After the customer completes both steps of the feedback process
2. When the customer submits their final feedback
3. At the end of the shopping session

### UI Integration
Implement a two-step feedback flow:
1. First screen: Show three emoji options (sad, neutral, happy)
2. Second screen: Show checkboxes with relevant feedback items based on selection
3. Add an optional text field for additional comments
4. Submit button that calls this API

## Endpoint: Get Feedback for a Session

### URL
```
GET /feedback/session/{session_id}
```

### Description
Retrieves previously submitted feedback for a specific shopping session. This can be used to display the customer's feedback history or to check if feedback has already been submitted.

### Path Parameters
- `session_id` (int): The ID of the shopping session.

### Headers
- `Authorization: Bearer TOKEN`

### Response
#### 200 OK
Returns the feedback record for the specified session.

```json
{
  "id": 42,
  "session_id": 35,
  "satisfaction": "happy",
  "additional_comments": "I really enjoyed using the smart cart. It helped me find products on sale.",
  "created_at": "2024-05-28T15:30:45",
  "selected_items": [
    {
      "id": 12,
      "text": "It saved me time during shopping.",
      "category": "happy"
    },
    {
      "id": 14,
      "text": "The screen and interface were easy to use.",
      "category": "happy"
    },
    {
      "id": 15,
      "text": "It was fun and innovative to use.",
      "category": "happy"
    }
  ]
}
```

#### 404 Not Found
```json
{
  "detail": "No feedback found for this session"
}
```

### Example Usage

```javascript
const sessionId = 35;

fetch(`https://api.duckycart.me/feedback/session/${sessionId}`, {
  method: "GET",
  headers: {
    "Authorization": "Bearer " + userToken
  }
})
  .then(response => {
    if (response.status === 404) {
      // No feedback exists yet, show feedback form
      showFeedbackForm();
      return null;
    }
    if (!response.ok) {
      throw new Error("Failed to retrieve feedback");
    }
    return response.json();
  })
  .then(feedbackData => {
    if (feedbackData) {
      console.log("Existing feedback:", feedbackData);
      // Show previously submitted feedback
      displayExistingFeedback(feedbackData);
    }
  })
  .catch(error => {
    console.error("Error retrieving feedback:", error);
  });
```

### When to Use
Call this API:
1. Before showing the feedback form to check if feedback was already submitted
2. When viewing order history or past shopping sessions
3. When a customer wants to see their previous feedback

### UI Integration
Use this endpoint to:
- Prevent duplicate feedback submissions
- Show a "Thank you for your previous feedback" message
- Display the customer's feedback history

## Complete Implementation Flow

### Feedback Collection Flow

1. At the end of a shopping session, display the feedback screen:
   ```javascript
   function showFeedbackScreen(sessionId) {
     // First check if feedback already exists
     fetch(`https://api.duckycart.me/feedback/session/${sessionId}`, {
       headers: { "Authorization": "Bearer " + userToken }
     })
     .then(response => {
       if (response.status === 404) {
         // No feedback exists yet, show emoji selection
         showEmojiSelection();
         return null;
       }
       if (!response.ok) {
         throw new Error("Error checking feedback status");
       }
       return response.json();
     })
     .then(feedbackData => {
       if (feedbackData) {
         // Feedback already submitted
         showThankYouScreen("You've already provided feedback for this session.");
       }
     });
   }

   function showEmojiSelection() {
     // Display the three emoji options
     // When an emoji is clicked, call handleEmojiSelection(category)
   }

   function handleEmojiSelection(category) {
     // Fetch feedback items for the selected category
     fetch(`https://api.duckycart.me/feedback/items?category=${category}`, {
       headers: { "Authorization": "Bearer " + userToken }
     })
     .then(response => response.json())
     .then(items => {
       // Store the selected category
       selectedCategory = category;
       // Show checkboxes for the items
       showFeedbackItems(items);
     });
   }

   function submitFeedback() {
     // Get selected item IDs from checkboxes
     const selectedItemIds = getSelectedItemIds();
     const comments = document.getElementById("commentsField").value;
     
     fetch("https://api.duckycart.me/feedback/", {
       method: "POST",
       headers: {
         "Authorization": "Bearer " + userToken,
         "Content-Type": "application/json"
       },
       body: JSON.stringify({
         session_id: currentSessionId,
         satisfaction: selectedCategory,
         selected_item_ids: selectedItemIds,
         additional_comments: comments
       })
     })
     .then(response => {
       if (!response.ok) {
         throw new Error("Failed to submit feedback");
       }
       return response.json();
     })
     .then(() => {
       showThankYouScreen("Thank you for your feedback!");
     });
   }
   ```