# SystemIX AI Ultimate Suite v3 - API Reference

## Overview

This document provides comprehensive API reference for the SystemIX AI Ultimate Suite v3 integration framework, designed for seamless integration with EMERGENT AI platform.

## Base Configuration

```javascript
const API_BASE_URL = process.env.VITE_API_BASE_URL || 'https://api.systemix.ai';
const API_VERSION = 'v1';
const FULL_API_URL = `${API_BASE_URL}/${API_VERSION}`;
```

## Authentication

### JWT Authentication
```javascript
// Headers for authenticated requests
const authHeaders = {
  'Authorization': `Bearer ${jwt_token}`,
  'Content-Type': 'application/json'
};
```

### OAuth 2.0 Flow
```javascript
// OAuth configuration
const oauthConfig = {
  clientId: process.env.VITE_OAUTH_CLIENT_ID,
  redirectUri: process.env.VITE_OAUTH_REDIRECT_URI,
  scope: 'read write',
  responseType: 'code'
};
```

## Core API Endpoints

### 1. Integration Management

#### Get All Integrations
```http
GET /api/v1/integrations
Authorization: Bearer {token}
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "salesforce",
      "name": "Salesforce",
      "description": "CRM and sales automation",
      "status": "connected",
      "lastSync": "2025-10-04T10:30:00Z",
      "dataCount": 1250,
      "authMethod": "oauth2"
    }
  ]
}
```

#### Register New Integration
```http
POST /api/v1/integrations
Authorization: Bearer {token}
Content-Type: application/json

{
  "integrationId": "hubspot",
  "credentials": {
    "clientId": "your-client-id",
    "clientSecret": "your-client-secret",
    "accessToken": "your-access-token"
  },
  "config": {
    "syncInterval": 300000,
    "enableWebhooks": true
  }
}
```

#### Update Integration
```http
PUT /api/v1/integrations/{integrationId}
Authorization: Bearer {token}
Content-Type: application/json

{
  "config": {
    "syncInterval": 600000,
    "enableWebhooks": false
  }
}
```

#### Delete Integration
```http
DELETE /api/v1/integrations/{integrationId}
Authorization: Bearer {token}
```

### 2. Real-Time Data Synchronization

#### Start Real-Time Sync
```http
POST /api/v1/integrations/{integrationId}/sync/start
Authorization: Bearer {token}
```

#### Stop Real-Time Sync
```http
POST /api/v1/integrations/{integrationId}/sync/stop
Authorization: Bearer {token}
```

#### Get Sync Status
```http
GET /api/v1/integrations/{integrationId}/sync/status
Authorization: Bearer {token}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "isConnected": true,
    "lastSync": "2025-10-04T10:30:00Z",
    "successCount": 1250,
    "errorCount": 5,
    "dataCount": 1245,
    "avgSyncTime": 2500
  }
}
```

### 3. Webhook Management

#### Register Webhook
```http
POST /api/v1/webhooks
Authorization: Bearer {token}
Content-Type: application/json

{
  "integrationId": "stripe",
  "events": ["payment.succeeded", "payment.failed"],
  "url": "https://systemix.ai/webhooks/stripe",
  "secret": "webhook-secret-key"
}
```

#### List Webhooks
```http
GET /api/v1/webhooks
Authorization: Bearer {token}
```

#### Process Webhook (Internal)
```http
POST /webhooks/{integrationId}
Content-Type: application/json
X-Webhook-Signature: {signature}

{
  "event": "payment.succeeded",
  "data": {
    "id": "pi_1234567890",
    "amount": 2000,
    "currency": "usd"
  }
}
```

### 4. Data Management

#### Get Integration Data
```http
GET /api/v1/integrations/{integrationId}/data
Authorization: Bearer {token}
Query Parameters:
- limit: number (default: 50, max: 1000)
- offset: number (default: 0)
- type: string (filter by data type)
- since: ISO date string
```

**Response:**
```json
{
  "success": true,
  "data": {
    "records": [
      {
        "id": "record_123",
        "type": "contact",
        "data": {
          "name": "John Doe",
          "email": "john@example.com"
        },
        "lastModified": "2025-10-04T10:30:00Z"
      }
    ],
    "pagination": {
      "total": 1250,
      "limit": 50,
      "offset": 0,
      "hasMore": true
    }
  }
}
```

#### Sync Integration Data
```http
POST /api/v1/integrations/{integrationId}/data/sync
Authorization: Bearer {token}
Content-Type: application/json

{
  "force": false,
  "types": ["contacts", "deals"],
  "since": "2025-10-04T00:00:00Z"
}
```

### 5. Analytics and Reporting

#### Get Integration Statistics
```http
GET /api/v1/analytics/integrations
Authorization: Bearer {token}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "total": 8,
    "connected": 6,
    "errors": 1,
    "disconnected": 1,
    "totalDataPoints": 15750,
    "avgSyncTime": 2800,
    "uptime": 99.5
  }
}
```

#### Get Performance Metrics
```http
GET /api/v1/analytics/performance
Authorization: Bearer {token}
Query Parameters:
- period: string (hour, day, week, month)
- integrationId: string (optional)
```

### 6. User Management (RBAC)

#### Get User Profile
```http
GET /api/v1/user/profile
Authorization: Bearer {token}
```

#### Update User Permissions
```http
PUT /api/v1/user/permissions
Authorization: Bearer {token}
Content-Type: application/json

{
  "role": "admin",
  "permissions": [
    "integrations.read",
    "integrations.write",
    "analytics.read"
  ]
}
```

## WebSocket API

### Connection
```javascript
const ws = new WebSocket('wss://systemix.ai/ws');
ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'auth',
    token: jwt_token
  }));
};
```

### Real-Time Events
```javascript
ws.onmessage = (event) => {
  const message = JSON.parse(event.data);
  
  switch(message.type) {
    case 'integration_update':
      // Handle integration status change
      break;
    case 'data_sync':
      // Handle new data from integration
      break;
    case 'webhook_received':
      // Handle webhook notification
      break;
  }
};
```

### Subscribe to Integration Updates
```javascript
ws.send(JSON.stringify({
  type: 'subscribe',
  channel: 'integration_updates',
  integrationId: 'salesforce'
}));
```

## Error Handling

### Standard Error Response
```json
{
  "success": false,
  "error": {
    "code": "INTEGRATION_NOT_FOUND",
    "message": "The specified integration was not found",
    "details": {
      "integrationId": "invalid_id"
    }
  }
}
```

### Common Error Codes
- `UNAUTHORIZED` (401): Invalid or missing authentication
- `FORBIDDEN` (403): Insufficient permissions
- `NOT_FOUND` (404): Resource not found
- `VALIDATION_ERROR` (400): Invalid request data
- `RATE_LIMITED` (429): Too many requests
- `INTEGRATION_ERROR` (500): Third-party service error
- `WEBHOOK_VERIFICATION_FAILED` (400): Invalid webhook signature

## Rate Limiting

### Limits
- **API Requests**: 1000 requests per hour per user
- **Webhook Processing**: 100 webhooks per minute per integration
- **Data Sync**: 10 sync operations per minute per integration

### Headers
```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1696435200
```

## SDK Examples

### JavaScript/Node.js
```javascript
import { SystemIXClient } from '@systemix/sdk';

const client = new SystemIXClient({
  apiKey: process.env.SYSTEMIX_API_KEY,
  baseUrl: 'https://api.systemix.ai'
});

// Register integration
const integration = await client.integrations.register({
  integrationId: 'salesforce',
  credentials: { /* ... */ }
});

// Start real-time sync
await client.integrations.startSync('salesforce');

// Listen for updates
client.on('integration_update', (data) => {
  console.log('Integration updated:', data);
});
```

### Python
```python
from systemix import SystemIXClient

client = SystemIXClient(
    api_key=os.environ['SYSTEMIX_API_KEY'],
    base_url='https://api.systemix.ai'
)

# Register integration
integration = client.integrations.register(
    integration_id='salesforce',
    credentials={'client_id': '...'}
)

# Get data
data = client.integrations.get_data('salesforce', limit=100)
```

### cURL Examples
```bash
# Get integrations
curl -X GET "https://api.systemix.ai/v1/integrations" \
  -H "Authorization: Bearer YOUR_TOKEN"

# Register integration
curl -X POST "https://api.systemix.ai/v1/integrations" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"integrationId": "salesforce", "credentials": {...}}'
```

## Testing

### Mock API Server
```javascript
// For development and testing
const mockServer = require('@systemix/mock-api');
mockServer.start(3001);
```

### Test Webhooks
```bash
# Use ngrok for local webhook testing
ngrok http 3000
# Update webhook URL to ngrok URL
```

## Security Considerations

### API Key Management
- Store API keys securely using environment variables
- Rotate keys regularly
- Use different keys for different environments

### Webhook Security
- Always verify webhook signatures
- Use HTTPS endpoints only
- Implement replay attack protection

### Data Protection
- All data is encrypted in transit (TLS 1.3)
- Sensitive data is encrypted at rest
- Regular security audits performed

---

**API Version**: v1  
**Last Updated**: October 2025  
**Support**: api-support@systemix.ai
