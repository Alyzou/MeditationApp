# MeditationApp User Stories

## Overview
This file contains personas, prioritized user stories, acceptance criteria, and sub-tasks for MeditationApp —

---

# Personas
**Layla — New User (Beginner)**
- Wants a simple, quick registration and an onboarding guide.
- Primary goal: start a short meditation inside 1–2 taps.

**Ahmed — Regular User**
- Uses daily, wants progress overview and saved sessions.
- Primary goal: see progress and resume last session quickly.

**Admin (Sana)**
- Manages content, sees usage metrics, can push notifications.

---

# Exercise 3 — Login / Registration (US-001 — US-004)

### US-001: User can register an account
**As a** new user  
**I want to** register with username, email and password  
**So that** I can create an account and save my progress  
**Acceptance criteria**
- Registration form accepts username, email, password.
- Shows inline validation for empty/invalid fields.
- On success user is navigated to onboarding/home.
- Password must be at least 8 chars; email must be valid format.

**Tasks**
- Build registration UI
- Add client-side validation
- Connect to authentication backend / local storage (lab requires local storage)
- Add success/error messages

**Priority:** High

---

### US-002: User can log in
**As a** registered user  
**I want to** log in with email and password  
**So that** I can access my account  
**Acceptance criteria**
- Login accepts email + password and authenticates.
- Shows error message for wrong credentials.
- On success navigate to Home.

**Tasks**
- Build login UI
- Implement auth check (mock / local storage)
- Display error messages

**Priority:** High

---

### US-003: Show error feedback when fields are empty or wrong
**As a** user  
**I want to** receive clear feedback when I try to sign up or login with missing/incorrect info  
**So that** I can fix my input  
**Acceptance criteria**
- Clicking Sign Up with empty fields shows "Please fill required fields".
- Wrong password shows "Incorrect email or password".
- All messages are user-friendly.

**Tasks**
- Create validation messages and UI states

**Priority:** High

---

### US-004: Persist user data (login state) locally
**As a** user  
**I want** my login state to persist in local storage  
**So that** I don’t need to re-enter credentials each time  
**Acceptance criteria**
- After login, local storage contains a token / user flag.
- On app start, if token exists, navigate to Home automatically.
- Logout clears local storage.

**Tasks**
- Implement localStorage/sessionStorage logic
- Add logout flow

**Priority:** High

---

# Exercise 4 — Home Screen (US-005 — US-007)

### US-005: Overview of user data on Home
**As a** user  
**I want** to view an overview of my data (e.g., today's sessions, streak)  
**So that** I can monitor progress at a glance  
**Acceptance criteria**
- Dashboard shows today's session count, streak, quick-start button.
- Tapping quick-start begins last or recommended session.

**Tasks**
- Design Home UI
- Compute and show metrics from local storage

**Priority:** High

---

### US-006: Quick introductory guide for new users
**As a** new user  
**I want** a short carousel/tutorial on Home  
**So that** I can learn key app features quickly  
**Acceptance criteria**
- A 3-slide carousel appears for first-time users; dismissible.

**Tasks**
- Implement first-run flag
- Create carousel content

**Priority:** Medium

---

### US-007: Access most-used features from Home
**As a** user  
**I want** shortcuts (Start, Library, Progress) on Home  
**So that** I can navigate quickly  
**Acceptance criteria**
- Shortcuts visible and working.

**Tasks**
- Add buttons and navigation

**Priority:** Medium

---

# Exercise 5 — Detail Screen (US-008 — US-010)

### US-008: See detailed information about a session
**As a** user  
**I want** details (duration, description, images) for a session  
**So that** I can decide whether to play it  
**Acceptance criteria**
- Detail screen contains title, duration, description, and play button.

**Tasks**
- Build detail page layout
- Wire play actions

**Priority:** High

---

### US-009: Save or share an item from Detail
**As a** user  
**I want** to save to favorites or share a session  
**So that** I can access or share interesting content  
**Acceptance criteria**
- Save toggles favorite flag; share opens system share.

**Tasks**
- Implement favorite logic & share sheet

**Priority:** Medium

---

### US-010: Show related items
**As a** user  
**I want** recommendations / related sessions below the detail  
**So that** I can explore similar content  
**Acceptance criteria**
- At least 3 related items shown based on tag similarity.

**Tasks**
- Create related-items component

**Priority:** Low

---

# Exercise 6 — Persistent Data (US-011 — US-013)

### US-011: Persist login state across sessions
(covered by US-004)

### US-012: Save user preferences (e.g., dark mode)
**As a** user  
**I want** the app to remember my theme preference  
**So that** the app opens in my preferred mode  
**Acceptance criteria**
- Toggle theme in settings; state saved to localStorage.

**Tasks**
- Implement theme toggle + storage

**Priority:** Medium

---

### US-013: Admin user activity logs persist
**As an** admin  
**I want** activity logs to persist  
**So that** I can analyze trends  
**Acceptance criteria**
- Activity events are stored (local or mock persistent storage) and viewable in admin panel.

**Tasks**
- Add activity logging system (simple JSON store)

**Priority:** Low

---

# Exercise 7 — External API (US-014 — US-016)

### US-014: Show real-time weather on Home
**As a** user  
**I want** weather shown so I can choose indoor/outdoor practice  
**Acceptance criteria**
- Weather widget fetches from a public weather API (or mocked data); displays temperature and condition.

**Tasks**
- Add API fetching with fallback to mocked data
- Display widget

**Priority:** Low

---

### US-015: Currency conversion (if monetized)
**As a** user  
**I want** live currency rates for purchases  
**Acceptance criteria**
- Convert price using an exchange API or mock.

**Tasks**
- Implement conversion utility

**Priority:** Low

---

### US-016: Show nearby meditation centers (maps)
**As a** user  
**I want** a map listing nearby centers  
**Acceptance criteria**
- Integrate Google Maps or show mocked locations.

**Tasks**
- Integrate map component (or mock)

**Priority:** Low

---

# Exercise 8 — Settings Menu (US-017)

### US-017: Access settings from any screen
**As a** user  
**I want** settings accessible from any screen  
**Acceptance criteria**
- Settings icon present in header; opens Settings screen.

**Tasks**
- Add header icon and navigation

**Priority:** Medium

---

# Exercise 9 — Settings Screen (US-018 — US-020)

### US-018: Enable dark mode
(covered by US-012)

### US-019: Adjust notification preferences
**As a** user  
**I want** to enable/disable notification categories  
**Acceptance criteria**
- Toggle for Reminders, Promotions (Promotions default off).

**Tasks**
- Add toggles and save state

**Priority:** Medium

### US-020: Update email & password
**As a** user  
**I want** to update my credentials from settings  
**Acceptance criteria**
- Form validates and updates local storage or backend.

**Tasks**
- Add update form & validation

**Priority:** High

---

# Exercise 10 — Notifications (US-021 — US-024)

### US-021: Daily reminder
**As a** user  
**I want** a daily reminder at my chosen time  
**Acceptance criteria**
- Schedule local notification (or mock) at user time.

**Tasks**
- Implement notification scheduling (platform-appropriate)

**Priority:** Medium

### US-022: Notify about new features
**As a** user  
**I want** to get an update when new features arrive  
**Acceptance criteria**
- System notifications for major features configurable in settings.

**Tasks**
- Implement admin-controlled notification push (mock)

**Priority:** Low

### US-023: Turn off promotional notifications
**As a** user  
**I want** to disable promos while keeping important alerts  
**Acceptance criteria**
- Separate toggle and saved preference.

**Tasks**
- Add toggle & persistence

**Priority:** High

### US-024: Admin targeted notifications
**As an** admin  
**I want** to target user groups  
**Acceptance criteria**
- Admin UI to pick group and send mock notification.

**Tasks**
- Admin panel + simple targeting logic

**Priority:** Low

---

# Exercise 11 — Additional examples
(Short examples for Social Media / Banking / Educational / Travel are intentionally omitted here — see lab instructions for sample phrasing.)

---

# Prioritization / MVP suggestion
**MVP (must-have):** Login/Registration (US-001..US-004), Home overview (US-005), Detail basic (US-008), Persistence (US-011..US-012), Settings update (US-020).  
**Stretch:** Map/API features, advanced admin features, full notifications.

---
