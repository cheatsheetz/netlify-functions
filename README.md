# Netlify Functions Cheat Sheet

Comprehensive guide for Netlify Functions, covering serverless functions, edge handlers, forms, identity, and production-ready patterns for JAMstack applications.

---

## Table of Contents
- [Basic Concepts](#basic-concepts)
- [Serverless Functions](#serverless-functions)
- [Edge Functions](#edge-functions)
- [Forms & Submissions](#forms--submissions)
- [Identity & Authentication](#identity--authentication)
- [Build Hooks & Webhooks](#build-hooks--webhooks)
- [Environment Variables](#environment-variables)
- [Analytics & Monitoring](#analytics--monitoring)
- [Performance Optimization](#performance-optimization)
- [Production Patterns](#production-patterns)

---

## Basic Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Netlify Functions | AWS Lambda-based serverless functions | API endpoints, webhooks |
| Edge Functions | Deno-based functions at edge locations | Middleware, A/B testing |
| Form Handling | Built-in form processing | Contact forms, surveys |
| Identity | Authentication and user management | Login, signup, protected routes |
| Build Hooks | Trigger builds via HTTP requests | Content updates, deployments |
| Split Testing | A/B testing infrastructure | Feature flags, experiments |

## Serverless Functions

### Basic Function Structure
```javascript
// netlify/functions/hello.js
exports.handler = async (event, context) => {
  // Log request information
  console.log('Event:', JSON.stringify(event, null, 2));
  console.log('Context:', JSON.stringify(context, null, 2));
  
  return {
    statusCode: 200,
    headers: {
      'Content-Type': 'application/json',
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Headers': 'Content-Type',
      'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE'
    },
    body: JSON.stringify({
      message: 'Hello from Netlify Functions!',
      timestamp: new Date().toISOString(),
      functionVersion: context.functionVersion
    })
  };
};
```

### HTTP Methods Handling
```javascript
// netlify/functions/api.js
exports.handler = async (event, context) => {
  const { httpMethod, path, body, headers } = event;
  
  // CORS preflight
  if (httpMethod === 'OPTIONS') {
    return {
      statusCode: 204,
      headers: {
        'Access-Control-Allow-Origin': '*',
        'Access-Control-Allow-Headers': 'Content-Type, Authorization',
        'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE'
      }
    };
  }
  
  try {
    let response;
    
    switch (httpMethod) {
      case 'GET':
        response = await handleGet(event);
        break;
      case 'POST':
        response = await handlePost(event);
        break;
      case 'PUT':
        response = await handlePut(event);
        break;
      case 'DELETE':
        response = await handleDelete(event);
        break;
      default:
        return {
          statusCode: 405,
          body: JSON.stringify({ error: 'Method not allowed' })
        };
    }
    
    return {
      statusCode: 200,
      headers: {
        'Content-Type': 'application/json',
        'Access-Control-Allow-Origin': '*'
      },
      body: JSON.stringify(response)
    };
    
  } catch (error) {
    console.error('Function error:', error);
    
    return {
      statusCode: 500,
      headers: {
        'Content-Type': 'application/json',
        'Access-Control-Allow-Origin': '*'
      },
      body: JSON.stringify({
        error: 'Internal server error',
        message: error.message
      })
    };
  }
};

async function handleGet(event) {
  const { queryStringParameters } = event;
  
  return {
    message: 'GET request handled',
    params: queryStringParameters,
    timestamp: new Date().toISOString()
  };
}

async function handlePost(event) {
  const body = JSON.parse(event.body || '{}');
  
  // Process the data
  const result = await processData(body);
  
  return {
    message: 'POST request handled',
    data: result,
    timestamp: new Date().toISOString()
  };
}
```

### Database Integration
```javascript
// netlify/functions/users.js
const { Client } = require('pg');

// Connection pooling for PostgreSQL
let client;

const getClient = async () => {
  if (!client) {
    client = new Client({
      connectionString: process.env.DATABASE_URL,
      ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: false } : false
    });
    await client.connect();
  }
  return client;
};

exports.handler = async (event, context) => {
  const { httpMethod, queryStringParameters, body } = event;
  const client = await getClient();
  
  try {
    switch (httpMethod) {
      case 'GET':
        if (queryStringParameters?.id) {
          return await getUser(client, queryStringParameters.id);
        } else {
          return await getUsers(client, queryStringParameters);
        }
      
      case 'POST':
        const userData = JSON.parse(body);
        return await createUser(client, userData);
      
      case 'PUT':
        const userId = queryStringParameters?.id;
        const updateData = JSON.parse(body);
        return await updateUser(client, userId, updateData);
      
      case 'DELETE':
        const deleteId = queryStringParameters?.id;
        return await deleteUser(client, deleteId);
      
      default:
        return {
          statusCode: 405,
          body: JSON.stringify({ error: 'Method not allowed' })
        };
    }
  } catch (error) {
    console.error('Database error:', error);
    return {
      statusCode: 500,
      body: JSON.stringify({ error: 'Database error', message: error.message })
    };
  }
};

async function getUsers(client, params) {
  const { page = 1, limit = 10 } = params || {};
  const offset = (page - 1) * limit;
  
  const query = 'SELECT id, name, email, created_at FROM users ORDER BY created_at DESC LIMIT $1 OFFSET $2';
  const result = await client.query(query, [limit, offset]);
  
  return {
    statusCode: 200,
    body: JSON.stringify({
      users: result.rows,
      pagination: {
        page: parseInt(page),
        limit: parseInt(limit),
        total: result.rows.length
      }
    })
  };
}

async function createUser(client, userData) {
  const { name, email } = userData;
  
  if (!name || !email) {
    return {
      statusCode: 400,
      body: JSON.stringify({ error: 'Name and email are required' })
    };
  }
  
  const query = 'INSERT INTO users (name, email, created_at) VALUES ($1, $2, NOW()) RETURNING *';
  const result = await client.query(query, [name, email]);
  
  return {
    statusCode: 201,
    body: JSON.stringify({
      message: 'User created successfully',
      user: result.rows[0]
    })
  };
}
```

### Third-party API Integration
```javascript
// netlify/functions/weather.js
const fetch = require('node-fetch');

exports.handler = async (event, context) => {
  const { queryStringParameters } = event;
  const { city } = queryStringParameters || {};
  
  if (!city) {
    return {
      statusCode: 400,
      body: JSON.stringify({ error: 'City parameter is required' })
    };
  }
  
  try {
    const apiKey = process.env.OPENWEATHER_API_KEY;
    const response = await fetch(
      `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`
    );
    
    if (!response.ok) {
      throw new Error(`Weather API error: ${response.status}`);
    }
    
    const weatherData = await response.json();
    
    // Transform data
    const result = {
      city: weatherData.name,
      country: weatherData.sys.country,
      temperature: weatherData.main.temp,
      description: weatherData.weather[0].description,
      humidity: weatherData.main.humidity,
      windSpeed: weatherData.wind.speed,
      timestamp: new Date().toISOString()
    };
    
    return {
      statusCode: 200,
      headers: {
        'Content-Type': 'application/json',
        'Access-Control-Allow-Origin': '*',
        'Cache-Control': 'max-age=300' // 5 minutes
      },
      body: JSON.stringify(result)
    };
    
  } catch (error) {
    console.error('Weather API error:', error);
    
    return {
      statusCode: 500,
      body: JSON.stringify({
        error: 'Failed to fetch weather data',
        message: error.message
      })
    };
  }
};
```

## Edge Functions

### Basic Edge Function
```javascript
// netlify/edge-functions/hello.ts
export default async (request: Request, context: Context) => {
  return new Response(JSON.stringify({
    message: 'Hello from the edge!',
    location: context.geo?.city || 'unknown',
    country: context.geo?.country?.name || 'unknown',
    timestamp: new Date().toISOString()
  }), {
    headers: {
      'content-type': 'application/json',
    },
  });
};

export const config = {
  path: "/api/hello",
};
```

### A/B Testing with Edge Functions
```javascript
// netlify/edge-functions/ab-test.ts
export default async (request: Request, context: Context) => {
  const url = new URL(request.url);
  
  // Skip A/B testing for admin or excluded paths
  if (url.pathname.startsWith('/admin') || url.pathname.startsWith('/api')) {
    return;
  }
  
  // Determine test variant
  const variant = getTestVariant(request, context);
  
  // Rewrite URL based on variant
  if (variant === 'B') {
    url.pathname = '/variants/b' + url.pathname;
    return context.rewrite(url);
  }
  
  // Add variant info to headers for analytics
  const response = await context.next();
  response.headers.set('X-AB-Variant', variant);
  response.headers.set('X-AB-Test', 'homepage-redesign');
  
  return response;
};

function getTestVariant(request: Request, context: Context): 'A' | 'B' {
  // Check for existing variant cookie
  const existingVariant = context.cookies.get('ab-variant');
  if (existingVariant === 'A' || existingVariant === 'B') {
    return existingVariant as 'A' | 'B';
  }
  
  // Assign variant based on IP hash
  const ip = context.ip;
  const hash = Array.from(ip).reduce((a, b) => a + b.charCodeAt(0), 0);
  const variant = hash % 2 === 0 ? 'A' : 'B';
  
  // Set cookie for future requests
  context.cookies.set('ab-variant', variant, {
    maxAge: 60 * 60 * 24 * 7, // 7 days
    httpOnly: true,
    sameSite: 'lax'
  });
  
  return variant;
}

export const config = {
  path: "/",
};
```

### Geolocation-based Routing
```javascript
// netlify/edge-functions/geo-routing.ts
export default async (request: Request, context: Context) => {
  const country = context.geo?.country?.code;
  const url = new URL(request.url);
  
  // Redirect based on country
  switch (country) {
    case 'GB':
    case 'FR':
    case 'DE':
      if (!url.pathname.startsWith('/eu')) {
        url.pathname = '/eu' + url.pathname;
        return Response.redirect(url.toString(), 302);
      }
      break;
      
    case 'JP':
    case 'KR':
    case 'CN':
      if (!url.pathname.startsWith('/asia')) {
        url.pathname = '/asia' + url.pathname;
        return Response.redirect(url.toString(), 302);
      }
      break;
      
    default:
      // Default to US/global version
      break;
  }
  
  // Add geolocation headers
  const response = await context.next();
  response.headers.set('X-Country', country || 'unknown');
  response.headers.set('X-City', context.geo?.city || 'unknown');
  
  return response;
};

export const config = {
  path: "/app/*",
};
```

## Forms & Submissions

### Basic Form Handling
```html
<!-- HTML Form -->
<form name="contact" method="POST" data-netlify="true" action="/success">
  <input type="hidden" name="form-name" value="contact" />
  
  <div>
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" required />
  </div>
  
  <div>
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required />
  </div>
  
  <div>
    <label for="message">Message:</label>
    <textarea id="message" name="message" rows="5" required></textarea>
  </div>
  
  <button type="submit">Send Message</button>
</form>
```

### Form Submission Handler
```javascript
// netlify/functions/form-handler.js
exports.handler = async (event, context) => {
  if (event.httpMethod !== 'POST') {
    return {
      statusCode: 405,
      body: JSON.stringify({ error: 'Method not allowed' })
    };
  }
  
  try {
    const formData = new URLSearchParams(event.body);
    const submission = {
      name: formData.get('name'),
      email: formData.get('email'),
      message: formData.get('message'),
      timestamp: new Date().toISOString(),
      userAgent: event.headers['user-agent'],
      ip: event.headers['client-ip']
    };
    
    // Validate submission
    if (!submission.name || !submission.email || !submission.message) {
      return {
        statusCode: 400,
        body: JSON.stringify({ error: 'Missing required fields' })
      };
    }
    
    // Process submission
    await processFormSubmission(submission);
    
    // Send notification email
    await sendNotificationEmail(submission);
    
    return {
      statusCode: 200,
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        message: 'Form submitted successfully',
        submissionId: generateSubmissionId()
      })
    };
    
  } catch (error) {
    console.error('Form submission error:', error);
    
    return {
      statusCode: 500,
      body: JSON.stringify({
        error: 'Failed to process form submission'
      })
    };
  }
};

async function processFormSubmission(submission) {
  // Store in database or external service
  console.log('Processing submission:', submission);
}

async function sendNotificationEmail(submission) {
  // Send email using service like SendGrid, Mailgun, etc.
  console.log('Sending notification for:', submission.email);
}

function generateSubmissionId() {
  return 'sub_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9);
}
```

### Advanced Form with File Upload
```javascript
// netlify/functions/upload-handler.js
const multipart = require('parse-multipart-data');

exports.handler = async (event, context) => {
  if (event.httpMethod !== 'POST') {
    return {
      statusCode: 405,
      body: JSON.stringify({ error: 'Method not allowed' })
    };
  }
  
  try {
    const boundary = event.headers['content-type']
      .split('boundary=')[1];
    
    const parts = multipart.parse(Buffer.from(event.body, 'base64'), boundary);
    
    const formData = {};
    const files = [];
    
    for (const part of parts) {
      if (part.filename) {
        // File upload
        files.push({
          name: part.name,
          filename: part.filename,
          type: part.type,
          data: part.data
        });
      } else {
        // Text field
        formData[part.name] = part.data.toString();
      }
    }
    
    // Validate files
    for (const file of files) {
      if (file.data.length > 5 * 1024 * 1024) { // 5MB limit
        return {
          statusCode: 400,
          body: JSON.stringify({ error: 'File too large' })
        };
      }
      
      const allowedTypes = ['image/jpeg', 'image/png', 'image/gif', 'application/pdf'];
      if (!allowedTypes.includes(file.type)) {
        return {
          statusCode: 400,
          body: JSON.stringify({ error: 'Invalid file type' })
        };
      }
    }
    
    // Process uploads
    const uploadResults = await Promise.all(
      files.map(file => uploadFile(file))
    );
    
    return {
      statusCode: 200,
      body: JSON.stringify({
        message: 'Upload successful',
        files: uploadResults,
        formData: formData
      })
    };
    
  } catch (error) {
    console.error('Upload error:', error);
    
    return {
      statusCode: 500,
      body: JSON.stringify({ error: 'Upload failed' })
    };
  }
};

async function uploadFile(file) {
  // Upload to cloud storage (AWS S3, Cloudinary, etc.)
  // This is a placeholder - implement actual upload logic
  
  const filename = `${Date.now()}-${file.filename}`;
  
  return {
    originalName: file.filename,
    filename: filename,
    type: file.type,
    size: file.data.length,
    url: `https://example.com/uploads/${filename}`
  };
}
```

## Identity & Authentication

### Basic Authentication Setup
```javascript
// netlify/functions/auth-hello.js
exports.handler = async (event, context) => {
  const { user } = context.clientContext;
  
  if (!user) {
    return {
      statusCode: 401,
      body: JSON.stringify({ error: 'Not authenticated' })
    };
  }
  
  return {
    statusCode: 200,
    body: JSON.stringify({
      message: `Hello, ${user.user_metadata?.full_name || user.email}!`,
      user: {
        id: user.sub,
        email: user.email,
        role: user.app_metadata?.roles?.[0] || 'user'
      }
    })
  };
};
```

### User Management
```javascript
// netlify/functions/admin-users.js
const fetch = require('node-fetch');

exports.handler = async (event, context) => {
  const { user } = context.clientContext;
  
  // Check if user is admin
  if (!user || !user.app_metadata?.roles?.includes('admin')) {
    return {
      statusCode: 403,
      body: JSON.stringify({ error: 'Admin access required' })
    };
  }
  
  const { httpMethod, queryStringParameters, body } = event;
  
  try {
    switch (httpMethod) {
      case 'GET':
        return await getUsers();
      case 'POST':
        const userData = JSON.parse(body);
        return await createUser(userData);
      case 'PUT':
        const userId = queryStringParameters?.id;
        const updateData = JSON.parse(body);
        return await updateUser(userId, updateData);
      case 'DELETE':
        const deleteId = queryStringParameters?.id;
        return await deleteUser(deleteId);
      default:
        return {
          statusCode: 405,
          body: JSON.stringify({ error: 'Method not allowed' })
        };
    }
  } catch (error) {
    console.error('Admin error:', error);
    return {
      statusCode: 500,
      body: JSON.stringify({ error: 'Admin operation failed' })
    };
  }
};

async function getUsers() {
  const response = await fetch(`${process.env.URL}/.netlify/identity/admin/users`, {
    headers: {
      Authorization: `Bearer ${process.env.NETLIFY_IDENTITY_TOKEN}`
    }
  });
  
  const users = await response.json();
  
  return {
    statusCode: 200,
    body: JSON.stringify({ users })
  };
}

async function updateUser(userId, updateData) {
  const response = await fetch(`${process.env.URL}/.netlify/identity/admin/users/${userId}`, {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${process.env.NETLIFY_IDENTITY_TOKEN}`
    },
    body: JSON.stringify(updateData)
  });
  
  const updatedUser = await response.json();
  
  return {
    statusCode: 200,
    body: JSON.stringify({ user: updatedUser })
  };
}
```

### JWT Verification
```javascript
// netlify/functions/protected.js
const jwt = require('jsonwebtoken');

exports.handler = async (event, context) => {
  try {
    // Get token from header
    const token = event.headers.authorization?.replace('Bearer ', '');
    
    if (!token) {
      return {
        statusCode: 401,
        body: JSON.stringify({ error: 'No token provided' })
      };
    }
    
    // Verify token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    // Process protected request
    const result = await processProtectedRequest(decoded, event);
    
    return {
      statusCode: 200,
      body: JSON.stringify(result)
    };
    
  } catch (error) {
    if (error.name === 'JsonWebTokenError') {
      return {
        statusCode: 401,
        body: JSON.stringify({ error: 'Invalid token' })
      };
    }
    
    if (error.name === 'TokenExpiredError') {
      return {
        statusCode: 401,
        body: JSON.stringify({ error: 'Token expired' })
      };
    }
    
    console.error('Auth error:', error);
    return {
      statusCode: 500,
      body: JSON.stringify({ error: 'Authentication failed' })
    };
  }
};

async function processProtectedRequest(user, event) {
  return {
    message: 'Protected resource accessed',
    user: {
      id: user.sub,
      email: user.email
    },
    timestamp: new Date().toISOString()
  };
}
```

## Build Hooks & Webhooks

### Build Trigger Function
```javascript
// netlify/functions/trigger-build.js
const fetch = require('node-fetch');

exports.handler = async (event, context) => {
  // Verify webhook signature (if using GitHub, etc.)
  const signature = event.headers['x-hub-signature-256'];
  if (!verifySignature(event.body, signature)) {
    return {
      statusCode: 401,
      body: JSON.stringify({ error: 'Invalid signature' })
    };
  }
  
  try {
    const payload = JSON.parse(event.body);
    
    // Check if build should be triggered
    if (shouldTriggerBuild(payload)) {
      const buildResult = await triggerNetlifyBuild();
      
      return {
        statusCode: 200,
        body: JSON.stringify({
          message: 'Build triggered successfully',
          buildId: buildResult.id
        })
      };
    } else {
      return {
        statusCode: 200,
        body: JSON.stringify({ message: 'No build triggered' })
      };
    }
    
  } catch (error) {
    console.error('Build trigger error:', error);
    
    return {
      statusCode: 500,
      body: JSON.stringify({ error: 'Failed to trigger build' })
    };
  }
};

function verifySignature(body, signature) {
  const crypto = require('crypto');
  const expectedSignature = crypto
    .createHmac('sha256', process.env.WEBHOOK_SECRET)
    .update(body)
    .digest('hex');
  
  return `sha256=${expectedSignature}` === signature;
}

function shouldTriggerBuild(payload) {
  // Example: trigger on push to main branch
  return payload.ref === 'refs/heads/main';
}

async function triggerNetlifyBuild() {
  const response = await fetch(process.env.NETLIFY_BUILD_HOOK_URL, {
    method: 'POST',
    body: JSON.stringify({
      trigger_branch: 'main',
      trigger_title: 'Webhook triggered build'
    })
  });
  
  return await response.json();
}
```

### Content Management Webhook
```javascript
// netlify/functions/cms-webhook.js
exports.handler = async (event, context) => {
  const { httpMethod, body, headers } = event;
  
  if (httpMethod !== 'POST') {
    return {
      statusCode: 405,
      body: JSON.stringify({ error: 'Method not allowed' })
    };
  }
  
  try {
    const payload = JSON.parse(body);
    const eventType = headers['x-event-type'];
    
    console.log('CMS webhook received:', eventType, payload);
    
    switch (eventType) {
      case 'entry.create':
        await handleContentCreate(payload);
        break;
      case 'entry.update':
        await handleContentUpdate(payload);
        break;
      case 'entry.delete':
        await handleContentDelete(payload);
        break;
      case 'entry.publish':
        await handleContentPublish(payload);
        break;
      default:
        console.log('Unhandled event type:', eventType);
    }
    
    return {
      statusCode: 200,
      body: JSON.stringify({ message: 'Webhook processed' })
    };
    
  } catch (error) {
    console.error('CMS webhook error:', error);
    
    return {
      statusCode: 500,
      body: JSON.stringify({ error: 'Webhook processing failed' })
    };
  }
};

async function handleContentCreate(payload) {
  // Process new content creation
  console.log('New content created:', payload.data);
  
  // Trigger build if necessary
  if (payload.data.published) {
    await triggerBuild('content-created');
  }
}

async function handleContentUpdate(payload) {
  // Process content update
  console.log('Content updated:', payload.data);
  
  // Invalidate cache
  await invalidateCache(payload.data.slug);
  
  // Trigger build if published content changed
  if (payload.data.published) {
    await triggerBuild('content-updated');
  }
}

async function handleContentPublish(payload) {
  // Handle content publication
  console.log('Content published:', payload.data);
  
  // Always trigger build for published content
  await triggerBuild('content-published');
  
  // Send notifications
  await sendPublishNotification(payload.data);
}

async function invalidateCache(slug) {
  // Implement cache invalidation logic
  console.log('Invalidating cache for:', slug);
}

async function triggerBuild(reason) {
  // Trigger Netlify build
  console.log('Triggering build:', reason);
}

async function sendPublishNotification(content) {
  // Send notification about published content
  console.log('Sending notification for:', content.title);
}
```

## Analytics & Monitoring

### Custom Analytics Function
```javascript
// netlify/functions/analytics.js
exports.handler = async (event, context) => {
  const { httpMethod, body, headers } = event;
  
  if (httpMethod !== 'POST') {
    return {
      statusCode: 405,
      body: JSON.stringify({ error: 'Method not allowed' })
    };
  }
  
  try {
    const analyticsData = JSON.parse(body);
    
    // Add server-side data
    const enrichedData = {
      ...analyticsData,
      timestamp: new Date().toISOString(),
      userAgent: headers['user-agent'],
      ip: headers['client-ip'],
      referer: headers.referer,
      sessionId: generateSessionId(headers)
    };
    
    // Store analytics data
    await storeAnalyticsData(enrichedData);
    
    // Send to external analytics services
    if (process.env.GOOGLE_ANALYTICS_ID) {
      await sendToGoogleAnalytics(enrichedData);
    }
    
    if (process.env.MIXPANEL_TOKEN) {
      await sendToMixpanel(enrichedData);
    }
    
    return {
      statusCode: 200,
      body: JSON.stringify({ message: 'Analytics data recorded' })
    };
    
  } catch (error) {
    console.error('Analytics error:', error);
    
    return {
      statusCode: 500,
      body: JSON.stringify({ error: 'Analytics recording failed' })
    };
  }
};

async function storeAnalyticsData(data) {
  // Store in database or analytics service
  console.log('Storing analytics:', data);
}

async function sendToGoogleAnalytics(data) {
  // Send to Google Analytics
  console.log('Sending to GA:', data.event);
}

async function sendToMixpanel(data) {
  // Send to Mixpanel
  console.log('Sending to Mixpanel:', data.event);
}

function generateSessionId(headers) {
  const crypto = require('crypto');
  return crypto
    .createHash('md5')
    .update(headers['user-agent'] + headers['client-ip'])
    .digest('hex');
}
```

## Performance Optimization

### Response Caching
```javascript
// netlify/functions/cached-api.js
const NodeCache = require('node-cache');

// In-memory cache (shared across function invocations)
const cache = new NodeCache({ stdTTL: 300 }); // 5 minutes TTL

exports.handler = async (event, context) => {
  const { queryStringParameters } = event;
  const cacheKey = generateCacheKey(event);
  
  // Check cache first
  const cachedResponse = cache.get(cacheKey);
  if (cachedResponse) {
    console.log('Cache hit:', cacheKey);
    
    return {
      statusCode: 200,
      headers: {
        'Content-Type': 'application/json',
        'X-Cache': 'HIT',
        'Cache-Control': 'public, max-age=300'
      },
      body: JSON.stringify(cachedResponse)
    };
  }
  
  console.log('Cache miss:', cacheKey);
  
  try {
    // Fetch fresh data
    const data = await fetchData(queryStringParameters);
    
    // Cache the response
    cache.set(cacheKey, data);
    
    return {
      statusCode: 200,
      headers: {
        'Content-Type': 'application/json',
        'X-Cache': 'MISS',
        'Cache-Control': 'public, max-age=300'
      },
      body: JSON.stringify(data)
    };
    
  } catch (error) {
    console.error('API error:', error);
    
    return {
      statusCode: 500,
      body: JSON.stringify({ error: 'Data fetch failed' })
    };
  }
};

function generateCacheKey(event) {
  const { path, queryStringParameters } = event;
  const params = queryStringParameters || {};
  const sortedParams = Object.keys(params).sort().reduce((result, key) => {
    result[key] = params[key];
    return result;
  }, {});
  
  return `${path}:${JSON.stringify(sortedParams)}`;
}

async function fetchData(params) {
  // Simulate data fetching
  await new Promise(resolve => setTimeout(resolve, 100));
  
  return {
    data: 'Fresh data',
    timestamp: new Date().toISOString(),
    params: params
  };
}
```

## Production Patterns

### Error Monitoring and Alerting
```javascript
// netlify/functions/error-handler.js
const fetch = require('node-fetch');

// Global error handler wrapper
const withErrorHandler = (handler) => {
  return async (event, context) => {
    try {
      return await handler(event, context);
    } catch (error) {
      await reportError(error, event, context);
      
      return {
        statusCode: 500,
        body: JSON.stringify({
          error: 'Internal server error',
          requestId: generateRequestId()
        })
      };
    }
  };
};

async function reportError(error, event, context) {
  const errorReport = {
    message: error.message,
    stack: error.stack,
    timestamp: new Date().toISOString(),
    function: context.functionName,
    requestId: context.awsRequestId,
    event: {
      httpMethod: event.httpMethod,
      path: event.path,
      headers: event.headers,
      queryStringParameters: event.queryStringParameters
    },
    environment: process.env.NODE_ENV
  };
  
  // Log to console (Netlify captures these)
  console.error('Function Error:', JSON.stringify(errorReport));
  
  // Send to external monitoring services
  if (process.env.SENTRY_DSN) {
    await sendToSentry(errorReport);
  }
  
  if (process.env.SLACK_WEBHOOK_URL) {
    await sendSlackAlert(errorReport);
  }
}

async function sendToSentry(errorReport) {
  try {
    await fetch(process.env.SENTRY_DSN, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(errorReport)
    });
  } catch (err) {
    console.error('Failed to send to Sentry:', err);
  }
}

async function sendSlackAlert(errorReport) {
  try {
    await fetch(process.env.SLACK_WEBHOOK_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        text: `🚨 Function Error: ${errorReport.message}`,
        attachments: [{
          color: 'danger',
          fields: [
            { title: 'Function', value: errorReport.function, short: true },
            { title: 'Method', value: errorReport.event.httpMethod, short: true },
            { title: 'Path', value: errorReport.event.path, short: false },
            { title: 'Error', value: errorReport.message, short: false }
          ]
        }]
      })
    });
  } catch (err) {
    console.error('Failed to send Slack alert:', err);
  }
}

function generateRequestId() {
  return Date.now().toString(36) + Math.random().toString(36).substr(2);
}

// Usage example
exports.handler = withErrorHandler(async (event, context) => {
  // Your function logic here
  const result = await riskyOperation();
  
  return {
    statusCode: 200,
    body: JSON.stringify(result)
  };
});

async function riskyOperation() {
  // This might throw an error
  throw new Error('Something went wrong!');
}
```

### Health Check and Status Monitoring
```javascript
// netlify/functions/health.js
exports.handler = async (event, context) => {
  const health = {
    status: 'healthy',
    timestamp: new Date().toISOString(),
    version: process.env.COMMIT_REF || 'unknown',
    environment: process.env.NODE_ENV || 'unknown',
    checks: {}
  };
  
  try {
    // Database health check
    const dbStart = Date.now();
    await checkDatabase();
    health.checks.database = {
      status: 'healthy',
      responseTime: Date.now() - dbStart
    };
  } catch (error) {
    health.status = 'unhealthy';
    health.checks.database = {
      status: 'unhealthy',
      error: error.message
    };
  }
  
  try {
    // External service health check
    const extStart = Date.now();
    await checkExternalService();
    health.checks.externalService = {
      status: 'healthy',
      responseTime: Date.now() - extStart
    };
  } catch (error) {
    health.status = 'unhealthy';
    health.checks.externalService = {
      status: 'unhealthy',
      error: error.message
    };
  }
  
  // Memory usage check
  const memUsage = process.memoryUsage();
  health.checks.memory = {
    status: 'healthy',
    heapUsed: Math.round(memUsage.heapUsed / 1024 / 1024),
    heapTotal: Math.round(memUsage.heapTotal / 1024 / 1024)
  };
  
  const statusCode = health.status === 'healthy' ? 200 : 503;
  
  return {
    statusCode,
    headers: {
      'Content-Type': 'application/json',
      'Cache-Control': 'no-cache'
    },
    body: JSON.stringify(health, null, 2)
  };
};

async function checkDatabase() {
  // Implement database connectivity check
  // throw new Error('Database connection failed');
}

async function checkExternalService() {
  // Check external service availability
  const response = await fetch('https://api.external-service.com/health', {
    timeout: 5000
  });
  
  if (!response.ok) {
    throw new Error(`External service returned ${response.status}`);
  }
}
```

---

## Resources
- [Netlify Functions Documentation](https://docs.netlify.com/functions/overview/)
- [Netlify Edge Functions](https://docs.netlify.com/edge-functions/overview/)
- [Netlify Forms](https://docs.netlify.com/forms/setup/)
- [Netlify Identity](https://docs.netlify.com/visitor-access/identity/)

---
*Originally compiled from various sources. Contributions welcome!*