# System Design: Arna (AI Mental Health Platform)

## 1. System Architecture

The Arna platform is composed of three main interconnected subsystems:
1.  **CBT Web Portal (Next.js App)**: The primary user interface for account management, dashboard, and self-guided therapy tools.
2.  **AI Client Interface (Next.js App)**: A specialized real-time interface for video/voice calls with the AI agent.
3.  **AI Agent Backend (Python)**: The core intelligence engine that processes audio/video streams and generates responses.

### High-Level Architecture Diagram
```mermaid
graph TD
    User[User] -->|HTTPS| CBT[CBT Web Portal (Next.js)]
    User -->|HTTPS/WebRTC| Client[AI Client Interface (Next.js)]
    
    subgraph "Frontend Layer"
        CBT
        Client
    end
    
    subgraph "Real-Time Infrastructure"
        LK[LiveKit Cloud]
    end
    
    subgraph "Backend Intelligence"
        Agent[Python Voice Agent]
        DeepFace[DeepFace Emotion Detection]
        LLM[OpenAI GPT-4]
        STT[Deepgram STT]
        TTS[OpenAI TTS]
    end
    
    subgraph "Data Layer"
        Firebase[Firebase (Auth & Firestore)]
    end

    Client <-->|WebRTC Signaling| LK
    Client <-->|Media Stream| LK
    
    LK <-->|Media Stream| Agent
    
    Agent -->|Video Frame| DeepFace
    Agent -->|Audio Stream| STT
    STT -->|Text| LLM
    DeepFace -->|Emotion Context| LLM
    LLM -->|Response Text| TTS
    TTS -->|Audio Stream| LK
    
    CBT -->|Read/Write| Firebase
    Client -->|Read/Write| Firebase
    Agent -->|Log Session| Firebase
```

## 2. Component Design

### 2.1. CBT Portal (`/Major Project/CBT`)
- **Framework**: Next.js 15 (App Router).
- **Key Pages**:
    - `page.tsx`: Authenticated Dashboard (Breathing, Activities, Next Session).
    - `login/`, `signup/`: Authentication flows.
    - `activities/`: Interactive modules (Mood Tracker, Journal).
    - `metrics/`: Analytics charts using `recharts`.
- **State Management**: React Context (`AuthContext`) for user session.
- **Styling**: Tailwind CSS with Framer Motion for animations (breathing exercises).

### 2.2. AI Client (`/Major Project/client`)
- **Framework**: Next.js 14 (Pages Router).
- **Purpose**: Dedicated "Room" interface for the therapy session.
- **Integration**: Uses `livekit-client` to connect to the WebRTC room.
- **Features**:
    - Camera/Microphone management.
    - Connection status indicators.
    - Real-time visualization of AI speech (audio visualizer).

### 2.3. AI Agent Backend (`/Major Project/server`)
- **Runtime**: Python.
- **Framework**: `livekit-agents` framework.
- **Pipeline**:
    1.  **Input**: Receives Audio and Video tracks from LiveKit Room.
    2.  **Vision Processing**:
        - Captures video frames periodically.
        - Uses `DeepFace` to analyze facial expressions (Happy, Sad, Neutral, etc.).
        - Injects "System Messages" into the LLM context: *"The user looks [Emotion]. Use this to inform your response."*
    3.  **Audio Processing**:
        - `Deepgram` transcribes user speech in real-time.
    4.  **Intelligence**:
        - `OpenAI GPT-4` receives transcript + emotion context.
        - Generates empathetic, clinically-informed responses.
    5.  **Output**:
        - `OpenAI TTS` converts response to natural speech.
        - Audio is streamed back to the user via LiveKit.

## 3. Data Design (Firebase Firestore)

### Collections Structure

#### `users` (Collection)
Stores user profile and aggregate data.
```json
{
  "uid": "string (PK)",
  "name": "string",
  "email": "string",
  "createdAt": "timestamp",
  "sessionCount": "number",
  "lastSession": {
    "summary": "string",
    "date": "timestamp",
    "emotions": ["string"]
  },
  "nextSessionDate": "timestamp"
}
```

#### `sessions` (Collection)
Detailed logs of therapy sessions.
```json
{
  "sessionId": "string (PK)",
  "userId": "string (FK)",
  "startedAt": "timestamp",
  "endedAt": "timestamp",
  "duration": "number",
  "summary": "string",
  "transcript": [
    { "role": "user|agent", "content": "string", "timestamp": "number" }
  ],
  "sentimentScore": "number"
}
```

#### `activities` (Collection)
Logs of completed wellness activities.
```json
{
  "activityId": "string (PK)",
  "userId": "string (FK)",
  "type": "breathing|journal|mood",
  "data": {
    "moodRating": "number",
    "journalEntry": "string",
    "duration": "number"
  },
  "timestamp": "timestamp"
}
```

## 4. UI/UX Design Guidelines

### 4.1. Color Palette
- **Primary**: Amber/Warm Orange (Promotes warmth, energy, and comfort).
  - Used in: Buttons, Highlights, Active States.
- **Backgrounds**: Soft Amber gradients (`from-amber-50 to-amber-100`) and White.
  - Creates a calming, non-clinical atmosphere.
- **Text**: Dark Amber/Brown (`text-amber-900`) for softer contrast than pure black.

### 4.2. Typography
- Modern sans-serif (Inter or similar) for readability.
- Large, friendly headings.

### 4.3. Micro-interactions
- **Breathing Exercise**: Pulsing circle animation synced with instruction text.
- **Transitions**: Smooth page transitions using `Framer Motion` (`opacity`, `y-slide`).
- **Hover Effects**: Subtle lift (`scale: 1.05`) on cards and buttons.

## 5. Security & Privacy
- **Transport Security**: All WebRTC streams are encrypted (DTLS/SRTP).
- **Data Retention**: Video frames are processed in-memory and discarded immediately after analysis. They are NOT stored.
- **Access Control**: strictly enforced via Firebase Auth UIDs. Users can only access their own records.
