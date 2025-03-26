Collecting workspace informationHere is the documentation for the provided files in your project:

---

## **File: payment.py**

### **Endpoints**

#### 1. **Create Payment**
- **URL**: `/payment/create-payment/{session_id}`
- **Method**: `POST`
- **Description**: Creates an online payment for a specific session.
- **Path Parameters**:
  - `session_id` (int): The ID of the session for which the payment is being created.
- **Request Body**:
  - Automatically generated from the session and user details.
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
- **Request Body**:
  - `PaymentCallbackResponse`: Contains details about the payment transaction.
- **Response**:
  - **200 OK**: Webhook processed successfully.
  - **404 Not Found**: Transaction ID not found.
  - **500 Internal Server Error**: Failed to process the webhook.

---

## **File: payment.py**

### **Functions**

#### 1. **`create_online_payment(payment_data: PaymentRequest) -> PaymentAPIResponse`**
- **Description**: Sends a request to the payment gateway to create an online payment.
- **Parameters**:
  - `payment_data` (PaymentRequest): The payment details.
- **Returns**:
  - `PaymentAPIResponse`: The response from the payment gateway.
- **Raises**:
  - `HTTPException`: If the payment gateway returns an error.

#### 2. **`create_payment_record(db: Session, payment_data: PaymentRequest, online_payment_response: PaymentAPIResponse, session_id: int, total_price: float)`**
- **Description**: Creates a payment record in the database.
- **Parameters**:
  - `db` (Session): The database session.
  - `payment_data` (PaymentRequest): The payment details.
  - `online_payment_response` (PaymentAPIResponse): The response from the payment gateway.
  - `session_id` (int): The session ID.
  - `total_price` (float): The total price of the cart.
- **Returns**:
  - `Payment`: The created payment record.
- **Raises**:
  - `HTTPException`: If the record creation fails.

#### 3. **`get_payment_by_session_id(db: Session, session_id: int) -> Payment`**
- **Description**: Retrieves a payment record by session ID.
- **Parameters**:
  - `db` (Session): The database session.
  - `session_id` (int): The session ID.
- **Returns**:
  - `Payment`: The payment record.

#### 4. **`get_payment_by_payment_id(db: Session, payment_id: str) -> Payment`**
- **Description**: Retrieves a payment record by payment ID.
- **Parameters**:
  - `db` (Session): The database session.
  - `payment_id` (str): The payment ID.
- **Returns**:
  - `Payment`: The payment record.

---

## **File: payment.py**

### **Schemas**

#### 1. **`Amount`**
- **Fields**:
  - `amount` (float): The payment amount.
  - `currency` (str): The currency of the payment.

#### 2. **`PaymentRequest`**
- **Fields**:
  - `name` (str): The name of the payment.
  - `customer_name` (str): The customer's name.
  - `customer_email` (EmailStr): The customer's email.
  - `allow_recurring_payments` (bool): Whether recurring payments are allowed.
  - `customer_mobile` (str): The customer's mobile number.
  - `cc_email` (EmailStr): The CC email address.
  - `amount` (Amount): The payment amount and currency.
  - `community_id` (str): The community ID.
  - `payment_methods` (List[str]): The allowed payment methods.
  - `vat_percentage` (float): The VAT percentage.
  - `expiry_date` (str): The payment expiry date.
  - `send_by_email` (bool): Whether to send the payment link by email.
  - `send_by_sms` (bool): Whether to send the payment link by SMS.
  - `redirect_url` (str): The URL to redirect after payment.
  - `callback_url` (str): The webhook URL for payment notifications.

#### 3. **`PaymentResponse`**
- **Fields**:
  - `success` (bool): Whether the payment was successful.
  - `merchant_id` (str): The merchant ID.
  - `payment_id` (str): The payment ID.
  - `payment_url` (str): The payment URL.
  - `message` (str): The response message.
  - `total_amount` (Optional[float]): The total amount.
  - `transaction_id` (Optional[str]): The transaction ID.
  - `transaction_status` (Optional[str]): The transaction status.
  - `total_amount_piasters` (Optional[float]): The total amount in piasters.

#### 4. **`PaymentCallbackResponse`**
- **Fields**:
  - `message` (str): The callback message.
  - `member_id` (Optional[str]): The member ID.
  - `payment_id` (str): The payment ID.
  - `merchant_id` (Optional[str]): The merchant ID.
  - `total_amount` (float): The total amount.
  - `transaction_id` (str): The transaction ID.
  - `transaction_status` (str): The transaction status.
  - `total_amount_piasters` (float): The total amount in piasters.
  - `updated_at` (Optional[datetime]): The last update timestamp.

#### 5. **`PaymentAPIResponse`**
- **Fields**:
  - `status` (PaymentAPIResponseStatus): The status of the API response.
  - `data` (PaymentAPIResponseData): The data of the API response.
  - `count` (Optional[int]): The count of items.
  - `next` (Optional[str]): The next page URL.
  - `previous` (Optional[str]): The previous page URL.

---

## **File: payment.py**

### **Models**

#### 1. **`PaymentStatusEnum`**
- **Values**:
  - `pending`: The payment is pending.
  - `successful`: The payment was successful.
  - `failed`: The payment failed.

#### 2. **`Payment`**
- **Fields**:
  - `id` (int): The primary key.
  - `session_id` (int): The session ID (foreign key).
  - `transaction_id` (str): The transaction ID (unique).
  - `payment_id` (str): The payment ID (unique).
  - `payment_url` (str): The payment URL.
  - `total_amount` (float): The total payment amount.
  - `transaction_status` (PaymentStatusEnum): The transaction status.
  - `retry_attempts` (int): The number of retry attempts.
  - `callback_data` (str): The raw callback data.
  - `created_at` (datetime): The creation timestamp.
  - `updated_at` (datetime): The last update timestamp.

---

This documentation provides an overview of the functionality and structure of the files in your payment module. It can be used as a reference for developers working on or integrating with this module.