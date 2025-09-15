# Software Requirements Specifications (SRS)
## Ivorian Reality - Modern Real Estate Platform

**Version:** 1.0  
**Date:** December 2024  
**Client:** Ivorian Reality  
**Target Country:** Côte d'Ivoire  

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [General Description](#2-general-description)
3. [Functional Requirements](#3-functional-requirements)
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [System Architecture](#5-system-architecture)
6. [User Interfaces](#6-user-interfaces)
7. [Security](#7-security)
8. [Localization and Internationalization](#8-localization-and-internationalization)
9. [Phase 2 - AI Integration](#9-phase-2---ai-integration)
10. [Acceptance Criteria](#10-acceptance-criteria)
11. [Glossary](#11-glossary)

---

## 1. Introduction

### 1.1 Objective

This document defines the functional and non-functional requirements for the development of **Ivorian Reality**, a modern real estate web platform designed for the Ivorian market. The application aims to replicate the efficiency and functionality of duproprio.com in Quebec, adapted to the specificities of the real estate market in Côte d'Ivoire.

### 1.2 Scope

Ivorian Reality will allow users to:
- Manage real estate listings (complete CRUD)
- Perform advanced searches and filters
- Authenticate securely
- Interact according to three distinct roles: Administrator, Buyer, Seller

### 1.3 Definitions and Acronyms

| Term | Definition |
|------|------------|
| **CRUD** | Create, Read, Update, Delete - Basic data operations |
| **API** | Application Programming Interface |
| **SRS** | Software Requirements Specifications |
| **UI/UX** | User Interface / User Experience |
| **AI** | Artificial Intelligence |
| **ML** | Machine Learning |
| **JWT** | JSON Web Token |
| **REST** | Representational State Transfer |

### 1.4 References

- duproprio.com - Reference platform
- Local Côte d'Ivoire regulations
- OWASP security standards
- WCAG 2.1 accessibility guidelines

---

## 2. General Description

### 2.1 Product Perspective

Ivorian Reality is a progressive web application (PWA) accessible via modern browsers, optimized for the Ivorian real estate market. The application will be developed with a modular architecture allowing future scalability.

### 2.2 Main Features

1. **Multi-role authentication system**
2. **Complete real estate listing management**
3. **Advanced search and filtering engine**
4. **Integrated messaging system**
5. **Favorites and alerts management**
6. **Role-based personalized dashboard**

### 2.3 User Classes

#### 2.3.1 Administrator
- **Responsibilities:** Global platform management, moderation, user support
- **Permissions:** Complete access to all features, user management, reports

#### 2.3.2 Buyer
- **Responsibilities:** Property search, contact with sellers, profile management
- **Permissions:** Consultation, search, favorites, messaging, alerts

#### 2.3.3 Seller
- **Responsibilities:** Listing publication and management, responding to inquiries
- **Permissions:** CRUD listings, messaging, view statistics, contact management

### 2.4 General Constraints

- **Legal:** Compliance with Ivorian data protection regulations
- **Technical:** Compatibility with local infrastructure
- **Cultural:** French interface, adaptation to local practices
- **Economic:** Business model adapted to local purchasing power

---

## 3. Functional Requirements

### 3.1 Authentication and User Management

#### 3.1.1 User Registration
- **FR-001:** User can register with email, password, first name, last name
- **FR-002:** Email validation required before account activation
- **FR-003:** Role selection (Buyer/Seller) during registration
- **FR-004:** Email uniqueness verification
- **FR-005:** Password policy: minimum 8 characters, uppercase, lowercase, numbers

#### 3.1.2 User Login
- **FR-006:** Login via email/password
- **FR-007:** Session management with JWT
- **FR-008:** "Remember me" with long-duration token
- **FR-009:** Login attempt limitation (5 attempts, 15 min lockout)

#### 3.1.3 Password Management
- **FR-010:** Reset via email with secure token
- **FR-011:** Password change in user profile
- **FR-012:** Password history (prohibition of reusing last 5 passwords)

### 3.2 Real Estate Listing Management (CRUD)

#### 3.2.1 Listing Creation
- **FR-013:** Only sellers can create listings
- **FR-014:** Required fields: title, property type, location, price, area, description
- **FR-015:** Photo upload (minimum 1, maximum 20, JPG/PNG/WebP formats)
- **FR-016:** Automatic or manual geolocation
- **FR-017:** Categorization: Apartment, House, Land, Office, Commercial
- **FR-018:** Status: Draft, Published, Archived, Sold

#### 3.2.2 Listing Consultation
- **FR-019:** Detailed display with photo gallery, map, complete information
- **FR-020:** View system and statistics for seller
- **FR-021:** Social media sharing
- **FR-022:** Listing printing
- **FR-023:** Inappropriate listing reporting

#### 3.2.3 Listing Modification
- **FR-024:** Only the owner can modify their listing
- **FR-025:** Modification history
- **FR-026:** Notification to favorites in case of important modification
- **FR-027:** Administrator validation of modifications (optional)

#### 3.2.4 Listing Deletion
- **FR-028:** Deletion by owner or administrator
- **FR-029:** Logical deletion (recovery possible for 30 days)
- **FR-030:** Deletion notification to favorites

### 3.3 Search and Filtering System

#### 3.3.1 Basic Search
- **FR-031:** Search by keywords in title and description
- **FR-032:** Search by location (city, neighborhood, address)
- **FR-033:** Search by property type
- **FR-034:** Search by price range
- **FR-035:** Search by area

#### 3.3.2 Advanced Filters
- **FR-036:** Filter by number of rooms
- **FR-037:** Filter by number of bedrooms
- **FR-038:** Filter by number of bathrooms
- **FR-039:** Filter by amenities (air conditioning, parking, garden, etc.)
- **FR-040:** Filter by publication date
- **FR-041:** Filter by status (available, sold, pending)

#### 3.3.3 Results Display
- **FR-042:** List and grid display
- **FR-043:** Sort by price, area, date, relevance
- **FR-044:** Results pagination (20 per page)
- **FR-045:** Interactive map with property geolocation
- **FR-046:** Search criteria saving

### 3.4 Messaging System

#### 3.4.1 Inter-user Communication
- **FR-047:** Private messaging between buyers and sellers
- **FR-048:** Real-time notifications
- **FR-049:** Conversation history
- **FR-050:** Attachments (photos, documents)
- **FR-051:** Predefined message templates

### 3.5 Favorites and Alerts Management

#### 3.5.1 Favorites System
- **FR-052:** Add/remove listings to favorites
- **FR-053:** Organize favorites by categories
- **FR-054:** Share favorite lists
- **FR-055:** Notifications of modifications on favorites

#### 3.5.2 Personalized Alerts
- **FR-056:** Create alerts based on search criteria
- **FR-057:** Email/SMS notifications for matching new listings
- **FR-058:** Alert management (activation/deactivation/modification)

### 3.6 Dashboard

#### 3.6.1 Buyer Dashboard
- **FR-059:** Recent favorites
- **FR-060:** Active alerts
- **FR-061:** Search history
- **FR-062:** Unread messages
- **FR-063:** Personalized recommendations

#### 3.6.2 Seller Dashboard
- **FR-064:** My listings (published, drafts, archived)
- **FR-065:** View and contact statistics
- **FR-066:** Received messages
- **FR-067:** Listing performance
- **FR-068:** Visit calendar

#### 3.6.3 Administrator Dashboard
- **FR-069:** Global platform statistics
- **FR-070:** User management
- **FR-071:** Listing moderation
- **FR-072:** Reports and analytics
- **FR-073:** Report management

---

## 4. Non-Functional Requirements

### 4.1 Performance

- **NFR-001:** Response time < 2 seconds for 95% of requests
- **NFR-002:** Support for 1000 concurrent users
- **NFR-003:** Initial page load < 3 seconds
- **NFR-004:** Image optimization (lazy loading, compression)
- **NFR-005:** Caching of frequently accessed data

### 4.2 Security

- **NFR-006:** HTTPS encryption mandatory
- **NFR-007:** Protection against XSS, CSRF, SQL Injection attacks
- **NFR-008:** Validation and sanitization of all user inputs
- **NFR-009:** Audit trail of sensitive actions
- **NFR-010:** Encrypted data backup

### 4.3 Availability

- **NFR-011:** Minimum 99.5% uptime
- **NFR-012:** Scheduled maintenance outside peak hours
- **NFR-013:** Business continuity plan (RTO < 4 hours)
- **NFR-014:** 24/7 monitoring of critical services

### 4.4 Usability

- **NFR-015:** Responsive interface (mobile-first)
- **NFR-016:** WCAG 2.1 level AA accessibility
- **NFR-017:** Support for modern browsers (Chrome, Firefox, Safari, Edge)
- **NFR-018:** Intuitive interface requiring < 5 minutes of learning

### 4.5 Scalability

- **NFR-019:** Microservices architecture
- **NFR-020:** Horizontally scalable database
- **NFR-021:** CDN for static resources
- **NFR-022:** Load-based auto-scaling

---

## 5. System Architecture

### 5.1 General Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend API   │    │   Database      │
│   (React/Vue)   │◄──►│   (Node.js)     │◄──►│   (PostgreSQL)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │              ┌─────────────────┐              │
         │              │   File Storage  │              │
         └──────────────►│   (AWS S3)      │◄─────────────┘
                        └─────────────────┘
```

### 5.2 Recommended Technologies

#### 5.2.1 Frontend
- **Framework:** React.js or Vue.js
- **UI Library:** Material-UI or Ant Design
- **State Management:** Redux or Vuex
- **Maps:** Google Maps API or OpenStreetMap
- **PWA:** Service Workers

#### 5.2.2 Backend
- **Runtime:** Node.js with Express.js
- **Authentication:** JWT + Passport.js
- **ORM:** Sequelize or TypeORM
- **File Upload:** Multer
- **Email:** Nodemailer or SendGrid

#### 5.2.3 Database
- **Primary:** PostgreSQL
- **Cache:** Redis
- **Search:** Elasticsearch (optional)

#### 5.2.4 Infrastructure
- **Cloud:** AWS or Azure
- **CDN:** CloudFront or CloudFlare
- **Monitoring:** New Relic or DataDog

---

## 6. User Interfaces

### 6.1 Main Pages

#### 6.1.1 Home Page
- Hero section with quick search
- Featured listings
- Market statistics
- User testimonials

#### 6.1.2 Search Page
- Main search bar
- Side filters
- Grid/list results
- Interactive map

#### 6.1.3 Listing Page
- Photo gallery
- Detailed information
- Location map
- Contact form
- Similar listings

#### 6.1.4 Dashboard
- Side navigation
- Customized widgets
- Visual statistics
- Quick actions

### 6.2 Design System

#### 6.2.1 Color Palette
- **Primary:** #2E7D32 (Real estate green)
- **Secondary:** #1976D2 (Trust blue)
- **Accent:** #FF6F00 (Energy orange)
- **Neutral:** #424242, #757575, #BDBDBD

#### 6.2.2 Typography
- **Main font:** Inter or Roboto
- **Base size:** 16px
- **Hierarchy:** H1 (32px), H2 (24px), H3 (20px), Body (16px)

---

## 7. Security

### 7.1 Authentication and Authorization

- **JWT Tokens:** 24h expiration, 30-day refresh token
- **Rate Limiting:** 100 requests/minute per IP
- **CORS:** Strict configuration of authorized domains
- **Helmet.js:** HTTP security headers

### 7.2 Data Protection

- **Encryption:** AES-256 for sensitive data
- **Hashing:** bcrypt for passwords (salt rounds: 12)
- **Validation:** Joi or Yup for schema validation
- **Sanitization:** DOMPurify to prevent XSS

### 7.3 Compliance

- **GDPR:** Consent management and right to be forgotten
- **Ivorian law:** Compliance with local regulations
- **Audit:** Detailed logs of sensitive actions

---

## 8. Localization and Internationalization

### 8.1 Supported Languages

- **French (Côte d'Ivoire):** Primary language
- **English:** Secondary language (optional)

### 8.2 Local Adaptations

#### 8.2.1 Currency and Pricing
- **Currency:** CFA Franc (XOF)
- **Format:** 1,000,000 FCFA
- **Conversion:** Multi-currency support (optional)

#### 8.2.2 Geolocation
- **Main cities:** Abidjan, Yamoussoukro, Bouaké, San-Pédro
- **Neighborhoods:** Integration of Abidjan neighborhoods
- **Coordinates:** Ivorian coordinate system

#### 8.2.3 Property Types
- **Residential:** Apartment, Villa, Studio, Room
- **Commercial:** Office, Commercial space, Warehouse
- **Land:** Buildable land, Agricultural land

---

## 9. Phase 2 - AI Integration

### 9.1 Planned AI Features

#### 9.1.1 Personalized Recommendations
- **ML-001:** Recommendation algorithm based on history
- **ML-002:** User preference analysis
- **ML-003:** Similar property suggestions
- **ML-004:** Prediction of properties that might interest

#### 9.1.2 Intelligent Chatbot
- **AI-001:** Virtual assistant to answer questions
- **AI-002:** Property search assistance
- **AI-003:** Automated customer support
- **AI-004:** WhatsApp/SMS integration

#### 9.1.3 Predictive Analytics
- **AI-005:** Automatic price estimation
- **AI-006:** Market trend analysis
- **AI-007:** Demand prediction
- **AI-008:** Personalized market alerts

#### 9.1.4 Image Recognition
- **AI-009:** Automatic detection of property characteristics
- **AI-010:** Automatic photo moderation
- **AI-011:** Automatic description generation
- **AI-012:** Visual fraud detection

### 9.2 AI Technologies

- **Machine Learning:** TensorFlow.js or PyTorch
- **NLP:** Natural Language Processing for chatbot
- **Computer Vision:** OpenCV for image analysis
- **APIs:** Google AI, Azure Cognitive Services

---

## 10. Acceptance Criteria

### 10.1 Functional Tests

- **TC-001:** All defined use cases work correctly
- **TC-002:** Secure authentication for 3 user types
- **TC-003:** Complete CRUD of listings without errors
- **TC-004:** Search and filtering return relevant results
- **TC-005:** Messaging works between users

### 10.2 Performance Tests

- **TC-006:** Response time < 2 seconds under normal conditions
- **TC-007:** Support for 1000 concurrent users
- **TC-008:** Optimized image loading
- **TC-009:** Responsive interface on all devices

### 10.3 Security Tests

- **TC-010:** Protection against OWASP Top 10 attacks
- **TC-011:** Sensitive data encryption
- **TC-012:** Validation of all user inputs
- **TC-013:** Secure session management

### 10.4 Usability Tests

- **TC-014:** Intuitive interface for new users
- **TC-015:** WCAG 2.1 compliance accessibility
- **TC-016:** Coherent and logical navigation
- **TC-017:** Clear and useful error messages

---

## 11. Glossary

| Term | Definition |
|------|------------|
| **Listing** | Publication of a real estate property for sale or rent |
| **Real Estate Property** | Land property (apartment, house, land, etc.) |
| **CRUD** | Create, Read, Update, Delete - Basic data operations |
| **Favorites** | Listings saved by the user for later consultation |
| **Filter** | Selection criterion to refine search results |
| **Geolocation** | Geographic position of a property on a map |
| **JWT** | JSON Web Token - Secure authentication standard |
| **PWA** | Progressive Web App - Web application with native features |
| **Responsive** | Design adaptive to different screen sizes |
| **UX/UI** | User Experience / User Interface - User experience and interface |

---

**Document prepared by:** Software Architecture Team  
**Revision date:** December 2024  
**Next revision:** January 2025  

---

*This document constitutes the contractual basis for the development of Ivorian Reality. Any modification must be approved by stakeholders and documented in a new version.*
