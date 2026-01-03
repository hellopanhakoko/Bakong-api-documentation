# KHQR Payment API Documentation

![KHQR Logo](https://img.shields.io/badge/KHQR-Payment%20API-blue)
![Version](https://img.shields.io/badge/version-1.0.0-green)
![License](https://img.shields.io/badge/license-MIT-orange)

A simple and powerful API for creating and managing Bakong KHQR payments in Cambodia.

## 📚 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)
- [Usage Examples](#usage-examples)
- [Response Formats](#response-formats)
- [Error Handling](#error-handling)
- [Contributing](#contributing)
- [Support](#support)
- [License](#license)

## 🎯 Overview

This API provides a straightforward way to integrate Bakong KHQR payment functionality into your applications. Generate QR codes for payments and check their status in real-time.

**Base URL:** `https://bakongapi-dev.shop`

## ✨ Features

- 🔐 Simple authentication with Bakong ID
- 💳 Generate KHQR payment QR codes
- 🔍 Check payment status in real-time
- ⏱️ 15-minute QR code expiration
- 🌐 RESTful API design
- 📱 Mobile-friendly QR codes

## 🚀 Getting Started

### Prerequisites

- A valid Bakong account ID
- Basic knowledge of HTTP requests
- Your preferred programming language (JavaScript, Python, etc.)

### Quick Start

1. Obtain your Bakong account ID
2. Use the API endpoints to create QR codes
3. Check payment status using the returned MD5 hash

## 📡 API Endpoints

### 1. Create KHQR Payment

**Endpoint:** `GET /api/khqr/create`

Generate a new KHQR payment QR code.

#### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `bakong_id` | string | ✅ Yes | Your Bakong account ID |
| `merchantname` | string | ✅ Yes | Name of the merchant |
| `amount` | number | ✅ Yes | Payment amount in USD |

#### Example Request

```bash
GET https://bakongapi-dev.shop/api/khqr/create?bakong_id=your_bakong_id&merchantname=My%20Store&amount=10.50
```

#### Success Response

```json
{
  "bakong_qr": "https://bakongapi-dev.shop/bakong-qr?md5=db0aee0919bfcedce6efe32b773e10f3",
  "md5": "db0aee0919bfcedce6efe32b773e10f3",
  "khqrString": "00020101021230820016KHQR..."
}
```

### 2. Check Payment Status

**Endpoint:** `GET /api/khqr/check`

Check the status of a KHQR payment.

#### Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `md5` | string | ✅ Yes | MD5 hash from create response |
| `bakong_id` | string | ✅ Yes | Your Bakong account ID |

#### Example Request

```bash
GET https://bakongapi-dev.shop/api/khqr/check?md5=db0aee0919bfcedce6efe32b773e10f3&bakong_id=your_bakong_id
```

#### Success Response

```json
{
  "success": true,
  "status": "PAID",
  "bakong_id": "your_bakong_id",
  "amount": 10.5
}
```

#### Status Values

- `PENDING` - Waiting for payment
- `PAID` - Payment completed successfully
- `EXPIRED` - QR code has expired (after 15 minutes)

## 💻 Usage Examples

### JavaScript (Fetch API)

```javascript
// Create KHQR Payment
const bakongId = "your_bakong_id";
const merchantName = "My Store";
const amount = 10.50;

fetch(`https://bakongapi-dev.shop/api/khqr/create?bakong_id=${bakongId}&merchantname=${merchantName}&amount=${amount}`)
  .then(response => response.json())
  .then(data => {
    console.log("QR Code:", data.bakong_qr);
    console.log("MD5:", data.md5);
    
    // Store MD5 for checking status later
    const md5Hash = data.md5;
    
    // Check payment status
    return fetch(`https://bakongapi-dev.shop/api/khqr/check?md5=${md5Hash}&bakong_id=${bakongId}`);
  })
  .then(response => response.json())
  .then(data => {
    console.log("Payment Status:", data.status);
  })
  .catch(error => console.error("Error:", error));
```

### Python (Requests)

```python
import requests
import time

# Create KHQR Payment
params = {
    "bakong_id": "your_bakong_id",
    "merchantname": "My Store",
    "amount": 10.50
}

response = requests.get("https://bakongapi-dev.shop/api/khqr/create", params=params)
data = response.json()

print(f"QR Code: {data['bakong_qr']}")
md5_hash = data['md5']

# Poll for payment status
while True:
    check_params = {
        "md5": md5_hash,
        "bakong_id": "your_bakong_id"
    }
    
    status_response = requests.get("https://bakongapi-dev.shop/api/khqr/check", params=check_params)
    status_data = status_response.json()
    
    if status_data["status"] == "PAID":
        print("✅ Payment received!")
        break
    elif status_data["status"] == "EXPIRED":
        print("❌ QR Code expired")
        break
    else:
        print("⏳ Waiting for payment...")
        time.sleep(5)  # Check every 5 seconds
```

### cURL

```bash
# Create QR Code
curl -X GET "https://bakongapi-dev.shop/api/khqr/create?bakong_id=your_bakong_id&merchantname=My%20Store&amount=10.50"

# Check Payment Status
curl -X GET "https://bakongapi-dev.shop/api/khqr/check?md5=db0aee0919bfcedce6efe32b773e10f3&bakong_id=your_bakong_id"
```

### Node.js (Axios)

```javascript
const axios = require('axios');

async function createAndCheckPayment() {
  try {
    // Create payment
    const createResponse = await axios.get('https://bakongapi-dev.shop/api/khqr/create', {
      params: {
        bakong_id: 'your_bakong_id',
        merchantname: 'My Store',
        amount: 10.50
      }
    });
    
    console.log('QR Code:', createResponse.data.bakong_qr);
    const md5 = createResponse.data.md5;
    
    // Check status
    const checkResponse = await axios.get('https://bakongapi-dev.shop/api/khqr/check', {
      params: {
        md5: md5,
        bakong_id: 'your_bakong_id'
      }
    });
    
    console.log('Status:', checkResponse.data.status);
  } catch (error) {
    console.error('Error:', error.message);
  }
}

createAndCheckPayment();
```

## 📋 Response Formats

### Create KHQR Response

```json
{
  "bakong_qr": "string (URL to QR code image)",
  "md5": "string (unique payment identifier)",
  "khqrString": "string (raw KHQR data)"
}
```

### Check Payment Response

```json
{
  "success": "boolean",
  "status": "string (PENDING|PAID|EXPIRED)",
  "bakong_id": "string",
  "amount": "number"
}
```

## ⚠️ Error Handling

Always implement proper error handling in your applications:

```javascript
try {
  const response = await fetch(apiUrl);
  
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }
  
  const data = await response.json();
  
  if (!data.success) {
    console.error('API returned error:', data.message);
  }
} catch (error) {
  console.error('Request failed:', error);
}
```

## 📝 Important Notes

- ⏱️ QR codes expire after **15 minutes**
- 💵 All amounts are in **USD**
- 🔄 Poll the check endpoint every 5-10 seconds for status updates
- 🔐 Keep your Bakong ID secure
- 📱 QR codes are optimized for mobile scanning

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 💬 Support

For support and questions:

- 📧 Email: support@bakongapi.shop
- 💬 Telegram: [Contact Admin](https://t.me/yourtelegram)
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/khqr-api/issues)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Panha**

---

Made with ❤️ in Cambodia 🇰🇭

Copyright © Panha. All Rights Reserved.
