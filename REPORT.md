# YouthEcho Project Report

This report provides a comprehensive, recursive analysis of the YouthEcho civic tech codebase. It covers the system architecture, technology stack, directory structure, Firebase backend configuration, AI agents, authentication design, user interfaces, known bugs, and unimplemented features.

---

## 1. Project Overview

* **App Name:** YouthEcho
* **Purpose:** YouthEcho is a civic tech mobile and web application designed for the youth of Karachi, Pakistan. It empowers children to report local civic issues (such as water leaks, garbage accumulation, damaged roads, and power outages) in English, Urdu, or Roman Urdu. The app leverages AI agents to parse the complaints, format them into professional reports suitable for the Karachi City Council, analyze severity, suggest actionable solutions, and return warm, age-appropriate encouragement to the children in their native language. It integrates security measures such as a Parent Gate (parental consent verification) to safeguard children's privacy and ensure compliance with COPPA/LOPM guidelines.
* **Platforms:** Cross-platform Mobile (iOS and Android) and Web, built using Expo.

---

## 2. Tech Stack

### Languages & Core Runtimes
* **JavaScript / TypeScript:** Core application logic and type safety.
* **Node.js:** Backend script executions for AI agents.
* **React Native (`0.81.5`) & React (`19.1.0`):** Core framework for cross-platform components.
* **React DOM (`19.1.0`):** Enabling web-browser runtime rendering.

### Frameworks & Routing
* **Expo (`~54.0.35`):** Standard SDK environment.
* **Expo Router (`~6.0.24`):** File-based routing scheme (`app` folder structure).
* **React Navigation:** `@react-navigation/native` (`^7.1.8`) and `@react-navigation/bottom-tabs` (`^7.4.0`) under the hood.

### AI & LLM Systems
* **Genkit (`^1.36.0`):** Developer framework for building AI features.
* **Genkit Google AI Plugin (`^1.28.0`):** Integrates Gemini API.
* **Google Generative AI SDK (`^0.24.1`):** Direct SDK interface.
* **Google Gemini API Fallback:** Custom native HTTP `fetch` client to directly request model completions if Node-level Genkit plugins fail on mobile device client-side runtimes.
* **AI Model:** `googleai/gemini-2.5-flash`

### Database & Security
* **Firebase SDK (`^12.14.0`):**
  * **Firestore:** Relational-like NoSQL document storage for users, sessions, reports, and admin requests.
  * **Firebase Authentication:** Handles user sign-up, sign-in, and session tokens.

### Location Services
* **Expo Location (`~19.0.8`):** Direct hardware geolocating and reverse-geocoding coordinates.
* **React Native Maps (`1.20.1`):** Dynamic interactable map pins and visual coordinate selectors on native platforms.

### Styling & Animations
* **Vanilla React Native StyleSheet:** Performance-optimized platform-native styling.
* **React Native Reanimated (`~4.1.1`):** Smooth fluid transitions and keyframe animations.
* **Expo Haptics (`~15.0.8`):** Device haptic feedback on tab interactions.
* **Expo Font (`~14.0.12`):** Custom typographic styling (JetBrains Mono via `@expo-google-fonts/jetbrains-mono` and Rubik via `@expo-google-fonts/rubik`).

---

## 3. Folder Structure

Below is the structured catalog of all files and folders in the repository, excluding environment binaries and configuration artifacts (like `.expo`, `.vscode`, `node_modules`, and lock files):

```
YouthEcho/
├── .env                              # Environment variable configurations (Firebase keys, etc.)
├── AGENTS.md                         # Rule file containing instructions regarding Expo versioning
├── CLAUDE.md                         # Short project marker file
├── README.md                         # Standard Expo installation instructions
├── REPORT.md                         # Comprehensive analysis report (this file)
├── app.json                          # Expo configuration manifest (metadata, plugins, GEMINI_API_KEY)
├── eslint.config.js                  # Linter code quality rule declarations
├── expo-env.d.ts                     # TypeScript declarations for Expo
├── firebaseConfig.js                 # Firebase Client SDK initialization & database export
├── firestore.rules                   # Firebase Security Rules for database operations
├── package.json                      # Project metadata, dependencies, scripts, and dev tools
├── tsconfig.json                     # TypeScript compiler parameters and root paths
│
├── app/                              # MAIN ROUTING ARCHITECTURE (Expo Router File System)
│   ├── _layout.tsx                   # Top-level Stack Router, wraps app in Auth and Report context providers
│   ├── index.tsx                     # Entrypoint route, immediately mounts SplashRouter
│   ├── login.tsx                     # Route entrypoint for user sign-in
│   ├── register.tsx                  # Route entrypoint for user sign-up
│   ├── admin.tsx                     # Route entrypoint for admin control panel
│   ├── pending-approval.tsx          # Route entrypoint for pending admin reviews
│   ├── rejected.tsx                  # Route entrypoint for rejected admin reviews
│   ├── parent-gate.tsx               # Parental validation challenge screen (math puzzle)
│   ├── parent-dashboard.tsx          # Child safety progression scorecard for parents
│   ├── modal.tsx                     # Boilerplate modal window component
│   │
│   ├── (tabs)/                       # Tab navigator screen group (hidden tab bar layout)
│   │   ├── _layout.tsx               # Tab navigator configuration mapping
│   │   ├── index.tsx                 # Citizen main dashboard (Civic Command Center)
│   │   ├── report.tsx                # Multi-language complaint input form with live AI output log & map tags
│   │   ├── progress.tsx              # Detailed tracker of user's submitted reports with Map previews
│   │   ├── profile.tsx               # User profile details, badge accomplishments matrix, and activity logs
│   │   ├── explore.tsx               # Metric summary dashboard and Top Citizen leaderboard
│   │   └── help.tsx                  # Interactive Civic Helpdesk Q&A chatbot console
│   │
│   ├── components/
│   │   └── LocationPicker.tsx        # Geocoder & Map component for automated / pin coordinate selections
│   │
│   ├── context/
│   │   └── AuthContext.js            # React Context providing user profile data listeners & firebase auth state
│   │
│   ├── Screens/                      # Screen layouts imported directly by Router files
│   │   ├── LoginScreen.js            # Sign-in terminal design (lockout logic, math captcha, status checks)
│   │   ├── RegisterScreen.js         # Sign-up terminal design (live strength check, captcha, officer credentials)
│   │   ├── AdminDashboard.js         # Operations deck for administrators (Complaints vs Officer Requests tabs)
│   │   ├── PendingApprovalScreen.js  # Real-time listener for pending officer registration updates
│   │   ├── RejectedScreen.js         # Terminal card detailing officer credentials rejection details
│   │   └── SplashRouter.js           # Redirects incoming sessions based on auth credentials and user role
│   │
│   └── utils/
│       ├── auth.js                   # Handles registerUser, loginUser, logoutUser, seedSuperAdmin actions
│       └── firestore.js              # Database actions (createUser, logReport, adminRequests actions)
│
├── assets/
│   └── images/                       # Graphic assets, monochrome, adaptive, and splash app icons
│
├── components/                       # Shared design system assets
│   ├── DashboardLayout.tsx           # Layout wrapper: navbar, sidebar navigation, level XP slider, filters
│   ├── haptic-tab.tsx                # Haptic action container
│   ├── themed-text.tsx               # Themed wrapper for text outputs
│   ├── themed-view.tsx               # Themed container view
│   ├── hello-wave.tsx                # Waving emoji reanimated layout
│   ├── parallax-scroll-view.tsx      # Parallax layout helper
│   ├── external-link.tsx             # Interactive link redirection container
│   └── ui/
│       ├── collapsible.tsx           # Accordion container component
│       ├── icon-symbol.tsx           # Custom vector icon renderer
│       └── icon-symbol.ios.tsx       # Platform-specific IOS symbol fallback
│
├── constants/
│   └── theme.ts                      # Design system variables (Colors, typography configurations)
│
├── context/
│   └── ReportContext.tsx             # Global state provider for report logs and parent progress metrics
│
├── hooks/                            # System hooks for managing layouts
│   ├── use-theme-color.ts            # Dynamic color selection hook
│   ├── use-color-scheme.ts           # Standard color mode query hook
│   └── use-color-scheme.web.ts       # Web interface color scheme override
│
└── scripts/
    ├── reset-project.js              # Deletes codebase boilerplate to reset workspace
    └── agents/                       # AI Agent implementations
        ├── index.js                  # Entry points and combined Orchestration function (analyzeReport)
        ├── reasoningAgent.js         # Category formatting, City Council reports, severity, and action plans
        ├── creativeAgent.js          # Child-friendly encouragement letter in user's matching input language
        ├── summarizationAgent.js     # 2-3 sentence English summary builder (triggered in background on report submit)
        └── qaAgent.js                # Karachi service automated Q&A answering engine (integrated into Help tab chat)
```

---

## 4. Firebase Backend

### Collections Structure

1. **`users`**
   * **Purpose:** Stores user attributes, system permissions, and gamified progress metrics.
   * **Key Field Schema:**
     * `name` (string): Full name of the user.
     * `email` (string): User identifier email address.
     * `role` (string): User permissions level (`citizen` | `admin` | `pending_admin`).
     * `energyPoints` (number): Dynamic score accumulator used to grade user rank.
     * `rank` (string): Display title based on point thresholds (`Rookie Reporter`, `Active Citizen`, `Community Hero`, `Karachi Guardian`).
     * `createdAt` (timestamp/ISO string): Time of profile initialization.
     * `adminStatus` (string): Admin verification state (`pending` | `approved` | `rejected`).

2. **`reports`**
   * **Purpose:** Stores civic complaints logged by users and analyzed by AI agents.
   * **Key Field Schema:**
     * `userId` (string): Firebase UID of the citizen who submitted the report.
     * `category` (string): Report category (`Water` | `Garbage` | `Roads` | `Electricity`).
     * `complaint` (string): The child's raw complaint text.
     * `location` (string): General address/area where the issue is occurring in Karachi.
     * `coordinates` (GeoPoint | null): Precise GPS coordinates logged via GPS / map selector.
     * `district` (string): Evaluated neighborhood district.
     * `status` (string): Operations progress (`Pending` | `In Progress` | `Resolved`).
     * `pointsEarned` (number): Gamified points allocated to the user for submitting the report (normally 17).
     * `timestamp` (serverTimestamp/ISO string): Time of document creation.
     * `aiResponse` (object): Analysis results containing:
       * `formalReport` (string): Formal text output in English for the Karachi City Council.
       * `severity` (string): Classified severity grade (`Low` | `Medium` | `High`).
       * `solution` (string): AI-generated practical action plan to resolve the issue.
       * `encouragingMessage` (string): Friendly, kids-appropriate message written in the user's input language.
       * `summary` (string): Output from the Summarization agent (concise English summary).

3. **`sessions`**
   * **Purpose:** Logs conversational message history exchanges between citizens and the QA agent.
   * **Key Field Schema:**
     * `userId` (string): Firebase UID of the user who started the chat.
     * `question` (string): The user's query text.
     * `answer` (string): QA Agent response text.
     * `timestamp` (ISO string): Creation timestamp.

4. **`adminRequests`**
   * **Purpose:** Stores details and status variables for officer verification checks.
   * **Key Field Schema:**
     * `uid` (string): Firebase UID of the requesting admin.
     * `name` (string): Full name of the applicant.
     * `email` (string): Email address of the applicant.
     * `designation` (string): Officer designation field.
     * `department` (string): Selected government branch.
     * `employeeId` (string): Work identifier.
     * `requestedAt` (timestamp): Submission timestamp.
     * `status` (string): Verification state (`pending` | `approved` | `rejected`).
     * `reviewedBy` (string | null): UID of Super-Admin who reviewed the request.
     * `reviewedAt` (timestamp | null): Timestamp when review took place.
     * `rejectionReason` (string | null): Custom text detailing rejection reasons.

---

### Security Rules (`firestore.rules`)

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isSignedIn() {
      return request.auth != null;
    }

    function isOwner(userId) {
      return request.auth.uid == userId;
    }

    function isAdmin() {
      return isSignedIn() &&
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }

    match /users/{userId} {
      allow read: if isOwner(userId) || isAdmin();
      allow write: if isOwner(userId) || isAdmin();
    }

    match /reports/{reportId} {
      allow read: if isSignedIn() &&
        (isOwner(resource.data.userId) || isAdmin());
      allow create: if isSignedIn();
      allow update, delete: if isSignedIn() &&
        (isOwner(resource.data.userId) || isAdmin());
    }

    match /sessions/{sessionId} {
      allow read, write: if isSignedIn() &&
        isOwner(resource.data.userId);
      allow create: if isSignedIn();
    }

    match /adminConfig/{document} {
      allow read: if isAdmin();
      allow write: if isAdmin();
    }

    match /adminRequests/{requestId} {
      allow create: if isSignedIn() &&
        request.auth.uid == requestId;
      allow read: if isSignedIn() &&
        (request.auth.uid == requestId || isAdmin());
      allow update: if isAdmin();
      allow delete: if false;
    }
  }
}
```

---

### Firestore Helper Functions (`app/utils/firestore.js`)

* **`createUser(userId, details)`:** Initializes a citizen profile document in `users/{userId}` with 0 points, `Rookie Reporter` rank, and details.
* **`addEnergyPoints(userId, points)`:** Uses Firestore `increment(points)` to dynamically adjust user points.
* **`logReport(userId, category, complaint, aiResponse, pointsEarned, location, coords, district)`:** Writes a new complaint record into the `reports` collection, saving location GeoPoints and matching districts.
* **`getRecentReports(userId)`:** Queries the database for the last 10 complaints submitted by the given user.
* **`getUserPoints(userId)`:** Checks `users/{userId}` and returns the current user's `energyPoints` count.
* **`updateReportStatus(reportId, status)`:** Updates the status field of a given report (`Pending`, `In Progress`, or `Resolved`).
* **`submitAdminRequest(uid, details)`:** Places admin credentials in the `adminRequests` collection with `pending` status.
* **`getPendingAdminRequests()`:** Fetches all requests with status `pending`.
* **`approveAdminRequest(requestId, superAdminUid)`:** Approves status in `adminRequests` and upgrades the user document `role: "admin"`, `adminStatus: "approved"`.
* **`rejectAdminRequest(requestId, superAdminUid, reason)`:** Rejects status in `adminRequests` and sets user document `role: "pending_admin"`, `adminStatus: "rejected"`, saving `rejectionReason: reason`.

---

## 5. AI Agents

YouthEcho implements four distinct AI Agents using the `gemini-2.5-flash` model. These agents run inside a Node runtime using Genkit. If the Genkit Node environment is not active (such as during native mobile client execution), they fall back to native `fetch` requests directly targeting the Google Generative Language REST APIs.

### Agent Specifications

| Agent Name | Purpose / Task | Input | Output Structure | Model Used | Points Awarded |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Reasoning Agent**<br>`reasoningAgent.js` | Auto-detects complaint language, generates a formal professional report in English for the Karachi City Council, classifies severity, and suggests a practical action plan. Also processes raw coordinates. | `{ userId, category, complaint, location, coords }` | JSON Object:<br>`{` <br>&nbsp;&nbsp;`"formalReport": string,`<br>&nbsp;&nbsp;`"severity": "Low" \| "Medium" \| "High",`<br>&nbsp;&nbsp;`"solution": string`<br>`}` | `gemini-2.5-flash` | **10 Points** (Combined into report dispatch) |
| **Creative Agent**<br>`creativeAgent.js` | Generates a warm, kid-friendly encouragement message that validates the child's civic action. Matches the output language to the child's input (English, Urdu, or Roman Urdu). | `{ userId, category, complaint, location }` | JSON Object:<br>`{` <br>&nbsp;&nbsp;`"encouragingMessage": string`<br>`}` | `gemini-2.5-flash` | **7 Points** (Combined into report dispatch) |
| **Summarization Agent**<br>`summarizationAgent.js` | Summarizes long complaints into 2-3 concise sentences in English. Triggers as a background promise when reporting. | `{ userId, complaint }` | JSON Object:<br>`{` <br>&nbsp;&nbsp;`"summary": string`<br>`}` | `gemini-2.5-flash` | **None** (Triggered post-submission) |
| **QA Agent**<br>`qaAgent.js` | Answers general civic-related questions regarding Karachi local services, matching the language of the question. Run inside the Help chatbot. | `{ userId, question }` | JSON Object:<br>`{` <br>&nbsp;&nbsp;`"answer": string`<br>`}` | `gemini-2.5-flash` | **5 Points** (Dispatched on chat session save) |

---

### Agent Orchestration

* **`analyzeReport` (in `scripts/agents/index.js`):**
  This function acts as the central controller when a user submits a report. It executes the **Reasoning Agent** and **Creative Agent** together, merging their data and allocating points:
  * **Processing flow:**
    1. Triggers `reasoningAgent` to construct the formal document, severity evaluation, and proposed solution.
    2. Triggers `creativeAgent` to build the customized child encouragement letter.
    3. Merges the results into `aiResponse`, calculates total points (`17 points`), updates user records, and logs the report details to Firestore.

---

## 6. API Keys

| Parameter Key | Purpose | Configured Location | Status |
| :--- | :--- | :--- | :--- |
| `EXPO_PUBLIC_GEMINI_API_KEY` | Model endpoint authorization for Gemini AI | `.env` (line 8) | Configured:<br>`AQ.Ab8RN6Js7AL...` (masked) |
| `GEMINI_API_KEY` | Backup key for local compiler tasks | `app.json` (line 56) | Configured:<br>`AQ.Ab8RN6Iy3Kk...` (masked) |
| `EXPO_PUBLIC_FIREBASE_API_KEY` | Client Authorization for Firebase | `.env` (line 1) | Configured:<br>`AIzaSyBDkk3DQ...` (masked) |

---

## 7. Auth System

### 1. Registration Flow
* **Path:** `app/register.tsx` -> `app/Screens/RegisterScreen.js`
* **Citizen Registration:** Name, Email, Password, math captcha challenge. Password must score $\ge$ 4 on live security metrics (checking numbers, capitals, symbols).
* **Officer Registration Queue:** Activating "Officer" prompts inputs for Designation, Department, Employee ID, and Admin Access Code (**`KARACHI2024`**). Submitting places the user into a pending status queue in the `adminRequests` collection, immediately signs the user session out, and renders a secure amber card.

### 2. Login Flow
* **Path:** `app/login.tsx` -> `app/Screens/LoginScreen.js`
* **Interceptions & Warnings:** Intercepts authentication reviews and status evaluations. Failed attempts lock the user out for 30 seconds. Successful authentications of pending or rejected users are halted, displaying:
  * Pending: `ACCESS_PENDING: Your officer credentials are under review`
  * Rejected: `ACCESS_DENIED: Your request was rejected. Check your email`
  * Incorrect email/invalid database records: `IDENTITY_NOT_FOUND: No account registered with this email`

### 3. Session Routing Logic
* **Path:** `app/Screens/SplashRouter.js`
* **Redirections:**
  * No session logged in: Redirects to `/login`.
  * Citizen session: Redirects to `/(tabs)`.
  * Approved Admin session: Redirects to `/admin`.
  * Pending Admin session: Redirects to `/pending-approval` route.
  * Rejected Admin session: Redirects to `/rejected` route.

---

## 8. Screens

### Citizen Screens (`app/(tabs)/*`)

1. **Citizen Command Center (`index.tsx`):** Displays aggregated stats, issue breakdowns, recent reports logs with color-coded severity badges, map location pins, and AI status flags.
2. **Report Issue Screen (`report.tsx`):** Selects categories and mounts the dual-action `<LocationPicker>` widget to fetch real-time GPS locations or drop a map pin, displaying a live compiling AI output log.
3. **Progress Tracker Screen (`progress.tsx`):** Detailed status timelines side-by-side with MapView preview thumbnails indicating coordinates logged.
4. **Profile Node (`profile.tsx`):** Citizen level progress and unlocked XP badge matrix.
5. **Karachi Metric Engine (`explore.tsx`):** Metric aggregations and the Top Citizen leaderboard.
6. **Civic Helpdesk Chat (`help.tsx`):** QA Agent chatbot to ask Karachi local services questions and earn EP.

### Administrative Screens

7. **Admin Operations Dashboard (`app/admin.tsx` -> `app/Screens/AdminDashboard.js`):**
   * **Complaints Tab:** Filterable list of logged reports. Tapping a complaint launches a modal console showing coordinates, severity, solution action plans, and status buttons.
   * **Officer Requests Tab:** Only visible to Super-Admin. Lists pending admin requests showing Designation, Department, and Employee ID. Super-Admins can confirm elevations via `APPROVE` or prompt reason dialogs via `REJECT`.

### Verification Gate Screens

8. **Pending Approval Screen (`app/Screens/PendingApprovalScreen.js`):** Polls status reviews in real-time, redirecting to home immediately upon approval.
9. **Rejected Screen (`app/Screens/RejectedScreen.js`):** Terminal card detailing why credentials were denied, offering options to disconnect or resubmit a request.
10. **Parent Gate challenge (`app/parent-gate.tsx`):** Arithmetic puzzle restricting kids access.
11. **Parent Dashboard (`app/parent-dashboard.tsx`):** Progress cards monitoring complaints.

---

## 9. Known Issues

* **Metro react-native-maps Web Bundler Import Issue:**
  * **Status:** Open. Metro Web Bundler crashes during compilation because `react-native-maps` attempts to import native elements (`codegenNativeCommands`) which are not supported on Web. Even though location picking works as a text-input fallback and map requires are conditionalized at runtime, static analysis scans still trigger web bundler crashes.

---

## 10. Missing Features

* **COPPA Compliant Verification check:**
  * **Status:** The Parent Gate relies on a basic math puzzle rather than formal COPPA verification (e.g. credit card verification, secure parental email authentication link).
* **Firebase Admin Role Elevation Controls:**
  * **Status:** Role promotions are executed directly on the client. A production environment should deploy Cloud Functions leveraging the Admin SDK to ensure roles are not mutable directly by client writes.
