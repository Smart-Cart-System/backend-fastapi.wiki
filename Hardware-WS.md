# **Customer Session & Hardware WebSocket Module Documentation**

## **Overview**
This module manages customer shopping sessions and provides real-time hardware communication via WebSocket connections. It handles session lifecycle, cart management, and hardware notifications for connected shopping carts.

---

## **Customer Session Endpoints**

### **Session Management**

#### 1. **Create Session from QR Code**
- **URL**: `/session/qr-create`
- **Method**: `POST`
- **Description**: Creates a new shopping session by scanning a QR code token.
- **Request Body**: 
  ```json
  {
    "token": "jwt-qr-token",
    "user_id": 123
  }
  ```
- **Response**:
  - **201 Created**: Session created successfully
  - **400 Bad Request**: Invalid QR token or cart unavailable
  - **404 Not Found**: Cart not found

#### 2. **Get Session Details**
- **URL**: `/session/{session_id}`
- **Method**: `GET`
- **Description**: Retrieves session information and status.
- **Response**: Returns `CustomerSession` object with cart and user details.

#### 3. **Finish Session**
- **URL**: `/session/{session_id}/finish`
- **Method**: `POST`
- **Description**: Ends active session, updates cart status, and triggers hardware cleanup.
- **Automatic Actions**:
  - Sets session `is_active = False`
  - Changes cart status to `'available'`
  - Logs session duration and statistics
  - **Sends WebSocket notification to hardware**

---

## **Hardware WebSocket Communication**

### **WebSocket Endpoint**
- **URL**: `wss://api.duckycart.me:8000/ws/cart`
- **Protocol**: WebSocket
- **Description**: Real-time communication channel for hardware cart clients.

### **Server-to-Hardware Commands**

#### 1. **Session Start Command**
```json
{
  "cart_id": 123,
  "command": "start_session",
  "session_id": 456
}
```
- **Triggered When**: New session is created via QR code scan
- **Sent From**: `create_session()` function after successful session creation

#### 2. **Payment Created Command**
```json
{
  "cart_id": 123,
  "command": "payment_created",
  "session_id": 456
}
```
- **Triggered When**: Payment is successfully generated in `/payment/create-payment/{session_id}`
- **Sent From**: Payment creation endpoint after payment record is saved

#### 3. **Session End Command**
```json
{
  "cart_id": 123,
  "command": "end_session",
  "session_id": 456
}
```
- **Triggered When**: `finish_session()` is called after successful payment
- **Sent From**: `finish_session()` function after session cleanup

---

## **Session Lifecycle Flow**

### **1. Session Initialization**
```
QR Scan → Validate Token → Create Session → Update Cart Status → Log Event → Notify Hardware
```

### **2. Shopping Phase**
```
Add Items to Cart → Continue Shopping → Real-time Updates
```

### **3. Payment Phase**
```
Create Payment → Save Payment Record → Notify Hardware → Process Payment
```

### **4. Session Completion**
```
Payment Success → finish_session() → Update Cart Status → Log Analytics → Notify Hardware
```

---

## **Backend Functions**

### **Session Management Functions**

#### **`create_session(db: Session, session: SessionCreate)`**
- Creates new customer session
- Updates cart status to `'in_use'`
- Logs session start event
- Returns `CustomerSession` object

#### **`get_session(db: Session, session_id: int)`**
- Retrieves session by session ID
- Returns `CustomerSession` or `None`

#### **`get_active_session_by_user(db: Session, user_id: int)`**
- Finds active session for specific user
- Prevents multiple active sessions per user

#### **`get_active_session_by_cart(db: Session, cart_id: int)`**
- Finds active session for specific cart
- Prevents multiple sessions on same cart

#### **`finish_session(db: Session, session_id: int)`**
- Deactivates session (`is_active = False`)
- Updates cart status to `'available'`
- Calculates session duration and analytics
- Logs session completion event
- **Sends `end_session` command to hardware via WebSocket**

### **QR Code Management**

#### **`generate_qr(data: str) → str`**
- Creates JWT token for cart QR code
- **Expiration**: 1 minute from generation
- **Secret Key**: `"DuckyCart_2025_V1"`
- Returns encoded JWT token

#### **`validate_qr_token(token: str) → str|None`**
- Validates JWT token from QR scan
- Returns cart ID if valid, `None` if expired/invalid
- Handles token expiration and signature validation

#### **`create_session_from_qr(db: Session, cart_id: int, user_id: int, token: str)`**
- Validates cart availability
- Creates session if cart is available
- Returns `(session, error_message)` tuple

---

## **Data Schemas**

### **`CustomerSession` Model**
```python
{
  "session_id": int,           # Primary key
  "user_id": int,             # Foreign key to users
  "cart_id": int,             # Foreign key to carts  
  "is_active": bool,          # Session status
  "created_at": datetime,     # Session start time
  "updated_at": datetime      # Last modification
}
```

### **`SessionCreate` Schema**
```python
{
  "user_id": int,
  "cart_id": int
}
```

### **`SessionUpdate` Schema**
```python
{
  "is_active": bool
}
```

---

## **WebSocket Service Integration**

### **`notify_hardware_clients()` Function**
Located in `services.websocket_service`

#### **Usage in Session Flow**
```python
# Called during session creation
await notify_hardware_clients(
    cart_id=session.cart_id,
    command="start_session", 
    session_id=session.session_id
)

# Called during payment creation
await notify_hardware_clients(
    cart_id=session.cart_id,
    command="payment_created",
    session_id=session_id
)

# Called during session completion
await notify_hardware_clients(
    cart_id=session.cart_id,
    command="end_session",
    session_id=session_id
)
```

---

## **Logging & Analytics**

### **Session Events Tracked**
Using `LoggingService` for comprehensive analytics:

#### **SESSION_START Event**
```python
logging_service.log_session_activity(
    event_type=SessionEventType.SESSION_START,
    session_id=db_session.session_id,
    user_id=session.user_id,
    cart_id=session.cart_id,
    additional_data={
        "cart_status": "in_use",
        "session_created": True
    }
)
```

#### **SESSION_END Event**
```python
logging_service.log_session_activity(
    event_type=SessionEventType.SESSION_END,
    session_id=session_id,
    user_id=session.user_id,
    cart_id=session.cart_id,
    total_price=total_price,
    duration_seconds=duration_seconds,
    additional_data={
        "item_count": item_count,
        "cart_status": "available", 
        "session_finished": True
    }
)
```

### **Analytics Data Captured**
- **Session Duration**: Calculated from `created_at` to completion
- **Total Price**: Final cart value
- **Item Count**: Number of items purchased
- **Cart Status Changes**: Tracks availability state transitions

---

## **Cart Status Management**

### **Status Values**
- **`'available'`**: Cart ready for new session
- **`'in_use'`**: Cart currently assigned to active session
- **`'maintenance'`**: Cart offline for service

### **Status Flow**
```
available → in_use (session creation)
in_use → available (session completion)
```

### **Protection Logic**
- Cart availability checked before session creation
- Prevents multiple active sessions on same cart
- Automatic status reset when session ends

---

## **Error Handling**

### **QR Token Validation Errors**
```python
# Expired token
jwt.ExpiredSignatureError → Returns None

# Invalid token format  
jwt.InvalidTokenError → Returns None

# Missing cart
Cart not found → "Cart not found"

# Cart unavailable
Cart status != 'available' → "Cart is not available (current status: {status})"
```

### **Session Management Errors**
- **Session Not Found**: `finish_session()` returns `False`
- **Duration Calculation**: Graceful handling of missing `created_at`
- **Cart Status Update**: Validates cart exists before status change

---

## **Security Features**

### **QR Token Security**
- **JWT Encryption**: Signed with `SECRET_KEY`
- **Short Expiration**: 1 minute validity window
- **Tamper Protection**: Invalid signature detection
- **Single Use**: Tokens become invalid after session creation

### **Session Isolation**
- **User Limitation**: One active session per user
- **Cart Exclusivity**: One session per cart at a time
- **Status Validation**: Prevents session creation on unavailable carts

---

## **API Testing Examples**

### **Create Session from QR**
```bash
curl -X POST "http://localhost:8000/session/qr-create" \
  -H "Content-Type: application/json" \
  -d '{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
    "user_id": 123
  }'
```

### **Get Session Details**
```bash
curl -X GET "http://localhost:8000/session/456" \
  -H "Authorization: Bearer {access_token}"
```

### **Finish Session**
```bash
curl -X POST "http://localhost:8000/session/456/finish" \
  -H "Authorization: Bearer {access_token}"
```

---

## **Database Relationships**

### **Foreign Key Relationships**
- `CustomerSession.user_id` → `User.id`
- `CustomerSession.cart_id` → `Cart.cart_id`
- Session links user and cart for duration of shopping

### **Cascade Behavior**
- Session completion doesn't delete cart or user
- Cart status reset enables reuse
- Session history preserved for analytics