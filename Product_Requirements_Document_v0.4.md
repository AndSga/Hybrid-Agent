# Product Requirements Document (PRD) — v0.4

## 1. Product Overview

The application is a persistent, overlay-based AI agent for Android devices designed to execute local device actions and answer queries with minimal latency. It utilizes a hybrid "Edge-Cloud" architecture: lightweight local models handle routine tasks and tool execution offline, while complex reasoning or unknown tasks are seamlessly offloaded to a Cloud LLM via HTTP. A key differentiator is the app's self-improving nature; the Cloud LLM can generate missing tools in JavaScript, which are then cached locally for future offline use.

The application supports two access modes: **Guest** (limited) and **Registered** (full access). Registration is not mandatory, but restricts functionality for non-registered users.


## 2. Authentication & Access Control

### 2.1 Access Modes

| Feature | Guest Mode | Registered Mode |
|---|---|---|
| Cloud LLM (DIRECT_ANSWER) | ✅ Available | ✅ Available |
| Agent Mode (local tools, tool execution) | ❌ Not available | ✅ Available |
| Local model download (SLM/miniLM) | ❌ Not downloaded | ✅ Downloaded |
| Shared Cloud Tool Repository access | ❌ Not available | ✅ Available |
| Biometric login | ❌ Not available | ✅ Available |
| Architecture switching (SLM/miniLM) | ❌ Not applicable | ✅ Available |

- **Guest Mode**: The user can interact with the Cloud LLM for general questions (DIRECT_ANSWER). The local model is never downloaded, no tools can be executed, and the agent operates solely as a cloud-connected chat assistant.
- **Registered Mode**: Full access to all features described in this document, including local model execution, tool generation, tool caching, and the complete Edge-Cloud pipeline.

### 2.2 Architecture Selection Precedes Authentication

The onboarding screen for selecting the local execution architecture (SLM or miniLM, see Section 3.1) is presented **before** the registration/login screen. This choice is made regardless of whether the user ultimately registers or continues as a guest. The model download itself only occurs after successful registration.

### 2.3 Registration

Registration is performed via **Supabase** native authentication methods. Two registration paths are available:

#### 2.3.1 Google Sign-In (OAuth)
- The user authenticates via their existing Google account.
- No additional personal data is collected by the application beyond what Google provides through the OAuth flow.
- Password recovery (Section 2.5) does not apply to this method.

#### 2.3.2 Complete Registration (Email & Password)
The user provides the following data:

| Field | Validation Rule |
|---|---|
| Name | Not null, not blank |
| Surname | Not null, not blank |
| Birth Date | Must result in age ≥ 14 years at the time of registration |
| Gender | Required selection |
| Email | Must comply with Supabase native email regex validation |
| Password | Must comply with Supabase native password length and allowed-characters rules |

All registration data is stored in the **cloud database** (Supabase). The local database on the device is used exclusively for tool storage (see Section 5).

### 2.4 Login & Session Management

- After successful registration (either method), the user must **log in once** to activate the session.
- A **"Remember Me"** toggle is presented. When enabled, the user remains authenticated across app restarts without re-entering credentials.
- Login credentials (email/password) are validated via Supabase native methods.

### 2.5 Biometric Authentication

- **Availability**: Only for registered users who have completed at least one successful login.
- **Activation**: After the first login, the user is offered the option to enable biometric login.
- **Mechanism**: Uses the device's native biometric methods (face recognition or fingerprint/ID unlock, depending on what is registered on the device).
- **Behavior**: When enabled, the user can log in every time they open the application via their registered biometric method, bypassing email/password entry.

### 2.6 Password Recovery

- **Applicability**: Only for users registered via Complete Registration (email & password). Google Sign-In users do not use this flow (they recover access through their Google account).
- **Implementation**: Uses Supabase native password recovery methods. No manual/custom recovery logic is implemented by the application.
- **Purpose**: Elevates security by relying on Supabase's built-in recovery infrastructure rather than a manually implemented solution.

### 2.7 Security & Validation Summary

All validation checks are enforced via **Supabase native methods**:

- Age verification: user must be at least **14 years old** at registration time.
- Name and Surname: must not be null or blank.
- Email: must comply with Supabase native email format regex.
- Password: must comply with Supabase native length and allowed-characters constraints.

By using Supabase native methods for registration, login, and password recovery, the application elevates its security posture compared to manually implemented authentication logic.


## 3. Architecture & Model Management

### 3.1 Initial Architecture Selection (Onboarding)

Upon the first launch, the user is presented with an onboarding screen to select their preferred local execution architecture (SLM or miniLM). This choice dictates the local processing capabilities and resource footprint. The onboarding step is mandatory: the user cannot proceed without making a selection.

**Note**: This selection occurs before registration/login (see Section 2.2). The model download is triggered only after successful registration.

### 3.2 Dynamic Architecture Switching

The user's choice is not permanent. They can switch between architectures at any time via the application settings.

#### 3.2.1 Client-Side Selection Constraint

The settings interface presents exclusively the two supported options (SLM, miniLM). The user has no way, through the UI, to input or select a value outside this set.

#### 3.2.2 Server/Application-Side Validation

Because a client-side constraint alone does not protect an endpoint reachable independently of the UI (e.g., a direct call, a compromised client, or a future integration), every request that sets or changes the active architecture is validated at the point where it is received, regardless of its origin. Only the two supported options are accepted; the check happens before any download or configuration change is triggered.

#### 3.2.3 Model Replacement Process

When a switch is triggered and validated, the application automatically detects the change, deletes the currently installed local Language Model (LM) to reclaim storage space, and downloads the newly selected LM.

### 3.3 Shared Components

The local environment is divided into Shared Components and the Main Engine.

**Shared Components (Downloaded Once)**

- **Classifier**: responsible for input validation. It checks the user's prompt (or, in the passive pipeline, the notification content) to ensure it is safe/legal before any further processing occurs. Content requesting something illegal or unsafe is blocked outright, and the agent responds directly to the user explaining that it cannot help with that — the request never reaches the Embedder or Main Engine. [NEW] Separately, the Classifier also gauges the level of profanity/crude language in the prompt and caps it at a configurable threshold before forwarding: content already within the threshold passes unchanged; content above it is toned down until it matches the threshold (not removed entirely). This is a ceiling on the pipeline's input, not a hard block — the request still proceeds to the Embedder and Main Engine either way.
- **Embedder**: responsible for semantic search. It converts validated text into vector embeddings to query the local tool database. [NEW] The Embedder is also reused, with a different reference set and threshold, as the upstream gate for the passive (notification-triggered) pipeline described in Section 4.2.

**Main Engine (Downloaded & Switchable)**

- **Option A — SLM (Small Language Model)**: ~1.2GB average download. A capable local assistant. It natively responds to simple questions offline using internal knowledge and executes device-level actions. Routes complex reasoning or out-of-bounds questions to the Cloud LLM.
- **Option B — miniLM (Mini Language Model)**: lightweight alternative to the SLM. Acts purely as a routing and tool-selection engine; it does not answer general questions natively. If asked a general question, or if a request doesn't match a known tool, it immediately forwards the request to the Cloud LLM.


## 4. Local Execution Pipelines

### 4.0 Overlay Interaction Model

The agent is not represented by a persistent on-screen widget. It runs constantly in the background, listening, but the visual overlay only appears on screen in two situations: when explicitly invoked by the user, or when it needs to propose an action to the user.

- **Invocation**: the user can invoke the overlay via voice command or via a gesture.
- **Visual style**: the overlay is a custom UI component drawn by the application (an always-on-top overlay window), styled to resemble the expand/collapse behavior of a "Dynamic Island" — it is not a system-level integration, since no equivalent exists on Android; it is a visual design choice implemented entirely within the app. It expands from the top of the screen, near the front camera, rather than sliding up from the bottom like a conventional overlay. This visual treatment is shared by both direct prompts (Section 4.1) and proposed actions (Section 4.2).
- **Direct prompts (Active Pipeline)**: when the user invokes the agent directly (voice or gesture), the overlay is used purely as visual feedback (listening / processing / responding). No confirmation step applies, consistent with Section 4.1.
- **Proposed actions (Passive Pipeline & Behavioral Automation)**: when the agent itself determines that an action should be proposed (i.e., not explicitly requested by the user), the overlay appears to present the proposal and collect a confirmation, following the response window described below.

**Response Window for Proposed Actions**

When the overlay proposes an action, it opens a first response window (voice), of a duration to be tuned empirically during development. If no response is received, this window closes and a second response window (text) opens, of a duration also to be tuned empirically. In either window, the user may respond using either voice or text, regardless of which mode the window was opened in. If no response is received by the end of the second window, the overlay closes and the proposal is interpreted as declined.

### 4.1 Active Pipeline (User-Initiated Prompts)

Used when the user explicitly types or speaks a request via the overlay. Two-step flow:

- **Step 1 — Retrieval (Embedder)**: the Embedder calculates the cosine similarity between the user prompt and the local tool database, retrieving a shortlist of the top 5 tools that meet a target similarity threshold of ≥ 0.85 (subject to empirical tuning).
- **Step 2 — Selection & Parameter Extraction (Main Model)**: the shortlisted tools are passed to the active SLM or miniLM, which selects the single correct tool and performs Structured Output Generation (extracting parameters/arguments in JSON to complete the action).

Since the request originates from an explicit, direct action by the user, the resulting tool execution proceeds without an additional confirmation step.

**[NEW] Guest Mode restriction**: In Guest Mode, this pipeline is not available. The user's prompt is forwarded directly to the Cloud LLM without local tool matching or execution.

### 4.2 Passive Pipeline (Notification-Triggered Intents)

Used when the source of the text is not a direct user request but an incoming notification from an application on the user-defined allow list (see Section 6.3). Because most notifications carry no actionable intent, this pipeline adds an upstream filtering stage before reusing the existing components.

- **Stage 1 — Upstream gate (Embedder)**: the notification text is compared, via the same Embedder used in Section 4.1, against a reference set of "actionable intent" examples, using a threshold distinct from the tool-matching one. If the similarity does not meet the threshold, processing stops here — no further component is invoked for that notification.
- **Stage 2 — Classifier**: the notification content is validated for safety/legality, exactly as for a user prompt.
- **Stage 3 — Tool matching (Embedder)**: same role as Step 1 of Section 4.1 — retrieves the shortlist of candidate tools for the notification content.
- **Stage 4 — Main Engine (Cervello)**: the active SLM or miniLM selects the tool and extracts parameters, exactly as in Section 4.1. miniLM only executes tool selection/extraction; SLM may also produce a direct answer if applicable.

**Human-in-the-Loop behavior**: unlike the Active Pipeline, any action resulting from the Passive Pipeline requires explicit user confirmation before execution, via the overlay's response window described in Section 4.0. The system proposes the action; it does not execute it automatically. A single decline simply dismisses that proposal, with no other effect: the agent never disables, mutes, or stops proposing on its own initiative. Only an explicit user request (e.g., "stop reading notifications from this app", "don't suggest this again") causes the agent to change this behavior going forward.

**Repeated-decline check-in**: if the user declines a similar proposal for X consecutive occurrences (exact value to be tuned empirically), the agent asks the user whether it should stop making similar proposals going forward (e.g., stop reading notifications from that app, or stop proposing that kind of action). This check-in is itself a proposal requiring explicit confirmation — the agent does not silently change its own behavior based on the repeated declines alone.

**[NEW] Guest Mode restriction**: The Passive Pipeline is not available in Guest Mode, as it requires local model execution and tool access.

### 4.3 Behavioral Pattern Automation (Deterministic)

A separate mechanism, distinct from the AI pipelines above and not based on language models. It relies on rule-based detection over a log of the user's own repeated actions.

- **Example**: if the user manually performs the same action under similar conditions for N consecutive occurrences (e.g., enabling "Do Not Disturb" around the same time of day), the system proposes converting the pattern into an automated rule.
- This proposal, like the Passive Pipeline, requires explicit user confirmation (Human-in-the-Loop) before the automation is enabled.
- If the user declines the proposal, the consecutive-occurrence counter resets to zero; the agent does not disable or stop detecting that pattern on its own. As with the Passive Pipeline, X consecutive declines of a similar automation proposal trigger a check-in asking the user whether it should stop proposing that specific automation — which itself requires explicit confirmation.

**[NEW] Guest Mode restriction**: Behavioral Pattern Automation is not available in Guest Mode.

### 4.4 Response Style Adaptation

When generating a free-form text response (as opposed to structured tool parameter extraction), the agent adapts its language register/style to match the one used by the user in the current session, within a fixed limit that is never exceeded regardless of the user's own language (e.g., the agent does not produce blasphemous content or excessive profanity, even if the user's input, before the Classifier's cap described in Section 3.3, was more extreme).

- This adaptation is driven by an instruction in the model's system prompt, applied at all times rather than only when a free-form answer is expected: since tool-selection/parameter-extraction responses are structured output, the style instruction has no visible effect on them, so no separate branching logic is needed to decide when it applies.
- The ceiling on tone is enforced deterministically by the Classifier's profanity cap (Section 3.3), which the Main Engine and Cloud LLM receive already applied to the prompt — rather than relying solely on the model's own compliance with the system prompt instruction.
- This applies to both the local Main Engine (when it answers directly, SLM only) and the Cloud LLM (DIRECT_ANSWER case).
- For this version, adaptation is based only on the current session's context (no data is stored between sessions). Persisting a style profile across sessions is deferred to future development.


## 5. Cloud Integration & Fallback

When the local model routes a request to the Cloud LLM, the Spring Boot backend processes it and returns a response categorized into one of two types:

- **DIRECT_ANSWER**: a complete, direct text response to complex queries, general knowledge questions, or tasks the local model could not handle.
- **TOOL_DEFINITION**: if the user requested an action that no existing local tool can perform, the Cloud LLM generates a new tool definition (written in JavaScript). This new tool is sent back to the device, stored in the local database, and integrated into the local model's toolset for future offline use.

**[NEW] Guest Mode behavior**: In Guest Mode, the Cloud LLM is the only available endpoint. All user requests are sent directly to the Cloud LLM, which responds exclusively with DIRECT_ANSWER. TOOL_DEFINITION generation is not available to guest users.

### 5.1 Shared Cloud Tool Repository

In addition to each device's local tool database, the backend maintains a shared tool table, aggregating tool definitions generated across all users. Its purpose is to reduce both the latency and the token cost of generating a new tool from scratch when an equivalent one may already exist.

- When a request results in a TOOL_DEFINITION case, the Cloud LLM first checks this shared table for an existing match, using the same similarity-based principle as the local pipeline (Embedder + threshold), with a higher-capacity embedder and a higher similarity threshold suited to a near 1:1 match. If a sufficiently similar tool already exists, it is reused instead of generating new code.
- The set of device-accessible APIs a generated tool may reference is authored by the developer and is identical across devices, so cross-device incompatibility is expected to be rare. If a local model does encounter such an incompatibility, it raises an alert that reaches the developer for review.
- Tools in the shared table are generated to be generic and reusable: the Cloud LLM is instructed, via its injected system prompt, to produce code based on the user's request alone, without embedding user-identifying details (e.g., user ID, personal data) into the generated code — so the same tool can be reused by any user without privacy concerns.
- This shared table is an addition to, not a replacement for, each device's local tool database, which remains necessary for offline execution.

### 5.2 Tool Versioning & Lifecycle

A TOOL_DEFINITION includes a version identifier. The local pipeline (not the backend, which only relays the Cloud LLM's output) compares this identifier against the version already stored for that tool.

- If the version matches what is already stored locally, no action is taken.
- If the version differs, the new definition is added, and the previous version is kept for several months (rather than deleted immediately) as a safety fallback: if the new version fails because the underlying API is too recent for the device, a known-working version is already available locally without needing to request it again. The expected total number of tools is small enough to keep multiple versions in local storage without capacity concerns.
- When a tool is updated, the user is shown a plain-language notice (e.g., "this tool was updated as part of a software update") rather than technical details such as API names or code — the goal is awareness without requiring technical understanding.

**Unused tool cleanup**: if a tool has not been used for a period of time (to be tuned empirically), the agent proposes removing it (e.g., "you haven't used this in a while, can I remove it?"). Consistent with the Human-in-the-Loop behavior elsewhere in this document, removal only happens with explicit user confirmation; the agent never deletes a tool on its own initiative.

### 5.3 Offline Behavior (No Network Connectivity)

This scenario is distinct from a Cloud LLM error response: here, the device has no network path to reach the backend at all.

- **With miniLM**: if no local tool matches and the request cannot be routed to the Cloud LLM due to lack of connectivity, the user is shown an error message stating that no connection is available.
- **With SLM**: the same applies for requests it cannot answer natively and that require cloud fallback.
- The application requests permission to monitor network connectivity status. If granted, when connectivity is restored after such a failure, the agent notifies the user and asks whether to retry the request that previously failed — consistent with the Human-in-the-Loop behavior used elsewhere in this document (no request is resent automatically without confirmation).
- If this permission is not granted, only the immediate error message is shown, and it is left to the user to retry the request manually once back online.

**[NEW] Guest Mode offline behavior**: In Guest Mode, if there is no network connectivity, the application cannot function (no local model is available). The user is shown an error message stating that an internet connection is required.


## 6. Execution, Security & Performance Constraints

### 6.1 Local Inference & Quantization

**Engine**: local models (SLM/miniLM, Embedder, Classifier) will be executed using ONNX Runtime (.onnx/.ort format).

**Quantization Strategy**: the application will initially target 8-bit quantization for the SLM to maximize accuracy. If runtime memory (RAM) monitoring indicates the device is struggling or consuming too much memory, the application will downgrade to 4-bit quantization to ensure stability and prevent Out-Of-Memory (OOM) crashes.

### 6.2 JavaScript Sandbox Execution

**Engine**: to securely execute the TOOL_DEFINITION (JavaScript) generated by the Cloud LLM, the application will utilize Android's built-in `android.javascriptengine` (preferred, as it runs V8 in an isolated process) or an embedded QuickJS engine.

**Security**: the sandboxed JS environment will have no direct access to the device's file system or sensitive APIs. It must communicate back to the native Kotlin/Java layer via a secure, restricted bridge to trigger actual Android system actions (e.g., AlarmManager, CalendarContract).

#### 6.2.1 API Allowlist Enforcement

The Cloud LLM is instructed, when generating a TOOL_DEFINITION, to only reference a pre-declared set of device capabilities (e.g., alarms, calendar, to-do lists), explicitly excluding sensitive APIs such as the camera. In addition to this instruction, the native bridge / execution boundary described in Section 6.2 independently verifies, at execution time, that a given tool only invokes APIs on the pre-declared allowlist.

### 6.3 Notification Access & Data Minimization

The Passive Pipeline (Section 4.2) requires reading notification content, via Android's notification listener mechanism (a Restricted Permission under Google Play policy due to the sensitivity of the data it exposes).

- **Explicit consent**: notification access is requested separately from other permissions, with a clear explanation of its purpose.
- **User-configurable allow list**: the user selects which specific applications' notifications may be read by the agent (e.g., WhatsApp, Instagram). No application is included by default.
- **Read-only, non-persistent**: notification content is used transiently to evaluate the pipeline in Section 4.2 and is never stored or persisted anywhere on the device or backend.

### 6.4 Screen Reading / Accessibility API

Reading on-screen content (e.g., to detect that the user has just booked an exam and propose adding it to the calendar) is out of scope for the current version and deferred to future development. When implemented, the agent is intended to only propose an action, with the user performing the final confirmation — consistent with the Human-in-the-Loop behavior already described for the Passive Pipeline (Section 4.2).

### 6.5 Authentication Security

- All authentication flows (registration, login, password recovery) are handled via **Supabase native methods**, elevating security compared to manually implemented authentication logic.
- Registration data (name, surname, birth date, gender, email) is stored exclusively in the **cloud database** (Supabase).
- The **local database** on the device is used exclusively for tool storage and local model data.
- Biometric authentication relies on the device's native secure enclave/keystore; biometric data is never transmitted to or stored on the backend.


## 7. Technology Stack

- **Client-Side (Local)**: Android Studio using Java/Kotlin. ONNX Runtime Mobile for inference. `android.javascriptengine` for secure JS execution.
- **Server-Side (Backend)**: Spring Boot utilizing a RESTful architecture.
- **[NEW] Authentication & User Management**: Supabase (native authentication methods for registration, login, password recovery, and OAuth via Google Sign-In).


## 8. User Flows

### First Launch (Guest Path)
User opens app → Onboarding: chooses SLM or miniLM → **Skips registration** → App operates in Guest Mode → User can only interact with Cloud LLM (DIRECT_ANSWER) → No local model downloaded, no tools available.

### First Launch (Registered Path)
User opens app → Onboarding: chooses SLM or miniLM → **Registers** (via Google Sign-In or Complete Registration with name, surname, birth date, gender, email, password) → **Logs in once** → Optionally enables "Remember Me" → Optionally enables biometric login → App downloads Shared Components (Embedder / Classifier) + Selected Main LM → Full agent functionality available.

### Settings / Model Switch
User navigates to settings → Selects new architecture (client-side restricted to valid options; server-side validated again) → App deletes old LM → Downloads new LM → Shared components remain untouched.

### Daily Use (Local — Registered Users Only)
User speaks/types via overlay → Classifier validates → Embedder finds Top 5 tools (≥ 0.85) → Main Model selects tool & extracts JSON params → Action executed locally, no confirmation required.

### Daily Use (Cloud Fallback)
Local model fails to match tool or requires complex reasoning → Request sent to Cloud → Cloud returns DIRECT_ANSWER (displayed to user) OR TOOL_DEFINITION (saved locally for next time, subject to API allowlist enforcement per 6.2.1).

### Daily Use (Guest Mode)
User speaks/types via overlay → Request sent directly to Cloud LLM → Cloud returns DIRECT_ANSWER (displayed to user). No tool execution, no local processing.

### Notification-Triggered Flow (Registered Users Only)
Notification arrives from an allow-listed app → Embedder gate evaluates relevance → if relevant: Classifier validates → Embedder matches candidate tools → Main Engine proposes an action → User confirms → Action executed. If not relevant, the notification is discarded with no further processing.

### Behavioral Automation Flow (Registered Users Only)
User repeats the same manual action under similar conditions for N consecutive occurrences → System detects the pattern deterministically → Proposes automation to the user → User confirms → Rule is enabled for future occurrences.

### [NEW] Login Flow (Returning User)
User opens app → If "Remember Me" is enabled: session restored automatically → If "Remember Me" is disabled: login screen appears → User authenticates via biometric (if enabled) or email/password → Session activated → App resumes with full functionality.

### [NEW] Password Recovery Flow
User taps "Forgot Password" on login screen → Supabase native recovery flow initiated (email sent to registered address) → User follows recovery link → Sets new password → Returns to login screen → Logs in with new credentials.