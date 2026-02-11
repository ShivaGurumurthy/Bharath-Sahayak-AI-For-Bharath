# Bharat Sahayak - Design Document

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────┐
│   User      │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────┐
│     Web UI (Frontend)           │
│  - Input field                  │
│  - Language selector            │
│  - Results display              │
└──────────┬──────────────────────┘
           │
           ▼
┌─────────────────────────────────┐
│  Application Layer              │
│  - Query processing             │
│  - Prompt construction          │
│  - Response formatting          │
└──────────┬──────────────────────┘
           │
           ▼
┌─────────────────────────────────┐
│    Amazon Bedrock               │
│  - LLM inference                │
│  - Natural language processing  │
└──────────┬──────────────────────┘
           │
           ▼
┌─────────────────────────────────┐
│    Formatted Response           │
│  - Scheme matches               │
│  - Simplified explanations      │
└─────────────────────────────────┘
```

### 1.2 Component Architecture

**Frontend Layer**
- Technology: HTML5, CSS3, JavaScript (or React)
- Responsibilities: User interaction, input validation, result rendering
- Hosting: Static hosting (local or S3)

**Application Layer**
- Technology: Lightweight Node.js or client-side JavaScript
- Responsibilities: Prompt engineering, API orchestration, response parsing
- Deployment: Minimal backend or serverless (AWS Lambda)

**AI Layer**
- Service: Amazon Bedrock (Claude or Titan model)
- Responsibilities: Natural language understanding, scheme matching, response generation

**Data Layer**
- Storage: Static JSON file
- Content: Curated government scheme information

## 2. Component Breakdown

### 2.1 Frontend Components

**Input Component**
- Text input field with placeholder text
- Character limit indicator
- Submit button
- Language dropdown (English, Hindi)

**Display Component**
- Loading state indicator
- Result cards with scheme information
- Error message display
- Clear/reset functionality

**Styling**
- Mobile-first responsive design
- High contrast for readability
- Simple, clean interface
- Minimal animations

### 2.2 Application Logic

**Query Processor**
```javascript
function processQuery(userInput, language, schemes) {
  // Validate input
  // Construct prompt with context
  // Call Bedrock API
  // Parse response
  // Format for display
}
```

**Prompt Constructor**
```javascript
function buildPrompt(query, schemes, language) {
  const systemContext = "You are Bharat Sahayak...";
  const schemeData = JSON.stringify(schemes);
  const userQuery = query;
  return `${systemContext}\n\nSchemes: ${schemeData}\n\nUser: ${userQuery}`;
}
```

**Response Parser**
```javascript
function parseResponse(bedrockOutput) {
  // Extract scheme matches
  // Format eligibility criteria
  // Structure benefits
  // Return display object
}
```

### 2.3 Data Structure

**Scheme Object Schema**
```json
{
  "id": "PM_KISAN",
  "name": "PM-KISAN Samman Nidhi",
  "category": "Agriculture",
  "eligibility": {
    "occupation": "Farmer",
    "landHolding": "Up to 2 hectares",
    "citizenship": "Indian"
  },
  "benefits": {
    "amount": "₹6000 per year",
    "frequency": "Three installments",
    "mode": "Direct bank transfer"
  },
  "applicationProcess": {
    "method": "Online/CSC",
    "documents": ["Aadhaar", "Bank details", "Land records"],
    "portal": "pmkisan.gov.in"
  },
  "description": "Income support for small farmers"
}
```

## 3. Data Flow

### 3.1 Request Flow

1. User enters query: "I am a farmer with 1 acre land"
2. User selects language: Hindi
3. Frontend validates input
4. Application layer loads scheme dataset
5. Prompt is constructed with:
   - System instructions
   - All scheme data
   - User query
   - Language preference
6. Request sent to Amazon Bedrock
7. Bedrock processes and generates response
8. Application parses response
9. Frontend displays formatted results

### 3.2 Response Flow

```
Bedrock Output → JSON Parsing → Data Validation → UI Rendering
```

## 4. AWS Integration Details

### 4.1 Amazon Bedrock Integration

**Model Selection**
- Primary: Anthropic Claude (claude-v2 or claude-instant)
- Alternative: Amazon Titan

**API Configuration**
```javascript
const bedrockConfig = {
  region: 'us-east-1',
  modelId: 'anthropic.claude-v2',
  maxTokens: 1000,
  temperature: 0.3,  // Lower for consistent responses
  topP: 0.9
};
```

**Request Structure**
```javascript
{
  "prompt": "<constructed_prompt>",
  "max_tokens_to_sample": 1000,
  "temperature": 0.3,
  "top_p": 0.9,
  "stop_sequences": ["\n\nHuman:"]
}
```

### 4.2 Optional: Amazon Transcribe

**Use Case:** Convert voice input to text

**Configuration**
```javascript
{
  "languageCode": "hi-IN",  // Hindi
  "mediaFormat": "wav",
  "sampleRate": 16000
}
```

### 4.3 Optional: Amazon Polly

**Use Case:** Convert text response to speech

**Configuration**
```javascript
{
  "voiceId": "Aditi",  // Hindi voice
  "outputFormat": "mp3",
  "engine": "neural"
}
```

### 4.4 AWS SDK Setup

```javascript
import { BedrockRuntimeClient, InvokeModelCommand } from "@aws-sdk/client-bedrock-runtime";

const client = new BedrockRuntimeClient({
  region: "us-east-1",
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY
  }
});
```

## 5. Prompt Engineering Approach

### 5.1 System Prompt Template

```
You are Bharat Sahayak, an AI assistant helping Indian citizens understand government welfare schemes in simple, accessible language.

Your role:
- Explain schemes in clear, non-bureaucratic language
- Match user profiles with eligible schemes
- Provide accurate information only from the provided dataset
- Never invent or hallucinate schemes
- Be empathetic and encouraging
- Respond in the user's preferred language

Guidelines:
- Use simple vocabulary (avoid jargon)
- Structure responses clearly
- Highlight key eligibility criteria
- Explain benefits in practical terms
- Provide actionable next steps

Available Schemes:
{SCHEME_DATASET}

User Query: {USER_INPUT}

Language: {LANGUAGE_PREFERENCE}

Provide a structured response with:
1. Matched scheme name
2. Eligibility (am I eligible?)
3. Benefits (what will I get?)
4. How to apply (what should I do?)
```

### 5.2 Prompt Optimization Strategies

- **Context Window Management:** Include only relevant schemes if dataset grows
- **Few-Shot Examples:** Add 1-2 example Q&A pairs for consistency
- **Output Formatting:** Request JSON or structured text for easier parsing
- **Language Handling:** Explicitly instruct model on language switching
- **Hallucination Prevention:** Emphasize "only use provided data"

### 5.3 Sample Prompts

**Example 1: Student Query**
```
User: "I am a 19 year old student from SC category looking for scholarship"
Expected Output: Match with post-matric scholarship schemes, explain eligibility
```

**Example 2: Farmer Query**
```
User: "मैं एक किसान हूं, मेरे पास 1 एकड़ जमीन है" (Hindi)
Expected Output: Match PM-KISAN, respond in Hindi
```

## 6. Deployment Strategy

### 6.1 Prototype Deployment

**Option 1: Localhost**
- Run simple HTTP server
- Demo on local machine
- No deployment complexity

**Option 2: Static Hosting (S3)**
- Upload HTML/CSS/JS to S3 bucket
- Enable static website hosting
- Use CloudFront for HTTPS (optional)

**Option 3: Serverless (Lambda + API Gateway)**
- Frontend: S3 static hosting
- Backend: Lambda function for Bedrock calls
- API Gateway for REST endpoint

### 6.2 Recommended MVP Approach

```
Frontend (HTML/JS) → AWS Lambda → Amazon Bedrock
         ↓
    S3 Static Hosting
```

**Benefits:**
- No server management
- Pay-per-use pricing
- Easy to demo
- Scalable architecture

### 6.3 Environment Configuration

```bash
# .env file
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=<your-key>
AWS_SECRET_ACCESS_KEY=<your-secret>
BEDROCK_MODEL_ID=anthropic.claude-v2
```

## 7. Scalability Vision

### 7.1 Production Architecture (Future)

```
User → CloudFront → API Gateway → Lambda → Bedrock
                         ↓
                    DynamoDB (user profiles, query logs)
                         ↓
                    S3 (scheme database)
                         ↓
                    EventBridge (scheduled updates)
```

### 7.2 Scaling Considerations

**Data Layer**
- Move from static JSON to DynamoDB
- Implement caching with ElastiCache
- Real-time sync with government APIs

**Compute Layer**
- Lambda concurrency limits
- API Gateway throttling
- Bedrock quota management

**Multi-Channel Support**
- WhatsApp Business API integration
- IVR system with Amazon Connect
- SMS gateway with SNS

**Monitoring**
- CloudWatch for logs and metrics
- X-Ray for distributed tracing
- Cost monitoring with AWS Cost Explorer

## 8. Security Considerations

### 8.1 Prototype Security

- Store AWS credentials in environment variables (never in code)
- Use IAM roles with minimal permissions
- Enable CORS only for demo domain
- No user authentication required for MVP

### 8.2 Production Security (Future)

- Implement Cognito for user authentication
- Encrypt data at rest and in transit
- API rate limiting and throttling
- Input sanitization and validation
- Regular security audits
- Compliance with data protection regulations

## 9. Testing Strategy

### 9.1 Manual Testing Checklist

- [ ] Query processing with different user profiles
- [ ] Language switching (English ↔ Hindi)
- [ ] Invalid input handling
- [ ] Response time measurement
- [ ] UI responsiveness on different devices
- [ ] Error state display

### 9.2 Demo Test Cases

| Test Case | Input | Expected Output |
|-----------|-------|-----------------|
| Student scholarship | "19 year old student, SC category" | Post-matric scholarship details |
| Farmer subsidy | "Farmer with 1 acre land" | PM-KISAN scheme |
| Invalid query | "Weather forecast" | Graceful error message |
| Hindi query | "मुझे छात्रवृत्ति चाहिए" | Hindi response with schemes |

## 10. Limitations & Trade-offs

### 10.1 Current Limitations

- **Static Dataset:** Only 5-10 schemes, not comprehensive
- **No Personalization:** No user profiles or history
- **Limited Languages:** Only English and Hindi in MVP
- **No Voice:** Text-only interface (voice optional)
- **No Verification:** Cannot verify user eligibility claims
- **Offline Access:** Requires internet connectivity

### 10.2 Technical Trade-offs

| Decision | Trade-off | Rationale |
|----------|-----------|-----------|
| Static JSON | No real-time updates | Faster development, demo-sufficient |
| Client-side logic | Exposed code | Simpler architecture, no backend needed |
| Single model | No fallback | Cost-effective, sufficient for prototype |
| No database | No persistence | Reduces complexity, not needed for demo |

## 11. Demo Presentation Strategy

### 11.1 Demo Flow

1. **Introduction (1 min)**
   - Problem statement
   - Target users

2. **Live Demo (3 min)**
   - Show English query
   - Show Hindi query
   - Highlight AI simplification

3. **Architecture Explanation (2 min)**
   - AWS Bedrock integration
   - Prompt engineering approach

4. **Future Vision (1 min)**
   - Scalability
   - Multi-channel support

### 11.2 Key Talking Points

- "AI democratizes access to government welfare"
- "Multilingual support for digital inclusion"
- "Scalable AWS architecture"
- "Voice-first future for low literacy users"

## 12. Development Timeline

**Day 1 (8 hours)**
- Hour 1-2: Setup AWS, create scheme dataset
- Hour 3-4: Build basic UI
- Hour 5-6: Integrate Bedrock API
- Hour 7-8: Test and refine prompts

**Day 2 (8 hours)**
- Hour 1-2: Add Hindi language support
- Hour 3-4: Improve UI/UX
- Hour 5-6: End-to-end testing
- Hour 7-8: Prepare demo and documentation

---

**Document Version:** 1.0  
**Last Updated:** February 2026  
**Team:** Bharat Sahayak Development Team
```
