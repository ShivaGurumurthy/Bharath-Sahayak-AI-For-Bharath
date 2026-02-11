# Bharat Sahayak - Requirements Document

## 1. Project Overview

**Project Name:** Bharat Sahayak  
**Tagline:** Voice-first multilingual AI assistant for accessing government schemes and public welfare programs in India

### 1.1 Problem Statement

India offers thousands of government schemes including scholarships, subsidies, skill development programs, and healthcare benefits. However, citizens face significant barriers in accessing these opportunities:

- Information is fragmented across multiple government portals
- Content uses complex bureaucratic language
- Low digital literacy among target demographics
- English-centric interfaces exclude rural and semi-urban populations
- Citizens lack awareness of eligibility criteria
- No personalized guidance or assistance available

As a result, millions of eligible citizens miss out on welfare programs designed to support them.

### 1.2 Proposed Solution

Bharat Sahayak is an AI-powered assistant that bridges this gap by:

- Accepting queries in natural, conversational language
- Supporting Indian regional languages
- Leveraging AWS Bedrock (Large Language Model) to simplify scheme information
- Matching user profiles with eligible schemes
- Explaining benefits in accessible language
- Providing structured, easy-to-understand responses

This is a prototype developed for hackathon demonstration purposes.

### 1.3 Target Users

- Rural citizens with limited digital access
- Students seeking educational scholarships
- Farmers looking for agricultural subsidies
- Job seekers exploring skill development programs
- Citizens with low digital literacy
- Semi-urban communities

## 2. Objectives

### 2.1 Primary Objectives

- Demonstrate AI-powered simplification of government scheme information
- Showcase multilingual capability for inclusive access
- Provide personalized scheme matching based on user input
- Create a working prototype using AWS AI services

### 2.2 Success Criteria

- System successfully processes natural language queries
- AI generates accurate, simplified explanations
- Response time under 5 seconds
- Clean, intuitive user interface
- Stable demo-ready prototype

## 3. Functional Requirements

### 3.1 Core Features

**FR-1: Query Input**
- System must accept user queries in natural language text format
- Input field must support Unicode characters for Indian languages

**FR-2: Language Selection**
- User must be able to select preferred language from dropdown
- MVP supports English and Hindi (minimum)

**FR-3: Scheme Dataset**
- System must load predefined dataset of 5-10 government schemes
- Dataset must include: scheme name, eligibility criteria, benefits, application process

**FR-4: AI Processing**
- System must construct structured prompts with scheme data and user query
- System must send prompts to Amazon Bedrock
- System must receive and parse AI-generated responses

**FR-5: Response Display**
- System must display simplified explanations including:
  - Scheme name
  - Eligibility requirements
  - Key benefits
  - How to apply
- Output must be formatted for readability

**FR-6: Error Handling**
- System must handle invalid queries gracefully
- System must provide helpful feedback when no schemes match

### 3.2 Optional Features (Time Permitting)

**FR-7: Voice Input**
- Integration with Amazon Transcribe for speech-to-text conversion

**FR-8: Voice Output**
- Integration with Amazon Polly for text-to-speech responses

## 4. Non-Functional Requirements

### 4.1 Performance

**NFR-1:** Response time should not exceed 5 seconds under normal conditions  
**NFR-2:** System should handle concurrent demo requests without degradation

### 4.2 Usability

**NFR-3:** Interface must be simple and intuitive for low digital literacy users  
**NFR-4:** Text must be readable with appropriate font sizes and contrast  
**NFR-5:** UI must be responsive for different screen sizes

### 4.3 Reliability

**NFR-6:** System must maintain stability during hackathon demonstration  
**NFR-7:** Error states must not crash the application

### 4.4 Security

**NFR-8:** No sensitive personal data should be stored  
**NFR-9:** AWS credentials must not be exposed in client-side code

### 4.5 Maintainability

**NFR-10:** Code must be well-commented for team understanding  
**NFR-11:** Architecture must be clearly documented for judges

## 5. MVP Scope

### 5.1 In Scope

- Single-page web interface
- Text input functionality
- Language selection (English + Hindi)
- Static dataset of 5-10 schemes
- AWS Bedrock integration
- Simplified AI-generated responses
- Clean result display

### 5.2 Out of Scope

- Mobile application development
- Full backend infrastructure
- Real-time scheme scraping from government portals
- Production-grade authentication
- Database integration
- Multi-user session management
- Deployment to production environment

## 6. Constraints

### 6.1 Team Constraints

- Team of 3 students
- No prior AI model development experience
- Limited hackathon timeframe (typically 24-48 hours)

### 6.2 Technical Constraints

- Must use AWS AI services (Bedrock mandatory)
- No custom model training
- Prototype-level implementation only
- Static scheme dataset (no live data integration)

### 6.3 Resource Constraints

- Limited AWS free tier usage
- No budget for production infrastructure
- Localhost or simple static hosting only

## 7. Assumptions

- AWS Bedrock access is available to the team
- Internet connectivity is stable during development and demo
- Judges understand this is a prototype, not production system
- Static scheme data is sufficient for demonstration
- Users have basic smartphone or computer access

## 8. Future Enhancements

### 8.1 Voice-First Experience

- Full voice interface with conversational AI
- IVR integration for feature phone users
- WhatsApp chatbot integration

### 8.2 Data & Intelligence

- Real-time synchronization with government databases
- State-specific scheme filtering
- Personalized recommendations based on user history

### 8.3 Accessibility

- Multilingual expansion to 10+ Indian languages
- Offline kiosk deployment in rural areas
- SMS-based query system

### 8.4 Infrastructure

- Production-grade backend with DynamoDB
- User authentication and profile management
- Analytics dashboard for scheme awareness tracking
- API for third-party integrations

## 9. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| AWS Bedrock API latency | High | Implement loading indicators, optimize prompts |
| Limited scheme dataset | Medium | Curate 5-10 diverse, high-impact schemes |
| Language translation accuracy | Medium | Use simple prompts, test with native speakers |
| Demo environment failure | High | Test thoroughly, have backup demo video |
| Time constraints | High | Focus on core features, document future scope |

## 10. Success Metrics (Demo)

- Successfully processes 3+ different query types
- Generates accurate scheme matches
- Demonstrates multilingual capability
- Explains architecture clearly to judges
- Shows scalability vision convincingly
