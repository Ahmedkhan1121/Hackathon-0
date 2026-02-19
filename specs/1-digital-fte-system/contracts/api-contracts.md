# API Contracts: Digital FTE - Autonomous Personal AI Employee

**Feature**: 1-digital-fte-system  
**Date**: 2026-02-20  
**Purpose**: Define all external API contracts and internal MCP server interfaces

---

## Overview

This document defines:
1. **External API Contracts**: Gmail, LinkedIn, Meta Graph, Twitter, Odoo
2. **Internal MCP Server Contracts**: Email MCP, Browser MCP, Odoo MCP, Social MCP

All contracts follow REST/JSON-RPC patterns as appropriate for each service.

---

## External API Contracts

### 1. Gmail API (Google)

**Purpose**: Read and send emails  
**Authentication**: OAuth 2.0  
**Base URL**: `https://www.googleapis.com/gmail/v1`

#### Endpoint: List Messages
```http
GET /users/me/messages?q=is:unread+is:important
Authorization: Bearer {access_token}
```

**Response**:
```json
{
  "messages": [
    {
      "id": "message_id_12345",
      "threadId": "thread_id_67890"
    }
  ],
  "resultSizeEstimate": 1
}
```

#### Endpoint: Get Message
```http
GET /users/me/messages/{messageId}
Authorization: Bearer {access_token}
```

**Response**:
```json
{
  "id": "message_id_12345",
  "threadId": "thread_id_67890",
  "payload": {
    "headers": [
      {"name": "From", "value": "sender@example.com"},
      {"name": "To", "value": "me@company.com"},
      {"name": "Subject", "value": "Invoice Request"}
    ],
    "body": {
      "data": "base64_encoded_body"
    }
  },
  "snippet": "Email preview text..."
}
```

#### Endpoint: Send Message
```http
POST /users/me/messages/send
Authorization: Bearer {access_token}
Content-Type: application/json
```

**Request**:
```json
{
  "raw": "base64_encoded_rfc2822_message"
}
```

**Response**:
```json
{
  "id": "sent_message_id",
  "threadId": "thread_id",
  "labelIds": ["SENT"]
}
```

**Rate Limits**: 2,000 emails/day per user  
**Error Codes**:
- `401 Unauthorized`: Token expired, refresh required
- `403 Forbidden`: Scope insufficient
- `429 Too Many Requests`: Rate limit exceeded

---

### 2. LinkedIn API (Marketing Developer Platform)

**Purpose**: Post to LinkedIn  
**Authentication**: OAuth 2.0  
**Base URL**: `https://api.linkedin.com/v2`

#### Endpoint: Create Post
```http
POST /ugcPosts
Authorization: Bearer {access_token}
Content-Type: application/json
```

**Request**:
```json
{
  "author": "urn:li:person:{person_id}",
  "lifecycleState": "PUBLISHED",
  "specificContent": {
    "com.linkedin.ugc.ShareContent": {
      "shareCommentary": {
        "text": "Post content here..."
      },
      "shareMediaCategory": "NONE"
    }
  },
  "visibility": {
    "com.linkedin.ugc.MemberNetworkVisibility": "PUBLIC"
  }
}
```

**Response**:
```json
{
  "id": "urn:li:share:1234567890",
  "status": "PUBLISHED"
}
```

**Rate Limits**: 50 posts per 24 hours  
**Error Codes**:
- `401 Unauthorized`: Token invalid/expired
- `403 Forbidden`: Permission `w_member_social` not granted
- `429 Too Many Requests`: Daily limit exceeded

---

### 3. Meta Graph API (Facebook/Instagram)

**Purpose**: Post to Facebook and Instagram  
**Authentication**: Access Token  
**Base URL**: `https://graph.facebook.com/v19.0`

#### Facebook: Create Post
```http
POST /{page-id}/feed
```

**Request Parameters**:
```
message: "Post content"
access_token: {page_access_token}
```

**Response**:
```json
{
  "id": "{post_id}"
}
```

#### Instagram: Create Media Container
```http
POST /{ig-user-id}/media
```

**Request Parameters**:
```
image_url: "https://example.com/image.jpg"
caption: "Post caption"
access_token: {access_token}
```

**Response**:
```json
{
  "id": "{media_container_id}"
}
```

#### Instagram: Publish Media
```http
POST /{ig-user-id}/media_publish
```

**Request Parameters**:
```
creation_id: {media_container_id}
access_token: {access_token}
```

**Response**:
```json
{
  "id": "{published_media_id}"
}
```

**Rate Limits**: 200 calls per hour per user  
**Error Codes**:
- `400 Bad Request`: Invalid parameters
- `401 Unauthorized`: Invalid access token
- `429 Too Many Requests`: Hourly limit exceeded

---

### 4. Twitter API v2

**Purpose**: Post to Twitter/X  
**Authentication**: OAuth 2.0 or OAuth 1.0a  
**Base URL**: `https://api.twitter.com/2`

#### Endpoint: Create Tweet
```http
POST /tweets
Authorization: Bearer {access_token}
Content-Type: application/json
```

**Request**:
```json
{
  "text": "Tweet content here (max 280 chars)"
}
```

**Response**:
```json
{
  "data": {
    "id": "1234567890",
    "text": "Tweet content here (max 280 chars)"
  }
}
```

**Rate Limits**: 
- Free tier: 1,500 tweets/month
- Basic tier: 10,000 tweets/month

**Error Codes**:
- `401 Unauthorized`: Authentication failed
- `403 Forbidden`: Account suspended or rate limited
- `429 Too Many Requests`: Rate limit exceeded

---

### 5. Odoo JSON-RPC API

**Purpose**: Create invoices, log transactions  
**Authentication**: Session-based (UID)  
**Base URL**: `http://localhost:8069/jsonrpc`

#### Endpoint: Authenticate
```http
POST /jsonrpc
Content-Type: application/json
```

**Request**:
```json
{
  "jsonrpc": "2.0",
  "method": "call",
  "params": {
    "service": "common",
    "method": "authenticate",
    "args": ["database_name", "username", "password", {}]
  },
  "id": 1
}
```

**Response**:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": 2  // UID (user ID)
}
```

#### Endpoint: Create Invoice
```http
POST /jsonrpc
Content-Type: application/json
```

**Request**:
```json
{
  "jsonrpc": "2.0",
  "method": "call",
  "params": {
    "service": "object",
    "method": "execute_kw",
    "args": [
      "database_name",
      2,  // UID
      "password",
      "account.move",
      "create",
      [{
        "move_type": "out_invoice",
        "partner_id": 123,  // Customer ID
        "invoice_line_ids": [[0, 0, {
          "name": "Consulting Services",
          "quantity": 1,
          "price_unit": 1500.00
        }]]
      }]
    ]
  },
  "id": 2
}
```

**Response**:
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": 456  // Invoice ID
}
```

**Error Codes**:
- `401 Unauthorized`: Invalid credentials
- `500 Internal Server Error`: Odoo server error

---

## Internal MCP Server Contracts

### 1. Email MCP Server

**Purpose**: Send emails via Gmail API  
**Protocol**: Model Context Protocol (MCP)  
**Location**: `Scripts/mcp/email-mcp/`

#### Tool: send_email

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "to": { "type": "string", "format": "email" },
    "subject": { "type": "string" },
    "body": { "type": "string" },
    "attachments": {
      "type": "array",
      "items": { "type": "string" },
      "optional": true
    }
  },
  "required": ["to", "subject", "body"]
}
```

**Output**:
```json
{
  "success": true,
  "message_id": "sent_message_id",
  "thread_id": "thread_id"
}
```

**Error Response**:
```json
{
  "success": false,
  "error": "authentication_failed",
  "message": "Gmail OAuth token expired"
}
```

---

### 2. Browser MCP Server

**Purpose**: Automate web interactions  
**Protocol**: MCP  
**Location**: `Scripts/mcp/browser-mcp/`

#### Tool: navigate_and_fill_form

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "url": { "type": "string", "format": "uri" },
    "form_data": {
      "type": "object",
      "properties": {
        "selector": { "type": "string" },
        "value": { "type": "string" }
      }
    },
    "submit": { "type": "boolean" }
  },
  "required": ["url", "form_data"]
}
```

**Output**:
```json
{
  "success": true,
  "result": "Form submitted successfully",
  "screenshot": "base64_encoded_screenshot"
}
```

---

### 3. Odoo MCP Server

**Purpose**: Create invoices, log transactions via Odoo  
**Protocol**: MCP  
**Location**: `Scripts/mcp/odoo-mcp/`

#### Tool: create_invoice

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "partner_name": { "type": "string" },
    "amount": { "type": "number", "minimum": 0 },
    "description": { "type": "string" },
    "due_date": { "type": "string", "format": "date", "optional": true }
  },
  "required": ["partner_name", "amount", "description"]
}
```

**Output**:
```json
{
  "success": true,
  "invoice_id": 456,
  "invoice_number": "INV/2026/0001",
  "amount_total": 1500.00
}
```

---

### 4. Social MCP Server

**Purpose**: Post to social media platforms  
**Protocol**: MCP  
**Location**: `Scripts/mcp/social-mcp/`

#### Tool: post_to_social

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "platform": {
      "type": "string",
      "enum": ["linkedin", "facebook", "instagram", "twitter"]
    },
    "content": { "type": "string" },
    "image_url": { "type": "string", "format": "uri", "optional": true },
    "scheduled_time": { "type": "string", "format": "date-time", "optional": true }
  },
  "required": ["platform", "content"]
}
```

**Output**:
```json
{
  "success": true,
  "platform": "linkedin",
  "post_id": "urn:li:share:1234567890",
  "post_url": "https://linkedin.com/posts/..."
}
```

---

## Error Handling Standards

### Standard Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "error_code",
    "message": "Human-readable description",
    "details": {
      "field": "specific_field",
      "reason": "validation_failed"
    },
    "retry_after": 300  // Seconds until retry (if applicable)
  }
}
```

### Error Code Taxonomy

| Code | Meaning | Retry? |
|------|---------|--------|
| `authentication_failed` | Token expired or invalid | Yes (after refresh) |
| `authorization_failed` | Insufficient permissions | No |
| `rate_limit_exceeded` | API quota exceeded | Yes (after delay) |
| `validation_error` | Invalid input parameters | No |
| `network_error` | Connection timeout | Yes (exponential backoff) |
| `server_error` | Remote server error | Yes (exponential backoff) |
| `not_found` | Resource doesn't exist | No |

---

## Rate Limiting Strategy

| API | Limit | Strategy |
|-----|-------|----------|
| Gmail | 2,000/day | Track daily count, pause at 1,800 |
| LinkedIn | 50 posts/24h | Track post count, queue if exceeded |
| Meta Graph | 200 calls/hour | Track hourly, backoff at 180 |
| Twitter | 1,500/month (free) | Track monthly, pause at 1,400 |
| Odoo | Local (no limit) | N/A |

**Implementation**: Dashboard.md tracks all API usage counts

---

## Contract Versioning

All contracts follow semantic versioning:
- **MAJOR**: Breaking changes (require migration)
- **MINOR**: New endpoints/fields (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

Current versions:
- Gmail API: v1 (stable)
- LinkedIn API: v2 (stable)
- Meta Graph API: v19.0 (stable)
- Twitter API: v2 (stable)
- Odoo JSON-RPC: v19 (stable)

---

**Contracts Status**: ✅ COMPLETE  
**All endpoints documented**: Yes  
**Error handling defined**: Yes  
**Rate limits specified**: Yes
