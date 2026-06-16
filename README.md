# YouthEcho: The Petition & Impact Engine

YouthEcho is a full-stack mobile application built using React Native (Expo) and Firebase. It is designed to empower citizens and youth in Karachi to report urban issues safely, log complaints, and utilize multi-agent AI systems to intelligently route and process complaints for maximum civic impact.

## 📁 Project Structure & Architecture

Here is the comprehensive breakdown of the project directories to help you navigate the codebase:

```text
├── app/                        # Main Application Root (Expo Router)
│   ├── (tabs)/                 # Bottom Tab Navigation Layout
│   │   ├── _layout.tsx         # Main tab navigator configuration
│   │   ├── index.tsx           # Home screen / Feed
│   │   ├── explore.tsx         # Explore petitions and issues
│   │   ├── report.tsx          # Urban issue reporting form
│   │   ├── progress.tsx        # Track filed complaint status
│   │   ├── profile.tsx         # User profile and stats
│   │   └── help.tsx            # Support and guidelines
│   ├── Screens/                # Core Workflow Screens
│   │   ├── LoginScreen.js      # Citizen / Admin login
│   │   ├── RegisterScreen.js   # New user signup
│   │   ├── AdminDashboard.js   # KMC / Authority review panel
│   │   ├── PendingApproval.tsx # Account moderation screen
│   │   └── RejectedScreen.js   # Account rejection handling
│   ├── components/             # Localized components (e.g., LocationPicker)
│   ├── context/                # Global AuthContext state management
│   └── utils/                  # Core utility files (auth.js, firestore.js)
├── assets/                     # Application branding, icons, and static images
├── components/                 # Global Reusable UI Components (ThemedText, MapComponents)
├── constants/                  # Application themes, colors, and styling rules
├── context/                    # ReportContext for handling shared petition states
├── hooks/                      # Custom hooks for handling themes and color schemes
├── scripts/                    # Backend & Logic Automations
│   └── agents/                 # Multi-Agent NLP & Processing System
│       ├── index.js            # Orchestrator for the AI agents
│       ├── creativeAgent.js    # Refines petition text for better impact
│       ├── safetyAgent.js      # Moderates content and ensures child safety
│       ├── reasoningAgent.js   # Evaluates urgency and impact metrics
│       ├── qaAgent.js          # Cross-verifies input data integrity
│       └── summarizationAgent.js# Generates condensed briefs for authorities
├── firebaseConfig.js           # Firebase app initialization setup
├── firestore.rules             # Database security rules for Firestore
├── package.json                # Project dependencies and operational scripts
└── README.md                   # Project documentation
```
