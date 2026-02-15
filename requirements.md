# Project Requirements: Arna (AI Mental Health Platform)

## 1. Project Overview
**Arna** is a comprehensive AI-powered mental health platform designed to provide accessible, personalized, and empathetic counseling. It leverages advanced AI for real-time voice and video interactions, Computer-Based Therapy (CBT) tools, and emotional state tracking to support users in their mental well-being journey.

**Theme**: "Improving healthcare through technology"
**Developer Team**: 4D Devs

## 2. User Roles
- **Patient/User**: Individuals seeking mental health support, therapy, or self-improvement tools.
- **Administrator**: System admins responsible for monitoring platform usage, user management, and system health.

## 3. Functional Requirements

### 3.1. Authentication & User Management
- **Secure Sign-up/Login**: Users (Patients) must be able to create accounts and log in securely using Email/Password or Social providers (Google).
- **User Profile**: Users can manage their personal details, view session history, and track progress.
- **Session Management**: Secure session handling to protect sensitive health data (HIPAA compliant conceptual design).

### 3.2. Core Features (CBT Platform)
- **Dashboard**: A central hub displaying:
    - Welcome message with personalized greeting.
    - Upcoming therapy session schedule.
    - Quick access to wellness activities.
    - Summary of the last therapy session (key insights, emotions).
    - Quick breathing exercise widget.
- **Wellness Activities**:
    - **Breathing Meditation**: Guided exercises with visual cues (inhale, hold, exhale).
    - **Gratitude Journal**: Digital journal for users to record positive experiences.
    - **Thought Challenge**: Tools to identify and reframe negative thought patterns (CBT technique).
    - **Mood Tracker**: Log and visualize emotional states over time.
- **CBT Chat**: Text-based conversational interface for immediate support or journaling.

### 3.3. AI Counselor (Arna)
- **Real-time Voice Interaction**:
    - Low-latency (<500ms) full-duplex voice conversation.
    - Natural sounding Text-to-Speech (TTS) with a warm, nurturing persona.
    - High-accuracy Speech-to-Text (STT) for understanding user input.
- **Visual Intelligence (Emotion Detection)**:
    - Real-time video processing to detect user facial expressions/emotions.
    - Asynchronous analysis to avoid blocking the voice conversation.
    - Integration of emotional context into the AI's responses (e.g., acknowledging sadness or thoughtful expressions).
- **Empathetic AI Persona**:
    - The AI ("Arna") must maintain a consistent, supportive, and non-judgmental personality.
    - Capable of summarizing conversations, recalling past context, and providing actionable advice.
    - Strict boundaries: Does not provide medical diagnoses; refers critical cases to human professionals.

### 3.4. Session History & Metrics
- **Session Summaries**: Auto-generated summaries of voice sessions, highlighting key topics and emotional breakthroughs.
- **Progress Tracking**: Visualization of mood trends and activity completion rates.

## 4. Non-Functional Requirements
- **Performance**: Real-time voice and video processing must be smooth and responsive.
- **Privacy & Security**: All user data, especially voice/video and chat logs, must be encrypted and handled with strict privacy standards (Firebase Security Rules).
- **Scalability**: The architecture must support concurrent users in real-time sessions via scalable WebRTC infrastructure (LiveKit).
- **Accessibility**: Interface should be accessible (high contrast, clear typography) and support both voice and text modalities.
- **Cross-Platform**: Web-based solution compatible with modern browsers (Chrome, Edge, Firefox, Safari) on Desktop and Mobile.

## 5. Technology Stack
- **Frontend**: Next.js 15 (App Router for CBT), Next.js 14 (Pages Router for AI Client).
- **Backend (AI)**: Python, FastAPI (implicit), LiveKit Agents.
- **Database/Auth**: Firebase (Firestore, Authentication).
- **AI/ML**:
    - **LLM**: OpenAI GPT-4o (or similar advanced model).
    - **STT**: Deepgram.
    - **TTS**: OpenAI / ElevenLabs.
    - **Vision**: DeepFace (OpenCV) for emotion recognition.
    - **WebRTC**: LiveKit for real-time media transport.
