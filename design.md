# YOLO Story API - Design Document

## Architecture Overview

The YOLO Story API will transform the existing Flask application into a RESTful API service while maintaining the current frontend functionality. The design follows a modular approach with clear separation between API endpoints, business logic, and the existing web interface.

### System Components

1. **API Layer**: RESTful endpoints for external consumption
2. **Authentication Middleware**: API key validation
3. **Business Logic**: Existing YOLO detection and OpenAI story generation
4. **Frontend Layer**: Updated to consume API endpoints
5. **Configuration Management**: Environment-based settings

## API Design

### Base URL Structure
```
/api/v1/
```

### Endpoints

#### 1. Object Detection Endpoint
```http
POST /api/v1/detect
Content-Type: multipart/form-data
X-API-Key: {api_key}

Body: image file
```

**Response Format:**
```json
{
  "success": true,
  "data": {
    "object_detected": "person",
    "confidence": 0.85,
    "processing_time": 1.2
  }
}
```

#### 2. Story Generation Endpoint
```http
POST /api/v1/story
Content-Type: application/json
X-API-Key: {api_key}

{
  "object_name": "person"
}
```

**Response Format:**
```json
{
  "success": true,
  "data": {
    "story": "I am a person walking through life...",
    "object_name": "person",
    "generation_time": 2.1
  }
}
```

#### 3. Combined Detection and Story Endpoint
```http
POST /api/v1/detect-story
Content-Type: multipart/form-data
X-API-Key: {api_key}

Body: image file
```

**Response Format:**
```json
{
  "success": true,
  "data": {
    "object_detected": "person",
    "confidence": 0.85,
    "story": "I am a person walking through life...",
    "processing_time": 3.3
  }
}
```

#### 4. Health Check Endpoint
```http
GET /api/v1/health
```

**Response Format:**
```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "model_loaded": true,
    "openai_configured": true,
    "timestamp": "2024-01-20T10:30:00Z"
  }
}
```

### Error Response Format
```json
{
  "success": false,
  "error": {
    "code": "INVALID_API_KEY",
    "message": "Invalid or missing API key",
    "details": null
  }
}
```

## Authentication Design

### API Key Management
- API keys stored in environment variables or configuration file
- Multiple API keys supported for different clients
- Header-based authentication: `X-API-Key: {key}`

### Security Considerations
- File upload size limit: 10MB
- Allowed file types: JPEG, PNG, WebP
- Input validation for all parameters
- CORS configuration for frontend access

## Implementation Strategy

### 1. Code Organization
```
app.py (main application)
├── api/
│   ├── __init__.py
│   ├── auth.py (authentication middleware)
│   ├── endpoints.py (API route handlers)
│   └── utils.py (helper functions)
├── core/
│   ├── detection.py (YOLO logic)
│   ├── story.py (OpenAI integration)
│   └── config.py (configuration management)
└── templates/ (existing frontend)
```

### 2. Refactoring Approach
1. Extract existing functions into modular components
2. Create API blueprint with new endpoints
3. Add authentication middleware
4. Update frontend to use API endpoints
5. Maintain backward compatibility with existing routes

### 3. Configuration Management
```python
# Environment Variables
OPENAI_API_KEY=your_openai_key
API_KEYS=key1,key2,key3
UPLOAD_MAX_SIZE=10485760  # 10MB
CORS_ORIGINS=http://localhost:3000,https://yourdomain.com
```

## Frontend Integration

### Updated Frontend Flow
1. User selects image file
2. JavaScript uploads file to `/api/v1/detect-story`
3. Show loading indicator during processing
4. Display results or error messages
5. Maintain existing UI/UX design

### JavaScript API Client
```javascript
class YoloStoryAPI {
  constructor(apiKey, baseUrl = '/api/v1') {
    this.apiKey = apiKey;
    this.baseUrl = baseUrl;
  }

  async detectAndStory(imageFile) {
    const formData = new FormData();
    formData.append('image', imageFile);
    
    const response = await fetch(`${this.baseUrl}/detect-story`, {
      method: 'POST',
      headers: {
        'X-API-Key': this.apiKey
      },
      body: formData
    });
    
    return response.json();
  }
}
```

## Performance Considerations

### Model Loading Strategy
- Load YOLO model on application startup
- Implement model caching to avoid reloading
- Add health check to verify model status

### Concurrent Request Handling
- Use Flask's built-in threading for concurrent requests
- Implement request queuing if needed for resource management
- Add timeout handling for long-running operations

### Response Optimization
- Stream large responses when possible
- Compress API responses
- Add response caching for repeated requests

## Error Handling Strategy

### Error Categories
1. **Authentication Errors** (401): Invalid/missing API key
2. **Validation Errors** (400): Invalid input, file format, size
3. **Processing Errors** (500): Model failures, OpenAI API issues
4. **Not Found Errors** (404): Invalid endpoints

### Error Response Consistency
All errors follow the same JSON structure with appropriate HTTP status codes and descriptive messages for debugging.

## Testing Strategy

### Unit Tests
- Test individual API endpoints
- Mock YOLO model and OpenAI responses
- Validate authentication middleware
- Test error handling scenarios

### Integration Tests
- End-to-end API workflow testing
- Frontend integration testing
- File upload and processing validation
- Performance benchmarking

## Deployment Considerations

### Environment Setup
- Production-ready WSGI server (Gunicorn)
- Environment variable configuration
- Logging and monitoring setup
- Health check endpoint for load balancers

### Scalability
- Stateless API design for horizontal scaling
- Model loading optimization
- Resource cleanup after processing
- Rate limiting implementation

## Correctness Properties

### Property 1: Authentication Consistency
**Description**: All API endpoints must consistently enforce authentication
**Validation**: Every API request without valid API key returns 401

### Property 2: Response Format Consistency  
**Description**: All API responses follow the defined JSON structure
**Validation**: Response schema validation for success and error cases

### Property 3: File Processing Safety
**Description**: File uploads are validated and processed safely
**Validation**: Only allowed file types processed, size limits enforced

### Property 4: Detection Accuracy Preservation
**Description**: API detection results match original implementation
**Validation**: Same image produces identical detection results

### Property 5: Error Handling Completeness
**Description**: All error conditions return appropriate responses
**Validation**: No unhandled exceptions, proper error codes returned