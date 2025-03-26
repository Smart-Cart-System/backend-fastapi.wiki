Collecting workspace informationHere is the documentation for the `get_qr` and `scan_qr_code` endpoints, tailored for the front-end team:

---

## **Endpoint: Get QR Code**

### **URL**
```
GET /customer-session/qr/{cart_id}
```

### **Description**
Generates a QR code for a specific cart. The QR code contains an encoded token that can be scanned to initiate a customer session.

### **Path Parameters**
- `cart_id` (int): The unique identifier of the cart.

### **Response**
- **200 OK**: Returns the QR code as a PNG image.
- **404 Not Found**: If the cart with the given `cart_id` does not exist.

### **Headers**
- `Content-Type`: `image/png`

### **Example Usage**
```javascript
const cartId = 123; // Replace with the actual cart ID
fetch(`http://<your-server-address>/customer-session/qr/${cartId}`)
  .then(response => {
    if (!response.ok) {
      throw new Error("Failed to fetch QR code");
    }
    return response.blob();
  })
  .then(blob => {
    const qrCodeUrl = URL.createObjectURL(blob);
    document.getElementById("qrCodeImage").src = qrCodeUrl;
  })
  .catch(error => {
    console.error("Error fetching QR code:", error);
  });
```

---


