## **Payment Module Documentation for Frontend**

### **Endpoints**

#### 1. **Create Payment**
- **URL**: `/payment/create-payment/{session_id}`
- **Method**: `POST`
- **Description**: Creates an online payment for a specific session.
- **Path Parameters**:
  - `session_id` (int): The ID of the session for which the payment is being created.
- **Response**:
  - **201 Created**: Payment created successfully.
  - **500 Internal Server Error**: Failed to create the payment.
- **Headers**:
  - `Location`: URL to retrieve the payment details.

#### 2. **Get Payment**
- **URL**: `/payment/get-payment/{session_id}`
- **Method**: `GET`
- **Description**: Retrieves the payment URL for a specific session.
- **Path Parameters**:
  - `session_id` (int): The ID of the session.
- **Response**:
  - **200 OK**: Returns the payment URL.
  - **404 Not Found**: Payment not found.

#### 3. **Payment Webhook**
- **URL**: `/payment/webhook`
- **Method**: `POST`
- **Description**: Handles payment callback notifications from the payment gateway.
- **Response**:
  - **200 OK**: Webhook processed successfully.
  - **404 Not Found**: Transaction ID not found.
  - **500 Internal Server Error**: Failed to process the webhook.

### **Schemas**

#### 1. **`PaymentRequest`**
- **Fields**:
  - `name` (str): The name of the payment.
  - `customer_name` (str): The customer's name.
  - `customer_email` (str): The customer's email.
  - `customer_mobile` (str): The customer's mobile number.
  - `amount` (float): The payment amount.
  - `currency` (str): The currency of the payment.
  - `redirect_url` (str): The URL to redirect after payment.
  - `callback_url` (str): The webhook URL for payment notifications.

#### 2. **`PaymentResponse`**
- **Fields**:
  - `success` (bool): Whether the payment was successful.
  - `payment_id` (str): The payment ID.
  - `payment_url` (str): The payment URL.
  - `message` (str): The response message.
  - `total_amount` (float): The total amount.
  - `transaction_status` (str): The transaction status.

#### 3. **`PaymentCallbackResponse`**
- **Fields**:
  - `message` (str): The callback message.
  - `payment_id` (str): The payment ID.
  - `total_amount` (float): The total amount.
  - `transaction_id` (str): The transaction ID.
  - `transaction_status` (str): The transaction status.
  - `updated_at` (str): The last update timestamp.

---

