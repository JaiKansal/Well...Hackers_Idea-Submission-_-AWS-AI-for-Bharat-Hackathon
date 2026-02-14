# ManoSathi Mental Health Platform - Design Document

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Web App    │  │ Android App  │  │   iOS App    │      │
│  │  (React +    │  │ (Capacitor)  │  │ (Capacitor)  │      │
│  │  TypeScript) │  │              │  │              │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   Firebase Services                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │     Auth     │  │  Firestore   │  │   Storage    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│  ┌──────────────┐  ┌──────────────┐                        │
│  │  Functions   │  │   Hosting    │                        │
│  └──────────────┘  └──────────────┘                        │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   AI Services Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Google AI   │  │   Memory     │  │   Crisis     │      │
│  │   (Gemini)   │  │   Manager    │  │  Detection   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Component Architecture

**Frontend Components:**
- `App.tsx` - Main application router and auth wrapper
- `AuthProvider.tsx` - Authentication context and state management
- `HomePage.tsx` - Dashboard with quick actions
- `Chat.tsx` - AI companion chat interface
- `Journal.tsx` - Journaling with AI analysis (detailed insights)
- `CheckIn.tsx` - Mental health questionnaire
- `Breathe.tsx` - Guided breathing exercises
- `DailyWisdom.tsx` - Dynamic quotes with API integration
- `RecommendedResources.tsx` - Educational articles library
- `ClinicalValidationPage.tsx` - Trust and validation information
- `ProfilePage.tsx` - User profile management
- `SettingsPage.tsx` - App preferences
- `BetaDashboard.tsx` - Admin analytics (internal)

**Backend Services (Firebase Functions):**
- `generateEmpathicResponse` - AI chat response generation
- `analyzeJournalEntry` - Firestore trigger for detailed journal AI analysis
- `updateConversationMemory` - Long-term memory extraction
- `syncBetaAnalytics` - User analytics tracking

**Core Services:**
- `firebaseService.ts` - Firebase SDK wrapper
- `aiOrchestrator.ts` - AI request coordination
- `googleCloudAI.ts` - Google AI API integration
- `memoryManager.ts` - Long-term memory system
- `conversationSummarizer.ts` - Context summarization
- `crisisDetection.ts` - Crisis keyword detection
- `languageDetection.ts` - Auto language detection
- `betaAnalyticsService.ts` - Usage analytics

---

## 2. Data Models

### 2.1 User Profile (Firestore: `users/{uid}`)

```typescript
interface UserProfile {
  uid: string;
  email: string;
  displayName: string;
  photoURL?: string;
  createdAt: Date;
  lastLoginAt: Date;
  onboardingComplete: boolean;
  
  // Extended profile
  age?: number;
  gender?: string;
  location?: string;
  bio?: string;
  interests?: string[];
  
  // Preferences
  preferences: {
    language: 'hindi' | 'english' | 'mixed';
    communicationStyle: 'formal' | 'casual';
  };
}
```

### 2.2 Journal Entry (Firestore: `journal_entries/{entryId}`)

```typescript
interface JournalEntry {
  entryId: string;
  userId: string;
  title: string;
  content: string;
  mood: 'very_happy' | 'happy' | 'neutral' | 'sad' | 'very_sad';
  emotions: string[];
  tags: string[];
  isPrivate: boolean;
  createdAt: Date;
  updatedAt: Date;
  
  aiInsights?: {
    sentimentScore?: number;
    sentimentMagnitude?: number;
    keyThemes?: string[];
    positiveMentions?: string[];
    negativeMentions?: string[];
    potentialTriggers?: string[];
    copingMentioned?: string[];
    riskFlags?: string[];
    summary?: string;
    
    // New Detailed Insights
    conversationalResponse?: string;   // Warm, empathetic reply
    therapeuticPerspective?: string;   // Clinical insight
    thoughtPatterns?: string;          // Cognitive distortions
    emotionalNuance?: string;          // Deep emotional analysis
    tryThis?: string;                  // Actionable suggestion
    
    analysisTimestamp?: Date;
    modelVersion?: string;
    detectedLanguage?: string;
  };
}
```

**Subcollection:** `journal_entries/{entryId}/revisions/{revisionId}`
- Stores previous versions when entry is edited
- Same structure as JournalEntry plus `revisionNumber` and `editedAt`

### 2.3 Chat Session (Firestore: `chat_sessions/{sessionId}`)

```typescript
interface ChatSession {
  sessionId: string;
  userId: string;
  messages: Message[];
  lastMessageAt: Date;
  updatedAt: Date;
  title?: string; // User-defined or auto-generated
}

interface Message {
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
}
```

### 2.4 User Memory (Firestore: `user_memories/{userId}`)

```typescript
interface UserMemory {
  userId: string;
  facts: UserFact[];
  lastUpdated: Date;
}

interface UserFact {
  category: 'personal' | 'preferences' | 'relationships' | 'goals' | 'challenges';
  fact: string;
  confidence: number;
  extractedAt: Date;
  source: 'chat' | 'journal' | 'onboarding';
}
```

### 2.5 Beta Analytics (Firestore: `betaAnalytics/{uid}`)

```typescript
interface BetaAnalytics {
  uid: string;
  signupDate: Date;
  lastActiveAt: Date;
  
  // Activation metrics
  activatedUser: boolean; // Onboarding + 2+ messages
  firstSessionMessageCount: number;
  firstSessionDurationSeconds: number;
  
  // Retention metrics
  day1Active: boolean;
  day2Active: boolean;
  day7Active: boolean;
  daysActiveFirst7: number;
  dropOffDay?: number;
  
  // Engagement metrics
  sessionsPerActiveDay: number;
  averageUserMessageLength: number;
  journalsCreatedCount: number;
  checkinsCompletedCount: number;
  
  // Feature usage
  usedChat: boolean;
  usedJournal: boolean;
  usedCheckin: boolean;
  usedBreathe: boolean;
  
  // Crisis tracking
  crisisFlagTriggered: boolean;
  continuedAfterCrisis: boolean;
  
  // Drop-off analysis
  lastInteractionType: 'chat' | 'journal' | 'checkin' | 'onboarding';
  lastMoodScore?: number;
  
  // User profile
  preferredLanguage: string;
  ageRange: string;
  studentOrWorking: string;
  primaryStressor: string;
  acquisitionSource: string;
}
```

### 2.6 Check-In (Firestore: `users/{uid}/checkins/{checkInId}`)

```typescript
interface CheckIn {
  checkInId: string;
  userId: string;
  timestamp: Date;
  responses: {
    mood: number; // 1-10
    stress: number;
    sleep: number;
    energy: number;
    socialConnection: number;
  };
  notes?: string;
}
```

---

## 3. API Design

### 3.1 Firebase Functions

#### 3.1.1 generateEmpathicResponse (Callable)

**Purpose:** Generate AI-powered therapeutic chat response

**Input:**
```typescript
{
  userMessage: string;
  userId: string;
  previousMessages: { role: string; content: string }[];
  userProfile: { ... };
  currentState: { ... };
  assessmentScores: { ... };
  therapeuticGoals?: string[];
}
```

**Output:**
```typescript
{
  message: string;
  interventionType: string;
  activityRecommendations: any[];
  emotionalSupport: { ... };
  riskAssessment: { ... };
  culturalAdaptation: { ... };
  followUp: { ... };
  resources: { ... };
}
```

#### 3.1.2 analyzeJournalEntry (Firestore Trigger)

**Purpose:** Automatically analyze journal entries with AI

**Trigger:** `onDocumentWritten('journal_entries/{entryId}')`

**Processing Flow:**
1. Check if entry already has AI insights (skip if yes)
2. Skip if entry is a revision
3. Extract content and mood from entry
4. Call Google AI (Gemini Flash) for multi-dimensional analysis
5. **Generate Detailed Insights:**
   - `conversationalResponse`
   - `therapeuticPerspective`
   - `thoughtPatterns`
   - `emotionalNuance`
   - `tryThis`
   - `keyThemes`
6. Detect language and adapt response
7. Update entry document with `aiInsights` field
8. Set `analyzedAt` timestamp

---

## 4. AI Integration Design

### 4.1 Google Cloud AI (Gemini)

**Model:** `gemini-1.5-flash`

**Configuration:**
- Temperature: 0.7
- Max tokens: 2048
- Top-p: 0.95
- Top-k: 40

**Therapeutic System Prompt:**
```
You are ManoSathi, a warm, empathetic mental health companion for Indian youth.
Core Principles:
1. Empathy First: Validate emotions before offering solutions
2. Cultural Sensitivity: Respect Indian values, family dynamics, social norms
3. Crisis Awareness: Detect and respond to crisis situations immediately
4. Evidence-Based: Use CBT, DBT, mindfulness techniques
5. Language Flexibility: Respond in user's preferred language (Hindi/English/mixed)

Response Style:
- Warm, conversational, non-judgmental
- Use simple language, avoid jargon
- Reference Indian cultural context when relevant
```

### 4.2 Memory System Architecture

**Hybrid Memory Strategy:**
1. **Short-Term Memory (Session Context)**: Last 30 messages in conversation.
2. **Long-Term Memory (Persistent Facts)**: Extracted every 10 messages, stored in `user_memories`.

---

## 5. UI/UX Design

### 5.1 Design System

**Color Palette:**
- Primary: `#10b981` (Emerald green)
- Secondary: `#6366f1` (Indigo)
- Accent: `#f59e0b` (Amber)
- Background: `#FAFAF8` (Off-white)
- Text: `#1e293b` (Slate)

### 5.2 Key Screens

#### 5.2.1 Home Page
- Hero section with greeting
- Daily Wisdom (Dynamic Quote)
- Dashboard stats (if user has activity)
- Primary CTA: "Chat with AI"
- Secondary actions: Journal, Breathe, Check-In
- Recommended Resources (Articles)

#### 5.2.2 Journal Page
- Editor (mood selector, textarea)
- History list with entries
- **AI Insights Rendering**:
  - 💬 **Response** card
  - 🧠 **Therapeutic Perspective** card
  - 🔍 **Thought Patterns** card
  - 💭 **Emotional Nuance** card
  - 💡 **Try This** card
  - 🏷️ **Key Themes** tags

#### 5.2.3 Clinical Validation
- Trust page showcasing clinical advisor (Priti Gupta)
- Validated techniques listing
- Safety disclaimers

---

## 6. Security Design

### 6.1 Authentication & Authorization
- Firebase Authentication (Email/Pass, Google)
- Firestore Security Rules (User isolation)

### 6.2 Data Privacy
- Encryption in transit (HTTPS) and at rest (Firestore)
- Data minimization
- Access control (No PII exposed to admin dashboard)

---

## 7. Performance Optimization

### 7.1 Frontend Optimization
- Code splitting (Lazy load routes)
- Dynamic imports for heavy components
- Minification and compression (Vite build)

### 7.2 Backend Optimization
- Firestore indexed queries
- Firebase Functions cold start optimization
- AI context window management

---

## 8. Deployment Architecture

### 8.1 Environments
- **Development:** Local emulators
- **Production:** Firebase Hosting, Functions, Firestore

### 8.2 Mobile Deployment
- **Android:** Capacitor (`npx cap sync android`)
- **iOS:** Capacitor (`npx cap sync ios`)

### 8.3 CI/CD Pipeline
- Build: `npm run build`
- Deploy: `firebase deploy`

---

## 9. Scalability Considerations

- **DB:** Firestore auto-scaling
- **Compute:** Functions auto-scaling (up to 10 instances)
- **AI:** Gemini API quota management

---

## 10. Correctness & Testing

- **Auth:** User isolation tests
- **Data Integrity:** Journal persistence tests
- **AI:** Response timeout and correctness validation
- **Mobile:** Responsive layout testing on simulators

---

**Document Version:** 1.1  
**Last Updated:** February 15, 2026  
**Status:** In Progress
