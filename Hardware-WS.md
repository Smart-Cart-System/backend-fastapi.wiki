# **Hardware WebSocket Communication Module Documentation**

## **WebSocket Endpoint**
- **URL**: `wss://api.duckycart.me:8000/ws/hardware/cart`
- **Protocol**: WebSocket
- **Description**: Real-time communication channel for hardware cart clients.

---

## **Server-to-Hardware Messages**

### **1. Session Start Command**
**Triggered When**: QR code is scanned and session is successfully created

**Message Format**:
```json
{
  "cart_id": 123,
  "command": "start_session",
  "session_id": 456
}
```

**Sent From**: 
- Function: `create_session()`
- Location: customer_session.py
- Timing: After session record is saved to database and cart status updated to `'in_use'`

---

### **2. Payment Created Command**
**Triggered When**: Payment is successfully generated and saved to database

**Message Format**:
```json
{
  "cart_id": 123,
  "command": "payment_created", 
  "session_id": 456
}
```

**Sent From**:
- Endpoint: `POST /payment/create-payment/{session_id}`
- Location: `routers/payment.py` (lines 81-85)
- Timing: After payment record is created and before client notification

**Code Context**:
```python
await notify_hardware_clients(
    cart_id=session.cart_id,
    command="payment_created",
    session_id=session_id
)
```

---

### **3. Session End Command** 
**Triggered When**: Session is finished after successful payment completion

**Message Format**:
```json
{
  "cart_id": 123,
  "command": "end_session",
  "session_id": 456
}
```

**Sent From**:
- Function: `finish_session()`
- Location: customer_session.py (lines 91-95)
- Timing: After session is deactivated, cart status changed to `'available'`, and analytics logged

**Code Context**:
```python
await notify_hardware_clients(
    cart_id=session.cart_id,
    command="end_session", 
    session_id=session_id
)
```

---

## **Message Delivery Flow**

### **Session Lifecycle Messages**
1. **QR Scan** → `start_session` command sent
2. **Shopping Period** → No WebSocket messages
3. **Payment Creation** → `payment_created` command sent  
4. **Payment Completion** → `end_session` command sent

### **WebSocket Function**
All messages are sent via:
```python
from services.websocket_service import notify_hardware_clients

await notify_hardware_clients(
    cart_id=int,      # Cart identifier
    command=str,      # Command type
    session_id=int    # Session identifier
)
```

---

## **Message Timing**

### **start_session**
- **Before**: Cart status = `'available'`
- **Trigger**: QR code validation successful
- **After**: Cart status = `'in_use'`, Session created, Message sent

### **payment_created**
- **Before**: Shopping complete, payment request initiated
- **Trigger**: Payment record saved successfully
- **After**: Payment URL generated, Hardware notified

### **end_session**
- **Before**: Payment processed successfully
- **Trigger**: `finish_session()` called
- **After**: Session deactivated, Cart available, Analytics logged

---

## **Hardware Expected Actions**

### **On `start_session`**
Hardware should initialize shopping mode (display activation, scanner ready, etc.)

### **On `payment_created`** 
Hardware should indicate payment is ready (show payment status, guide user to payment)

### **On `end_session`**
Hardware should return to idle state (cleanup, thank you message, reset systems)

---

## **WebSocket Connection Requirements**

### **Connection URL**
```
wss://api.duckycart.me:8000/ws/hardware/cart
```

### **Message Format**
- **Protocol**: JSON over WebSocket
- **Encoding**: UTF-8
- **Structure**: All messages contain `cart_id`, `command`, and `session_id` fields

### **Hardware Client Setup**
Hardware clients should:
1. Connect to WebSocket endpoint
2. Listen for incoming JSON messages
3. Parse `command` field to determine action
4. Use `cart_id` to verify message relevance
5. Use `session_id` for session tracking