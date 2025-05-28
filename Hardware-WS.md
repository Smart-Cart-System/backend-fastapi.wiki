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
- **Request Body**: QR token validation data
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

### **Hardware Commands Sent by Server**

#### 1. **Session Start Command**
```json
{
  "cart_id": 123,
  "command": "start_session",
  "session_id": 456
}
```
- **Triggered When**: New session is created via QR code scan
- **Hardware Action**: Initialize cart systems (display on, scanner active, welcome message)

#### 2. **Payment Created Command**
```json
{
  "cart_id": 123,
  "command": "payment_created",
  "session_id": 456
}
```
- **Triggered When**: Payment is successfully generated
- **Hardware Action**: Display payment status, show QR code or redirect user

#### 3. **Session End Command**
```json
{
  "cart_id": 123,
  "command": "end_session",
  "session_id": 456
}
```
- **Triggered When**: `finish_session()` is called after successful payment
- **Hardware Action**: Reset cart systems, display thank you message, return to idle state

### **Expected Hardware Client Messages**

#### 1. **Connection Handshake**
```json
{
  "cart_id": "unique-cart-uuid",
  "status": "connected"
}
```

#### 2. **Periodic Status Updates**
```json
{
  "cart_id": "unique-cart-uuid", 
  "status": "online",
  "ip": "192.168.1.100"
}
```

---

## **Session Lifecycle Flow**

### **1. Session Initialization**
```mermaid
QR Scan → Validate Token → Create Session → Notify Hardware ("start_session")
```

### **2. Shopping Phase**
```
Add Items → Update Cart → Continue Shopping
```

### **3. Payment Phase**
```
Create Payment → Notify Hardware ("payment_created") → Process Payment
```

### **4. Session Completion**
```
Payment Success → Finish Session → Notify Hardware ("end_session") → Cart Available
```

---

## **Data Schemas**

### **`CustomerSession`**
```python
{
  "session_id": int,
  "user_id": int,
  "cart_id": int,
  "is_active": bool,
  "created_at": datetime,
  "total_price": float,
  "duration_seconds": int
}
```

### **`SessionCreate`**
```python
{
  "user_id": int,
  "cart_id": int
}
```

---

## **Hardware Integration Guide**

### **WebSocket Connection Setup**
```python
# Connect to WebSocket
SERVER_URL = "wss://api.duckycart.me:8000/ws/cart"
CART_ID = "your-unique-cart-id"

async def connect():
    async with websockets.connect(SERVER_URL) as websocket:
        # Send connection handshake
        await websocket.send(json.dumps({
            "cart_id": CART_ID,
            "status": "connected"
        }))
```

### **Command Handlers Implementation**

#### **Start Session Handler**
```python
async def start_session():
    """Called when session begins"""
    # Hardware actions:
    # - Turn on display screen
    # - Activate barcode scanner
    # - Show welcome message
    # - Enable cart sensors
    print("[HARDWARE]: Session started - Cart ready for shopping")
```

#### **Payment Created Handler**
```python
async def payment_created():
    """Called when payment is generated"""
    # Hardware actions:
    # - Display payment QR code
    # - Show "Proceed to Payment" message
    # - Lock cart movement (optional)
    # - Play notification sound
    print("[HARDWARE]: Payment ready - Please complete payment")
```

#### **End Session Handler**
```python
async def end_session():
    """Called when session completes"""
    # Hardware actions:
    # - Display thank you message
    # - Turn off active systems
    # - Reset cart to idle state
    # - Clear display after delay
    print("[HARDWARE]: Session completed - Cart returning to idle")
```

### **Status Reporting**
```python
async def send_status(websocket):
    """Send periodic status updates"""
    while True:
        status = {
            "cart_id": CART_ID,
            "status": "online",  # online, offline, maintenance
            "ip": get_local_ip(),
            "battery_level": 85,  # optional
            "last_maintenance": "2025-05-29T10:00:00Z"  # optional
        }
        await websocket.send(json.dumps(status))
        await asyncio.sleep(30)  # Every 30 seconds
```

---

## **Error Handling**

### **Session Errors**
- **Session Not Found**: Returns 404 when session_id doesn't exist
- **Cart Unavailable**: Returns 400 when cart is already in use
- **Invalid QR Token**: Returns 400 for expired or malformed tokens

### **WebSocket Connection Errors**
```python
async def handle_connection_errors():
    while True:
        try:
            # WebSocket connection code
            pass
        except websockets.exceptions.ConnectionClosed:
            print("Connection lost - attempting reconnect...")
            await asyncio.sleep(5)
        except Exception as e:
            print(f"Unexpected error: {e}")
            await asyncio.sleep(3)
```

---

## **Security Features**

### **QR Token Validation**
- **Expiration**: 1 minute from generation
- **JWT Encryption**: Tokens are signed with `SECRET_KEY`
- **Single Use**: Tokens become invalid after successful session creation

### **Cart Status Protection**
- **Availability Check**: Prevents multiple sessions on same cart
- **Status Tracking**: `'available'`, `'in_use'`, `'maintenance'`
- **Automatic Cleanup**: Cart returns to available after session ends

---

## **Logging & Analytics**

### **Session Events Logged**
1. **SESSION_START**: User begins shopping
2. **SESSION_END**: User completes purchase
3. **Session Duration**: Time spent shopping
4. **Item Count**: Number of items purchased
5. **Total Price**: Final transaction amount

### **Hardware Events**
- Connection status changes
- Command execution confirmations
- Error conditions and recovery

---

## **Testing & Development**

### **Manual WebSocket Testing**
```bash
# Test WebSocket connection
websocat ws://localhost:8000/ws/cart

# Send test message
{"cart_id": "test-cart-123", "status": "connected"}
```

### **Session Testing Endpoints**
```bash
# Create test session
curl -X POST "http://localhost:8000/session/qr-create" \
  -H "Content-Type: application/json" \
  -d '{"token": "test-qr-token", "user_id": 1}'

# Finish session (triggers end_session command)
curl -X POST "http://localhost:8000/session/123/finish"
```

---

## **Best Practices for Hardware Developers**

### **Connection Management**
- Implement automatic reconnection with exponential backoff
- Send regular heartbeat/status messages
- Handle graceful disconnection scenarios

### **Command Processing**
- Validate all incoming commands before execution
- Implement command acknowledgment responses
- Log all hardware state changes

### **Error Recovery**
- Maintain local state cache for offline scenarios
- Implement hardware self-diagnostics
- Report system health via status messages

### **User Experience**
- Provide clear visual/audio feedback for each command
- Implement timeout handling for user interactions
- Ensure smooth transitions between session states