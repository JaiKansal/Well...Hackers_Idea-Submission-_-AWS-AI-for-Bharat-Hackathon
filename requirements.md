# ManoSathi Mental Health Platform - Requirements

## 1. Overview

ManoSathi is a comprehensive mental health support platform designed to provide accessible, culturally-sensitive therapeutic support to users across India. The platform combines AI-powered conversational therapy, journaling with intelligent analysis, mood tracking, crisis intervention features, and educational resources.

**Target Users:** Young adults (18-35) in India seeking mental health support, stress management, and emotional wellness tools.

**Core Value Proposition:** Provide 24/7 accessible, culturally-aware mental health support through AI-powered conversations, personalized insights, evidence-based therapeutic techniques, and clinically validated resources.

---

## 2. User Stories & Acceptance Criteria

### 2.1 Authentication & User Management

#### 2.1.1 User Registration
**As a** new user  
**I want to** create an account with email/password or Google OAuth  
**So that** I can access personalized mental health support

**Acceptance Criteria:**
- User can sign up with email and password
- Password must be at least 8 characters with uppercase, lowercase, and number
- User can sign up with Google OAuth (popup on web, redirect on mobile)
- User profile is automatically created in Firestore upon registration
- Password strength indicator is displayed during registration
- Email validation is performed before account creation
- Error messages are clear and actionable

#### 2.1.2 User Authentication
**As a** returning user  
**I want to** sign in to my account securely  
**So that** I can access my previous conversations and journal entries

**Acceptance Criteria:**
- User can sign in with email/password
- User can sign in with Google OAuth
- "Remember me" option persists session
- Password reset functionality via email
- Session management with automatic token refresh
- Platform-aware OAuth (popup on web, redirect on mobile)
- Protected routes redirect unauthenticated users to login

#### 2.1.3 User Onboarding
**As a** new user  
**I want to** complete an onboarding questionnaire  
**So that** the AI can provide personalized support

**Acceptance Criteria:**
- Onboarding flow collects: age range, student/working status, primary stressors, preferred language
- User cannot access main features until onboarding is complete
- Onboarding data is stored in user profile
- User can update preferences later in settings
- Onboarding completion status is tracked

### 2.2 AI Companion Chat

#### 2.2.1 Conversational Therapy
**As a** user  
**I want to** chat with an AI companion about my feelings and concerns  
**So that** I can receive empathetic support and guidance

**Acceptance Criteria:**
- User can send text messages to AI companion
- AI responds with empathetic, culturally-aware messages
- Conversation history is maintained within session
- AI uses previous messages for context (last 30 messages)
- AI detects user's language automatically (Hindi, English, mixed)
- AI adapts communication style based on user profile
- Messages display with timestamps
- Loading indicator shown while AI generates response
- Support for markdown formatting (bold, bullet points)

#### 2.2.2 Crisis Detection & Intervention
**As a** user in distress  
**I want** the system to recognize crisis situations  
**So that** I can receive immediate help and resources

**Acceptance Criteria:**
- System detects crisis keywords and sentiment in real-time
- Crisis levels: none, low, moderate, high, severe
- High/severe crisis triggers immediate helpline information
- Crisis resources include AASRA and other Indian helplines
- AI provides supportive crisis-specific responses
- User can continue conversation after crisis intervention
- Crisis events are logged for analytics (anonymized)

#### 2.2.3 Chat Session Management
**As a** user  
**I want to** manage multiple chat conversations  
**So that** I can organize different topics or time periods

**Acceptance Criteria:**
- User can create new chat sessions
- User can view list of previous chat sessions
- Each session shows preview of first message
- Sessions display last message timestamp and message count
- User can rename chat sessions
- User can delete chat sessions
- Current session is highlighted in sidebar
- Mobile-responsive sidebar with overlay

#### 2.2.4 Long-Term Memory System
**As a** user  
**I want** the AI to remember important facts about me across sessions  
**So that** I don't have to repeat myself

**Acceptance Criteria:**
- System extracts and stores key facts from conversations
- Facts include: personal details, preferences, relationships, goals, challenges
- Memory is updated every 10 messages to optimize performance
- AI retrieves relevant memories for context in new conversations
- Memories persist across chat sessions
- User facts are stored securely in Firestore

### 2.3 Journal Feature

#### 2.3.1 Journal Entry Creation
**As a** user  
**I want to** write daily journal entries with mood tracking  
**So that** I can reflect on my thoughts and emotions

**Acceptance Criteria:**
- User can create new journal entries with title and content
- User selects mood: Amazing, Good, Okay, Low, Rough (with emojis)
- Entry content supports multi-line text
- Character count displayed while typing
- Entries are saved to Firestore with timestamps
- User receives confirmation when entry is saved

#### 2.3.2 AI Journal Analysis
**As a** user  
**I want** detailed AI-powered insights on my journal entries  
**So that** I can understand my thought patterns and receive therapeutic guidance

**Acceptance Criteria:**
- AI analysis triggers automatically when entry is created/updated
- Analysis generates the following specific sections:
  - **Conversational Response:** Warm, empathetic feedback from ManoSathi
  - **Therapeutic Perspective:** Professional psychological insight
  - **Thought Patterns:** Identification of cognitive distortions or patterns
  - **Emotional Nuance:** Deep emotional analysis beyond surface mood
  - **Try This:** Gentle, actionable suggestion or exercise
  - **Key Themes:** List of recurring topics or themes
- Analysis is displayed with specific icons and color-coded cards
- Analysis supports multiple languages (Hindi, English, etc.)
- Analysis appears within seconds of saving entry

#### 2.3.3 Journal History & Management
**As a** user  
**I want to** view, edit, and manage my past journal entries  
**So that** I can track my emotional journey over time

**Acceptance Criteria:**
- User can view list of past journal entries (newest first)
- Each entry shows: mood emoji, title, date, content preview, AI insights
- User can edit existing entries
- User can view edit history for each entry
- User can delete journal entries with confirmation
- Entries update in real-time using Firestore listeners
- Compact, mobile-friendly layout

### 2.4 Wellness Tools

#### 2.4.1 Mental Health Check-In
**As a** user  
**I want to** complete daily mental health check-ins  
**So that** I can track my wellness over time

**Acceptance Criteria:**
- User can access check-in questionnaire from home page
- Questions assess mood, stress, sleep, energy, social connection
- Responses are saved with timestamp
- Check-in history is stored in user's subcollection
- User can view past check-in results

#### 2.4.2 Breathing Exercise
**As a** user feeling anxious  
**I want** guided breathing exercises  
**So that** I can calm down quickly

**Acceptance Criteria:**
- User can access breathing exercise from home page
- Visual animation guides inhale/exhale cycles
- Configurable duration and breathing pattern
- Calming UI with smooth animations
- Exercise can be paused/resumed

#### 2.4.3 Daily Wisdom (Dynamic Quotes)
**As a** user  
**I want to** see a new inspiring quote every day  
**So that** I can stay motivated and positive

**Acceptance Criteria:**
- Quotes are fetched dynamically from an external API (e.g., Quotable)
- Robust fallback list of 30+ mental health-focused quotes for offline use
- "Inspire Me" button allows user to refresh the quote manually
- Loading states and smooth transitions for quote updates

#### 2.4.4 Recommended Resources
**As a** user  
**I want** to read curated mental health articles  
**So that** I can educate myself on topics like anxiety and sleep

**Acceptance Criteria:**
- Display curated list of articles (e.g., Understanding Anxiety, Sleep Hygiene)
- Articles include title, description, read time, and category icons
- Clicking a resource navigates to the full article view

#### 2.4.5 Clinical Validation
**As a** user  
**I want to** know that the app is clinically sound  
**So that** I can trust the advice and features

**Acceptance Criteria:**
- Dedicated page displaying clinical validation details
- Profile of clinical advisor (Priti Gupta, M.S. Psychology)
- List of validated therapeutic techniques (CBT, Mindfulness)
- Clear disclaimers about the app's role as a support tool (not replacement for therapy)

### 2.5 Dashboard & Analytics

#### 2.5.1 Personal Dashboard
**As a** user  
**I want to** see my mental health statistics and progress  
**So that** I can understand my wellness trends

**Acceptance Criteria:**
- Dashboard displays: total chats, journal entries, check-ins completed
- Recent activity summary
- Mood trends over time
- Dashboard only shows if user has activity data
- Responsive design for mobile and desktop

### 2.6 User Profile & Settings

#### 2.6.1 Profile Management
**As a** user  
**I want to** view and update my profile information  
**So that** I can keep my details current

**Acceptance Criteria:**
- User can view profile: name, email, photo, bio, age, gender, location
- User can upload profile photo
- User can edit profile fields
- Changes are saved to Firestore
- Profile photo is stored in Firebase Storage

#### 2.6.2 Settings & Preferences
**As a** user  
**I want to** customize my app preferences  
**So that** the experience matches my needs

**Acceptance Criteria:**
- User can change preferred language
- User can adjust communication style (formal/casual)
- User can update notification preferences
- Settings are persisted across sessions
- User can sign out from settings
- **Mobile Access:** Settings page must be accessible from the mobile navigation menu

### 2.7 Admin Dashboard (Internal)

#### 2.7.1 Beta Analytics Dashboard
**As an** admin/founder  
**I want to** view aggregated user analytics  
**So that** I can understand product usage and improve the platform

**Acceptance Criteria:**
- Dashboard shows: total users, activation rate, retention metrics
- Metrics include: D1, D2, D7 retention rates
- First session quality breakdown (0 msg, 1 msg, 2+ msg)
- Last interaction analysis (drop-off proxy)
- Returning user behavior tracking
- Language-specific metrics
- Crisis event tracking
- Drop-off analysis by day
- User table with recent activity
- Dashboard is only accessible to admin users
- Real-time data from Firestore betaAnalytics collection

### 2.8 Subscription & Usage Limits

#### 2.8.1 Usage Tracking
**As a** user  
**I want** my usage to be tracked fairly  
**So that** I understand my subscription limits

**Acceptance Criteria:**
- System tracks message count per user
- Free tier: 50 messages per month
- Usage counter increments only for valid AI responses (not fallbacks)
- Usage resets monthly
- User can view remaining messages

### 2.9 Multi-Language Support

#### 2.9.1 Internationalization
**As a** user  
**I want** the app in my preferred language  
**So that** I can use it comfortably

**Acceptance Criteria:**
- App supports 14+ Indian languages: Hindi, English, Tamil, Telugu, Bengali, Gujarati, Marathi, Kannada, Malayalam, Punjabi, Assamese, Odia, Urdu, Sanskrit
- Language detection for user messages
- UI translations using i18next
- Language preference stored in user profile
- AI responds in detected/preferred language

### 2.10 Mobile App Support

#### 2.10.1 Capacitor Integration
**As a** mobile user  
**I want** a native mobile app experience  
**So that** I can access support on my phone

**Acceptance Criteria:**
- App is built with Capacitor for Android
- Platform detection for mobile-specific features
- OAuth uses redirect flow on mobile (popup on web)
- Responsive design adapts to mobile screens
- Touch-friendly UI elements
- Mobile-optimized navigation (hamburger menu)

---

## 3. Non-Functional Requirements

### 3.1 Performance
- AI responses generated within 5 seconds
- Journal analysis completed within 10 seconds
- Real-time updates for chat and journal using Firestore listeners
- Optimized memory updates (every 10 messages, not every message)

### 3.2 Security
- All user data encrypted in transit (HTTPS)
- Firebase Authentication for secure user management
- Firestore security rules enforce user data isolation
- Admin routes protected with role-based access control
- Sensitive data (API keys) stored in environment variables

### 3.3 Scalability
- Firebase Functions with auto-scaling (max 10 instances)
- Firestore indexes for efficient queries
- Cloud Functions timeout: 120s for chat, 540s for journal analysis
- Memory allocation: 1GiB for chat, 512MiB for journal

### 3.4 Reliability
- Error handling with user-friendly messages
- Fallback responses if AI service fails
- Retry logic for transient failures
- Graceful degradation when services are unavailable
- Offline support for critical features (Resources, Quotes)

### 3.5 Usability
- Intuitive navigation with clear visual hierarchy
- Consistent design language (Tailwind CSS)
- Accessibility-compliant UI components
- Loading states for all async operations
- Toast notifications for user feedback

### 3.6 Cultural Sensitivity
- AI trained on Indian cultural context
- Respectful of diverse religious and social backgrounds
- Language-appropriate communication styles
- Crisis resources specific to India (AASRA, etc.)

---

## 4. Technical Constraints

### 4.1 Technology Stack
- **Frontend:** React 18.3, TypeScript 5.9, Vite 6.3
- **Styling:** Tailwind CSS 3.4
- **Backend:** Firebase Functions (Node.js)
- **Database:** Firestore
- **Authentication:** Firebase Auth
- **Storage:** Firebase Storage
- **AI:** Google Cloud AI (Gemini)
- **Mobile:** Capacitor 8.0

### 4.2 Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)

### 4.3 API Dependencies
- Firebase SDK 11.1.0
- Google Cloud AI API
- Gemini API for AI responses
- Quotable API (for inspirational quotes)

---

## 5. Future Enhancements (Out of Scope for v1.0)

- Video/audio therapy sessions
- Group support communities
- Professional therapist matching
- Advanced analytics with ML insights
- Wearable device integration
- Family/caregiver portal
- Medication tracking
- Appointment scheduling
- Insurance integration
- Offline mode support for chat

---

## 6. Success Metrics

### 6.1 User Engagement
- Activation rate: >60% (users who complete onboarding + send 2+ messages)
- D7 retention: >20%
- Average session duration: >3 minutes
- Messages per user: >5

### 6.2 Therapeutic Effectiveness
- Crisis intervention success rate: >80% continue after crisis
- User satisfaction: >4/5 stars
- Repeat usage: >30% return within 7 days

### 6.3 Technical Performance
- AI response time: <5 seconds (95th percentile)
- App load time: <3 seconds
- Error rate: <1%
- Uptime: >99.5%

---

**Document Version:** 1.1  
**Last Updated:** February 15, 2026  
**Status:** In Progress
