# 🧠 MyMindSpace: AI-Powered Mental Wellness Companion

An AI-driven companion designed to provide accessible, confidential, and empathetic mental wellness support for the youth in India.

## 📖 Table of Contents

- [🎯 Project Overview](#-project-overview)
- [✨ Core Features](#-core-features)
- [🏛️ Technical Architecture](#️-technical-architecture)
- [🗺️ Project Ecosystem](#️-project-ecosystem)
- [📊 Development Status](#-development-status)
- [🛠️ Technology Stack](#️-technology-stack)

## 🎯 Project Overview

### The Problem
Mental wellness is a critical, yet often neglected, aspect of life for young adults in India. Faced with immense academic and social pressure, many hesitate to seek help due to:
- Cultural stigma around mental health
- High costs of professional therapy
- Lack of accessible resources
- Fear of judgment

### Our Solution
MyMindSpace bridges this gap by providing a safe, private, and non-judgmental digital space where users can take the crucial first step towards understanding and improving their mental well-being. By leveraging Google Cloud's generative AI, we offer a personalized companion that understands, guides, and empowers users on their wellness journey.


## ✨ Core Features


### 🖊️ 1. AI-Powered Journaling
*"A Journal That Understands"*
- Advanced LLMs with Named Entity Recognition (NER)
- Automatic mood pattern identification and theme recognition
- Empathetic AI reflections and personalized prompts
- Privacy-focused with federated learning

### 🧘 2. Guided Meditation & Personalized Yoga
- AI "Guru" that adapts to user goals and progress
- Generative voice guidance for meditation sessions
- Camera-based pose feedback (with user consent)
- Goal-based routine customization

### 📊 3. Digital Twin Dashboard
- Central wellness journey visualization hub
- Mood, activity, and journal correlation analysis
- AI-powered personal trigger identification
- Curated suggestions and actionable insights

### 💪 4. Conversation & Confidence Coaching
- Gamified social practice scenarios
- AI role-playing partner for safe conversation practice
- Reinforcement Learning adaptation
- Real-time feedback and improvement tracking

### 🏥 5. AI-Assisted Therapy & Professional Handoff
- CBT-based guided therapy sessions
- Crisis triage system with immediate support
- Professional helpline integration
- Session summaries for seamless therapist handoff

## 🏛️ Technical Architecture

Our platform is built on a modern, scalable, and decoupled microservices architecture:

```
📱 Frontend (In Development)  🌐 Backend (Complete)     🗄️ Database (Complete)
┌─────────────────┐          ┌─────────────────┐       ┌─────────────────┐
│ React Native    │ ←→ HTTP →│ Node.js/Express │ ←→SDK→│ Firebase        │
│ Redux Toolkit   │          │ Google Cloud    │       │ Firestore       │
│ Data Viz        │          │ Docker/Run      │       │ Collections     │
└─────────────────┘          └─────────────────┘       └─────────────────┘
                                     ↕ HTTP
                             ┌─────────────────┐
                             │ AI Services     │
                             │ Google Vertex   │
                             │ Custom LLMs     │
                             └─────────────────┘
```

## 🗺️ Project Ecosystem

Our architecture is composed of specialized microservices across multiple repositories:

### 🤖 AI & Machine Learning Services

#### Journaling Engine
- **Component Integration (2, 3, 4)**: [`MyMindSpace/final_comp_2_3_4_integration`](https://github.com/MyMindSpace/final_comp_2_3_4_integration)
- **Gemini Engine Integration (5, 6, 7)**: [`MyMindSpace/Gemini_Engine_comp_6_7`](https://github.com/MyMindSpace/Gemini_Engine_comp_6_7)

#### Therapy Models
- **Core Therapy Model (Lightweight)**: [`MyMindSpace/therapy-small_boy`](https://github.com/MyMindSpace/therapy-small_boy)
- **Advanced Therapy Model (Comprehensive)**: [`MyMindSpace/Therapy-Big_boy`](https://github.com/MyMindSpace/Therapy-Big_boy)

#### Meditation & Wellness Module
- **Guided Meditation AI**: [`MyMindSpace/Meditation_module`](https://github.com/MyMindSpace/Meditation_module)

#### Speech Services
- **Speech-to-Text (STT)**: [`MyMindSpace/STT`](https://github.com/MyMindSpace/STT)
- **Text-to-Speech (TTS)**: [`MyMindSpace/TTS`](https://github.com/MyMindSpace/TTS)

### 🗄️ Data & Persistence Layer

#### Vector Databases
- **Memory Embedding DB**: [`MyMindSpace/MemoryEmbeddingDB`](https://github.com/MyMindSpace/MemoryEmbeddingDB)
- **Semantic Search DB**: [`MyMindSpace/SementicSearchDB`](https://github.com/MyMindSpace/SementicSearchDB)
- **Chat Embedding DB**: [`MyMindSpace/ChatEmbeddingDB`](https://github.com/MyMindSpace/ChatEmbeddingDB)

#### Feature Engineering
- **Event & Temporal Features (NoSQL)**: [`MyMindSpace/EventTemporalFeatures`](https://github.com/MyMindSpace/EventTemporalFeatures)

### 🌐 Backend Services
- **Email Notification Service**: [`MyMindSpace/EmailService`](https://github.com/MyMindSpace/EmailService)
- **Core Backend API**: *[Repository link to be added]*
- **Authentication Service**: *[Repository link to be added]*

### 📱 Frontend Application
- **Digital Twin Dashboard Frontend**: [`MyMindSpace/DigitalTwinFrontend`](https://github.com/MyMindSpace/DigitalTwinFrontend)
- **Main Mobile Application**: *[Repository link to be added]*

## 📊 Development Status

### ✅ **COMPLETED COMPONENTS**

#### Backend API (Node.js/Express)
- **Status**: ✅ Production-ready
- **Features**: 
  - JWT authentication with Firebase
  - 5 core dashboard API endpoints
  - Google Cloud Run containerization
  - AI service integration (Vertex AI)
  - Comprehensive security and error handling

#### CRUD Services Layer
- **Status**: ✅ Production-ready
- **Features**:
  - 4 comprehensive service modules (Journal, Mood, Activity, Skill)
  - Firebase Firestore integration
  - Robust validation and analytics
  - Gamification system (10 predefined skills)
  - Complete test suite

#### Firebase Infrastructure
- **Status**: ✅ Fully configured
- **Components**:
  - Firestore database with security rules
  - Service account authentication
  - Optimized indexes for all queries
  - Data seeding and deployment scripts

### 🚧 **IN DEVELOPMENT**

#### Digital Twin Dashboard (Current Priority)
- **API Endpoints**: All 5 endpoints complete and tested
- **Data Sources**: Integrated mood, journal, activity, and skill data
- **Frontend**: React Native implementation in progress

### 📋 **NEXT PRIORITIES**

1. **React Native App Setup** - Navigation, state management, authentication
2. **Dashboard UI Implementation** - Charts, visualizations, interactive insights
3. **Journal Feature Frontend** - AI feedback interface, mood selection
4. **Advanced AI Features** - Voice journaling, real-time sentiment analysis

## 🛠️ Technology Stack

| Area | Technology |
|------|------------|
| **Mobile Frontend** | React Native, Redux Toolkit |
| **Backend** | Node.js, Express.js, Microservices |
| **Database** | Firebase Firestore, Vector Databases |
| **AI / ML** | Google Vertex AI, Gemini, Custom LLMs |
| **Authentication** | Firebase Authentication (JWT) |
| **Deployment** | Docker, Google Cloud Run (Serverless) |

## 🎨 Design Philosophy

### User Experience Priorities
- **Cultural Sensitivity**: Designed specifically for Indian youth context
- **Privacy First**: Local data processing and end-to-end encryption
- **Accessibility**: Simple, intuitive interfaces for all users
- **Gamification**: Encouraging progress without creating pressure

### Technical Priorities
- **Scalability**: Cloud-native architecture for growth
- **Security**: User data isolation and comprehensive protection
- **Performance**: Optimized queries and efficient data loading
- **Reliability**: Comprehensive error handling and graceful degradation

---

<div align="center">

*This README serves as the central index for the entire MyMindSpace project ecosystem.*

</div>
