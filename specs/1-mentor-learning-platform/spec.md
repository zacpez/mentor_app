# Mentor Learning Platform

**Feature ID:** `1-mentor-learning-platform`
**Status:** Draft
**Created:** 2026-01-24
**Last Updated:** 2026-01-31
**Clarifications Resolved:** 2026-01-24, 2026-01-29, 2026-01-31 (3 sessions, multiple clarifications including language management)
**Implementation Plan:** `plan.md` (created 2026-01-29)
**Registration Clarification Added:** 2026-01-24
**Video Chat & Persistent Chat Clarification Added:** 2026-01-24

## Overview

**Vision:** To foster a global ecosystem of collaborative growth where every user is both a student and a teacher. We believe that knowledge is a shared currency, and our mission is to eliminate the barriers between "experts" and "learners" by creating a frictionless, peer-to-peer exchange of human potential.

**The Intent:** The Mentor Learning Platform isn't just a video tool; it is a knowledge-sharing economy. By utilizing a circular token system, we validate the time and expertise of our community, ensuring that those who give knowledge are empowered to seek it in return. Through invitation-only access and organization-backed support, we prioritize a high-trust environment where meaningful, one-on-one human connection is the primary vehicle for mastery.

## User Scenarios & Testing

### Primary User Flow

1. **User Invitation and Registration** (7-step process)
   * Step 1: User enters required fields - email or phoneNumber for verification, password, confirm password for later login, or SSO selection
   * Step 2: User enters verification code from email or SMS
   * Step 3: Once verified, user chooses subscription package from available options with presented discounts on offer from inviting organizations
   * Step 4: User chooses what to learn (selects learning subjects and specifies skillLevel for each)
   * Step 5: User chooses what to teach (selects teaching subjects and specifies skillLevel for each, and optionally selects languages for each teaching subject)
   * Step 6: User completes optional fields that were skipped - lastName, nickname, profile, allow non-scheduled requests, schedule setting widget, languages (selects languages and specifies spokenLevel, writtenLevel, and teachingLevel for each: beginner, intermediate, advanced, or expert)
   * Step 7: System explains ratings system and summarizes what the user has selected, instructs user that all selections can be changed in account settings
   * System validates registration key (checks if valid, unused, and not expired) before Step 1
   * System marks registration key as used after successful account creation
   * User is assigned to at least one organization (default App Staff organization for unaffiliated users)

2. **Subject Selection**
   * User browses the library of allowable subjects/categories
   * User selects subjects they want to learn and specifies skillLevel (beginner, intermediate, advanced, expert) for each
   * User selects subjects they want to teach and specifies skillLevel (beginner, intermediate, advanced, expert) for each
   * User can optionally add description for each subject selection
   * System saves user's subject preferences as UserSubject records

3. **Scheduling Availability (Teacher)**
   * Teacher navigates to availability settings
   * Teacher either sets recurring schedule OR enables ad-hoc request acceptance
   * System saves availability preferences

4. **Requesting a Learning Session (Learner)**
   * Learner browses available teachers for a selected subject
   * Learner can filter teachers by skillLevel (beginner, intermediate, advanced, expert) for the subject
   * Learner can filter teachers by language and language proficiency level (spokenLevel, writtenLevel, or teachingLevel)
   * Learner can filter teachers by subject-language combinations (e.g., teachers who teach Math in Spanish)
   * Learner views teacher profiles, skillLevel, subject-specific ratings, languages, subject-language offerings, and availability
   * Learner requests a session (scheduled or ad-hoc based on teacher preference)
   * System checks learner has sufficient tokens
   * System creates session request and notifies teacher

5. **Accepting a Session Request (Teacher)**
   * Teacher receives notification of session request
   * Teacher reviews request details (subject, learner, proposed time)
   * Teacher accepts or declines the request
   * If accepted, system reserves tokens from learner and schedules session

6. **Participating in a Session**
   * Both users join the session at scheduled time
   * Session provides video chat as the primary interaction method
   * Text chat is available alongside video chat during the session
   * Users interact via video and text for the duration of the scheduled session
   * Video session ends when users leave or scheduled time expires
   * Text chat persists beyond the video session end time and remains accessible to both users

7. **Session Completion and Token Exchange**
   * After video session completion, system marks session as completed
   * System inserts a session milestone in the persistent text chat stream (if chat exists)
   * System deducts tokens from learner's balance
   * System credits tokens to teacher's balance
   * Both users are prompted to submit ratings (optional, can be submitted up to 1 month after session)
   * Teacher submits studentRating (1-5 stars) rating the learner
   * Learner submits teacherRating (1-5 stars) rating the teacher
   * Both users submit systemRating (1-5 stars) for app staff feedback
   * Text chat remains accessible to both users for continued communication

### Alternative Flows

* **Flow A: Ad-hoc Session Acceptance**
  * Teacher has ad-hoc acceptance enabled
  * Learner requests immediate session
  * Teacher accepts and video session starts immediately
  * Text chat is available during video session
  * Token exchange happens after session completion
  * Text chat persists after video session ends

* **Flow A2: Persistent Chat Access**
  * User navigates to "Chat" menu item
  * System displays list of all user's chat streams ordered by recency (most recent first)
  * User clicks on a chat in the list to open that chat stream
  * Chat stream is created when user first schedules or requests teaching with another user
  * Users access text chat stream associated with their 1-to-1 learning relationship
  * Users can view chat history including messages and session milestones from past sessions
  * Users can navigate to specific past sessions using chat milestones
  * Users can continue chatting even when no video session is scheduled
  * Each session creates a milestone marker in the chat history for lookup

* **Flow B: Session Cancellation**
  * User cancels session before it starts
  * System applies cancellation rules (refund policy, penalties)
  * Tokens are handled according to cancellation timing and rules

* **Flow B: Missed Session**
  * User fails to attend scheduled session
  * System applies missed session rules (penalties, token handling)
  * Affected user is notified of consequences

* **Flow C: Token Purchase**
  * Learner runs low on tokens
  * Learner navigates to token purchase screen
  * Learner selects token package and completes purchase
  * Tokens are added to learner's balance

* **Flow D: Organization Management**
  * Organization admin (user with admin role) adds seats to subscription pool
  * Organization admin removes seats from subscription pool
  * Organization admin manages user memberships (add/remove users, assign roles)
  * Organization admin configures discount rates for specific subscription packages (can set different rates per package)
  * System applies organization-level discounts to managed users based on their selected subscription package
  * App Staff organization manages unaffiliated users
  * Users can belong to multiple organizations with different roles in each

* **Flow E: User Invitation Process**
  * App Staff organization generates registration key for new user
  * System sends registration key via email or text message to user
  * User receives invitation and clicks registration link or enters key manually
  * User completes registration using valid registration key
  * System creates account and marks registration key as used

### Edge Cases

* Learner requests session but doesn't have enough tokens (system prevents request)
* Teacher accepts multiple simultaneous requests (system handles conflicts)
* Session starts but one user never joins (missed session handling)
* User cancels session at different time intervals (different cancellation rules apply)
* Monthly token allocation occurs while user has active subscription
* User belongs to multiple organizations with different roles in each
* User attempts to perform admin action without admin role (system prevents unauthorized actions)
* Subject library is updated and user's selected subjects are removed (UserSubject records become invalid)
* User attempts to select same subject for both learning and teaching with same skillLevel (system allows separate UserSubject records)
* User selects languages but doesn't specify all three proficiency levels (system requires spokenLevel, writtenLevel, and teachingLevel for each language)
* Language library is updated and user's selected languages are removed (UserLanguage records become invalid)
* Teacher specifies languageIds for a teaching subject but doesn't have UserLanguage records for those languages (system validates and prevents invalid languageIds)
* Teacher specifies languageIds for a teaching subject but removes UserLanguage records later (system handles orphaned languageIds references)
* Teacher has no availability set and receives ad-hoc request (system allows if ad-hoc enabled)
* User attempts registration with invalid registration key (system rejects registration)
* User attempts registration with expired registration key (system rejects registration)
* User attempts registration with already-used registration key (system rejects registration)
* Registration key is sent via email but user prefers text (system supports both channels)
* Video session ends but users want to continue discussing via text chat (text chat remains accessible)
* Chat stream is created when user first schedules or requests teaching (before first session)
* Multiple sessions between same users create multiple milestone markers in single chat stream
* Users attempt to access chat with user they've never had a session with (chat doesn't exist until scheduling/request)
* User searches chat history for specific topic discussed in past session (search functionality works)

## Functional Requirements

### FR-0: Invitation-Based User Registration

**Description:** Users must be invited to create accounts. Invitations include a registration key sent via email or text message. Registration follows a 7-step process. There is no open registration initially; the App Staff organization manages invitations and may enable open registration in the future.

**Acceptance Criteria:**

* System generates unique registration keys for invitations
* Registration keys are sent to users via email or text message (SMS)
* Registration keys have an expiration date/time
* Users can only create accounts using valid, unused, and non-expired registration keys
* System validates registration key before allowing account creation
* System marks registration key as used after successful account creation
* System prevents reuse of registration keys (each key can only be used once)
* App Staff organization can generate and send registration key invitations
* App Staff organization can manage invitation settings (expiration periods, key generation rules)
* System supports future enablement of open registration (managed by App Staff organization)
* Invalid, expired, or already-used registration keys are rejected with appropriate error messages
* **Registration Step 1:** User enters required fields - email or phoneNumber for verification, password, confirm password for later login, or SSO selection
* **Registration Step 2:** User enters verification code from email or SMS
* **Registration Step 3:** Once verified, user chooses subscription package from available options with presented discounts on offer from inviting organizations
* **Registration Step 4:** User chooses what to learn (selects learning subjects and specifies required skillLevel for each: beginner, intermediate, advanced, or expert)
* **Registration Step 5:** User chooses what to teach (selects teaching subjects and specifies required skillLevel for each: beginner, intermediate, advanced, or expert, and optionally selects languages for each teaching subject)
* **Registration Step 6:** User completes optional fields - lastName, nickname, profile, allow non-scheduled requests toggle, schedule setting widget, languages (selects languages and specifies spokenLevel, writtenLevel, and teachingLevel for each: beginner, intermediate, advanced, or expert)
* **Registration Step 7:** System explains ratings system and summarizes what the user has selected, instructs user that all selections can be changed in account settings
* System presents subscription packages with applicable organization discounts during Step 3
* System allows users to skip optional fields in Step 6 and complete them later in account settings
* System provides clear instructions and summary in Step 7 before completing registration

### FR-1: User Subscription Management

**Description:** Users must subscribe to access the platform, with subscription packages defining monthly token allocation.

**Acceptance Criteria:**

* System supports multiple subscription package tiers
* Each subscription package defines a base monthly token allocation amount
* Users receive monthly token allocation on subscription renewal date
* System tracks subscription status (active, expired, cancelled)
* Users can upgrade or downgrade subscription packages
* Subscription changes affect next billing cycle's token allocation

### FR-2: Token Economy System

**Description:** The platform uses tokens as currency where teaching earns tokens and learning consumes tokens. The exchange rate is 1:1 (learner pays 1 token, teacher earns 1 token per session).

**Acceptance Criteria:**

* System maintains token balance for each user
* Teaching a completed session credits 1 token to teacher's balance for each token paid by learner
* Learning a completed session deducts tokens from learner's balance (1 token per session)
* Token exchange rate is 1:1 (learner pays X tokens, teacher earns X tokens)
* Token balance cannot go negative (system prevents transactions that would result in negative balance)
* System records all token transactions with timestamps and reasons
* Users can view their token balance and transaction history

### FR-3: Subject/Category Library

**Description:** Users select subjects they want to learn or teach from a curated library of allowable subjects. Each subject selection is stored as a UserSubject record with skillLevel, type (learning/teaching), optional description, optional languageIds (for teaching subjects), and subject-specific rating.

**Acceptance Criteria:**

* System maintains a library of allowable subjects/categories
* Users can browse and search the subject library
* Users can select multiple subjects for learning, each requiring a skillLevel (beginner, intermediate, advanced, expert)
* Users can select multiple subjects for teaching, each requiring a skillLevel (beginner, intermediate, advanced, expert)
* For teaching subjects, users can optionally specify languageIds (array of language IDs) indicating which languages they can teach the subject in
* If languageIds is not specified for a teaching subject, teacher can offer the subject in any language they know
* Users can have separate UserSubject records for the same subject with different types (learning and teaching)
* Users can optionally provide a description for each UserSubject record
* System validates that teachers can only accept sessions for subjects they've selected to teach (have UserSubject record with type="teaching")
* System validates that if languageIds is specified for a teaching subject, teacher must have UserLanguage records for those languages
* System allows filtering/searching teachers by subject and by skillLevel
* System allows filtering/searching teachers by language and by language proficiency level (spokenLevel, writtenLevel, or teachingLevel)
* System allows filtering/searching teachers by subject-language combinations (teachers who teach a specific subject in a specific language)
* Subject-specific ratings are calculated using weighted average method (favoring recent ratings) for each UserSubject record
* Subject library can be updated by platform administrators

### FR-4: Video Session-Based Learning

**Description:** Learning occurs through video sessions where users join video chat. Text chat is available alongside video during sessions and persists beyond the video session duration.

**Acceptance Criteria:**

* System supports creating scheduled sessions with specific start times
* System supports creating ad-hoc sessions that start immediately upon acceptance
* Sessions provide video chat as the primary interaction method
* Text chat is available alongside video chat during active sessions
* Users can join video sessions at the scheduled time
* System tracks session status (requested, accepted, in-progress, completed, cancelled, missed)
* Video sessions have a defined duration or end when users leave
* System records video session start and end times
* Video chat must be integrated in early stages of development (not deferred)

### FR-4a: Persistent Text Chat

**Description:** Text chat is a direct messaging channel between two users (learner and teacher) that persists independently of individual sessions. Chat is associated with the 1-to-1 relationship between session participants. Sessions create milestones/markers in the chat history for quick reference. Chat can only be opened for the first time by scheduling or requesting teaching.

**Acceptance Criteria:**

* Text chat is associated with the 1-to-1 relationship between two users (learner and teacher), not with individual sessions
* Chat stream can only be created/opened for the first time when a user schedules or requests teaching with another user
* Text chat remains accessible to both users after video session ends
* Text chat persists independently and remains accessible even when no active video session is scheduled
* System inserts session milestones/markers within the text chat stream to indicate when video sessions occurred
* Session milestones show session date, time, and subject for quick reference and lookup
* Users can navigate to specific past sessions using chat milestones
* Text chat history is preserved across multiple sessions between the same users
* Users can search and reference past chat messages and session milestones
* Each user-pair relationship has exactly one chat stream (one-to-one relationship between user pairs)
* Chat is accessible from a "Chat" menu item in the application navigation
* Chat menu displays a list of all user's chat streams ordered by recency (most recent message first)
* Users can click on any chat in the list to open and view that chat stream
* Chat list shows preview information (other participant name, last message preview, timestamp)

### FR-5: Teacher Availability Management

**Description:** Teachers can set recurring availability schedules or enable ad-hoc request acceptance.

**Acceptance Criteria:**

* Teachers can set recurring weekly availability schedules (days and times)
* Teachers can enable/disable ad-hoc session request acceptance
* System shows teacher availability to learners when browsing
* System prevents session requests outside teacher's availability (for scheduled sessions)
* Teachers can update availability at any time
* System respects availability when matching learners to teachers

### FR-6: Session Request and Acceptance

**Description:** Learners request sessions from available teachers, and teachers accept or decline requests. Creating a session request or scheduling creates the chat stream between users if it doesn't already exist.

**Acceptance Criteria:**

* Learners can browse available teachers filtered by subject
* Learners can browse available teachers filtered by language and language proficiency level
* Learners can browse available teachers filtered by subject-language combinations (e.g., teachers who teach Math in Spanish)
* Learners can view teacher profiles, languages, subject-language offerings, and availability
* Learners can request sessions (scheduled or ad-hoc based on teacher preference)
* System validates learner has sufficient tokens before allowing request
* Teachers receive notifications for session requests
* Teachers can accept or decline session requests
* System reserves tokens from learner upon teacher acceptance (tokens held until session completion or cancellation)
* System creates session record upon acceptance
* System creates chat stream between learner and teacher when session is requested/scheduled (if chat doesn't already exist)
* Chat stream creation happens automatically upon first session request or scheduling between two users

### FR-7: Cancellation Rules

**Description:** The platform enforces rules about session cancellations with appropriate token handling. Full refund is provided for cancellations before session start; no refund after session start.

**Acceptance Criteria:**

* Cancellation before session start: learner receives full token refund, reserved tokens are released
* Cancellation after session start: no refund provided, tokens remain with teacher
* Cancellation by learner: tokens are fully refunded if before start, no refund if after start
* Cancellation by teacher: learner receives full token refund if before start, no refund if after start
* System notifies affected user when session is cancelled
* Cancelled sessions are recorded with reason, timing, and whether refund was provided

### FR-8: Missed Session Rules

**Description:** The platform enforces rules when users fail to attend scheduled sessions. Learners forfeit 50% of tokens; teachers receive full tokens. Missed sessions can be rated like any other session, and ratings affect user reputation but do not result in account penalties.

**Acceptance Criteria:**

* System detects when a user fails to join a scheduled session within a reasonable grace period
* Missed session by learner: learner forfeits 50% of reserved tokens, teacher receives full token amount
* Missed session by teacher: teacher receives no tokens, learner receives full token refund
* Missed sessions are recorded with timestamps, affected users, and token handling
* System notifies users about missed session consequences
* Missed sessions can be rated using the same rating system as completed sessions (see FR-12)

### FR-12: Session Rating System

**Description:** Users can rate sessions after completion. Ratings are optional, submitted manually, and affect long-term user reputation. Ratings are separated by role (student vs teacher) and include system feedback.

**Acceptance Criteria:**

* Rating system applies to all completed sessions (not just missed sessions)
* Teachers submit studentRating (1-5 stars) rating the learner's performance/engagement
* Learners submit teacherRating (1-5 stars) rating the teacher's effectiveness/helpfulness
* Both users submit systemRating (1-5 stars) providing feedback to app staff about platform experience
* Rating values are 1 through 5 stars (integer scale)
* Ratings are submitted manually - no automatic rating application
* Ratings can be submitted up to 1 month after session completion
* After 1 month, rating submission for that session is locked (no further changes allowed)
* If no rating is submitted for a session, it does not affect the user's overall rating
* Only submitted ratings affect long-term user ratings
* User's overall rating is split into separate studentRating (aggregate of ratings received as learner) and teacherRating (aggregate of ratings received as teacher)
* Aggregate ratings are calculated using weighted average method, favoring recent ratings (more recent ratings have higher weight)
* Subject-specific ratings are maintained in UserSubject records and calculated using the same weighted average method for each subject-type combination
* Subject-specific ratings are updated when session ratings are submitted for sessions matching the UserSubject's subject and type
* System tracks rating submission status and lock dates for each session
* Users can view their rating history and see which sessions have been rated
* Users can view subject-specific ratings for each UserSubject record
* Rating calculation weights are applied based on submission timestamp (more recent = higher weight)

### FR-9: Organization-Based User Management

**Description:** Users can belong to multiple organizations with assigned roles. Organizations control subscription seats and can apply discounts. The App Staff organization manages invitation-based registration and may enable open registration in the future.

**Acceptance Criteria:**

* System supports multiple organizations
* Users can belong to multiple organizations simultaneously
* Each user-organization relationship has a role (admin or member initially)
* Organization administrators (users with admin role) can add seats to their subscription pool
* Organization administrators can remove seats from their subscription pool
* Organization administrators can manage user memberships (add/remove users, assign roles)
* Organization administrators can configure discount rates for specific subscription packages (many-to-many relationship)
* System applies organization-level discounts to subscription costs for managed users based on the specific subscription package
* Each organization can have different discount rates for different subscription packages
* When a user belongs to multiple organizations, the highest discount rate for the specific subscription package applies (user receives the best available discount for that package)
* System calculates applicable discount by comparing discount rates from all user's organizations for the specific subscription package and selecting the highest
* App Staff organization manages users not part of other organizations
* App Staff organization manages user invitations and registration key generation
* App Staff organization can enable or disable open registration for the platform
* Organization membership affects subscription pricing but not platform functionality
* Users can have different roles in different organizations

### FR-10: In-App Token Purchase

**Description:** Learners can purchase additional tokens through in-app purchases.

**Acceptance Criteria:**

* System offers token packages for purchase (different quantities and prices)
* Learners can initiate token purchase from their account
* System integrates with payment processing for token purchases
* Purchased tokens are immediately added to user's balance upon successful payment
* System records token purchases in transaction history
* Token purchases are available to all users regardless of subscription status

### FR-11: Monthly Token Allocation

**Description:** Subscribed users receive a base amount of tokens each month based on their subscription package.

**Acceptance Criteria:**

* System calculates monthly token allocation based on user's subscription package
* Tokens are allocated on the user's subscription renewal date each month
* Allocated tokens are added to user's existing balance
* System records monthly allocation in transaction history
* Users receive notification when monthly tokens are allocated
* Allocation occurs automatically without user action required

### FR-14: Language Management

**Description:** Users can specify languages they know (spoken or written) with separate proficiency levels for spoken, written, and teaching capabilities. Languages are separate from subjects and can be used to filter teachers.

**Acceptance Criteria:**

* System maintains a library of available languages (Language model)
* Language library contains standard information about languages (name, ISO code, native name)
* Users can select multiple languages during registration (optional, Step 6) or in account settings
* For each selected language, users must specify three proficiency levels: spokenLevel, writtenLevel, and teachingLevel
* Each proficiency level uses the same scale as subjects: beginner, intermediate, advanced, expert
* Users can optionally provide a description for each UserLanguage record
* Users can add, remove, or update languages, proficiency levels, and descriptions in account settings at any time
* System allows filtering/searching teachers by language and by any proficiency level (spokenLevel, writtenLevel, or teachingLevel)
* Language filtering can be combined with subject filtering when browsing teachers
* Language library can be updated by platform administrators
* Users can view their languages and proficiency levels in their profile

### FR-13: Account Settings Management

**Description:** Users can manage their account settings through dedicated management screens. All information collected during registration can be modified in account settings.

**Acceptance Criteria:**

* System provides account settings management screens accessible from user account menu
* Basic Info screen allows users to edit: email, phoneNumber, password, confirm password, SSO connections, lastName, nickname, profile
* Languages screen allows users to manage: selected languages (add/remove UserLanguage records), update spokenLevel, writtenLevel, and teachingLevel for each language, update optional description for each language
* Schedule screen allows users to configure: recurring weekly availability schedule (days and times), ad-hoc request acceptance setting (allow non-scheduled requests toggle), schedule setting widget for visual schedule management
* Teaching screen allows users to manage: selected teaching subjects (add/remove UserSubject records with type="teaching"), update skillLevel, languageIds, and description for each teaching subject, teaching availability preferences
* Learning screen allows users to manage: selected learning subjects (add/remove UserSubject records with type="learning"), update skillLevel and description for each learning subject
* Ratings Review screen displays: user's received ratings (studentRating and teacherRating aggregates), subject-specific ratings for each UserSubject record, rating history, individual session ratings, rating trends over time
* Tokens screen displays: current token balance, token transaction history, purchase token call-to-action (CTA) button/link, token purchase flow access
* All settings can be modified at any time after initial registration
* Changes to settings are saved immediately and take effect without requiring account re-verification (except for email/phone changes which may require re-verification)
* System provides clear navigation between different settings screens
* Users can access account settings from multiple entry points (profile menu, account menu, etc.)

## Success Criteria

* Users can complete a full learning session cycle (request, accept, participate, complete) in under 10 minutes from request to session start
* 95% of session requests receive teacher response (accept/decline) within 24 hours
* System supports 1,000 concurrent active sessions without performance degradation
* Token transactions complete within 2 seconds of session completion
* Users can browse and filter available teachers by subject, skillLevel, language, and language proficiency level in under 3 seconds
* 90% of users successfully complete token purchases without errors
* Monthly token allocations process successfully for 99% of active subscribers
* Session cancellation rules are applied correctly 100% of the time based on timing
* Organization seat management operations complete within 5 seconds
* Platform maintains 99.9% uptime for session connectivity (video and text chat)
* Video chat quality supports clear audio and video for 95% of sessions
* Text chat messages are delivered within 1 second
* Chat stream history loads within 2 seconds for users
* Registration key validation completes within 1 second
* 95% of registration key invitations are delivered successfully via email or SMS

## Key Entities

### User

* **Attributes:**
  * `id`: Unique identifier
  * `email`: Contact email (required for verification)
  * `phoneNumber`: Contact phone number (optional, alternative to email for verification)
  * `name`: Display name (first name)
  * `lastName`: Last name (optional)
  * `nickname`: User's preferred nickname (optional)
  * `profile`: User profile/bio text (optional)
  * `password`: Encrypted password (required unless using SSO)
  * `ssoProvider`: SSO provider if using single sign-on (optional)
  * `subscriptionPackage`: Current subscription tier
  * `subscriptionStatus`: Active, expired, or cancelled
  * `subscriptionRenewalDate`: Next monthly allocation date
  * `tokenBalance`: Current token count
  * `availabilitySchedule`: Recurring weekly schedule (if set)
  * `adHocEnabled`: Boolean for ad-hoc acceptance (allow non-scheduled requests)
  * `studentRating`: Aggregate rating received as a learner (calculated from submitted teacherRating values)
  * `teacherRating`: Aggregate rating received as a teacher (calculated from submitted studentRating values)
* **Relationships:** Belongs to many Organizations (through UserOrganization), has many Sessions (as learner or teacher), has many TokenTransactions, has many ChatStreams (as learner or teacher), has many SessionRatings (as rater or ratee), has many UserSubjects, has many UserLanguages

### Organization

* **Attributes:**
  * `id`: Unique identifier
  * `name`: Organization name
  * `type`: Staff organization or regular organization
  * `seatCount`: Number of seats in subscription pool
* **Relationships:** Has many Users (through UserOrganization), has many UserOrganizations, has many OrganizationSubscriptions (many-to-many with SubscriptionPackage)

### UserOrganization

* **Attributes:**
  * `id`: Unique identifier
  * `userId`: User in the organization
  * `organizationId`: Organization the user belongs to
  * `role`: User's role in the organization (admin or member)
  * `joinedAt`: When user joined the organization
* **Relationships:** Belongs to User, belongs to Organization

### Session

* **Attributes:**
  * `id`: Unique identifier
  * `subject`: Subject being taught/learned
  * `learnerId`: User requesting to learn
  * `teacherId`: User teaching
  * `status`: Requested, accepted, in-progress, completed, cancelled, missed
  * `scheduledStartTime`: When video session is scheduled to start
  * `actualStartTime`: When video session actually started
  * `actualEndTime`: When video session ended
  * `sessionType`: Scheduled or ad-hoc
  * `tokenAmount`: Tokens to be exchanged
  * `ratingLockDate`: Date when ratings for this session become locked (1 month after completion)
* **Relationships:** Belongs to Learner (User) and Teacher (User), has one Subject, creates milestone in ChatStream (between learner and teacher), has many SessionRatings

### ChatStream

* **Attributes:**
  * `id`: Unique identifier
  * `participant1Id`: First user in the 1-to-1 relationship
  * `participant2Id`: Second user in the 1-to-1 relationship
  * `createdAt`: When chat stream was created (first scheduling/request)
  * `lastMessageAt`: Timestamp of most recent message
  * `isActive`: Whether chat stream is currently active
* **Relationships:** Has many ChatMessages, has many Sessions (as milestones), belongs to Participant1 (User) and Participant2 (User)

### ChatMessage

* **Attributes:**
  * `id`: Unique identifier
  * `chatStreamId`: Chat stream this message belongs to
  * `senderId`: User who sent the message (null if system-generated milestone)
  * `content`: Message text content (or milestone description if isSessionMilestone is true)
  * `timestamp`: When message was sent or milestone was created
  * `isSessionMilestone`: Boolean indicating if this is a session milestone (not a user message)
  * `relatedSessionId`: Session ID if this is a session milestone
* **Relationships:** Belongs to ChatStream, optionally belongs to Session (if milestone), optionally belongs to Sender (User, null for milestones)

### Subject

* **Attributes:**
  * `id`: Unique identifier
  * `name`: Subject name
  * `category`: Subject category
  * `isActive`: Whether subject is available for selection
* **Relationships:** Has many Sessions, has many UserSubjects (selected by many Users for learning/teaching)

### TokenTransaction

* **Attributes:**
  * `id`: Unique identifier
  * `userId`: User affected by transaction
  * `amount`: Token amount (positive for credit, negative for debit)
  * `type`: Allocation, purchase, session-earned, session-consumed, refund, penalty
  * `relatedSessionId`: Session ID if transaction is session-related
  * `timestamp`: When transaction occurred
  * `description`: Human-readable description
* **Relationships:** Belongs to User, optionally belongs to Session

### SubscriptionPackage

* **Attributes:**
  * `id`: Unique identifier
  * `name`: Package name (e.g., Basic, Premium)
  * `description`: Human-readable description of the package
  * `monthlyTokenAllocation`: Base tokens allocated monthly
  * `price`: Monthly subscription price
  * `features`: Array of package features
* **Relationships:** Has many Users subscribed to this package, has many OrganizationSubscriptions (many-to-many with Organization)

### OrganizationSubscription

* **Attributes:**
  * `id`: Unique identifier
  * `organizationId`: Organization offering the discount
  * `subscriptionPackageId`: Subscription package the discount applies to
  * `discountRate`: Percentage discount rate for this organization-package combination
* **Relationships:** Belongs to Organization, belongs to SubscriptionPackage

### SessionRating

* **Attributes:**
  * `id`: Unique identifier
  * `sessionId`: Session being rated
  * `raterId`: User submitting the rating
  * `ratedUserId`: User being rated (learner for studentRating, teacher for teacherRating)
  * `ratingType`: Type of rating (studentRating, teacherRating, or systemRating)
  * `value`: Rating value (1-5 stars, integer)
  * `submittedAt`: When rating was submitted
  * `isLocked`: Boolean indicating if rating window has closed (1 month after session)
* **Relationships:** Belongs to Session, belongs to Rater (User), belongs to RatedUser (User)

### UserSubject

* **Attributes:**
  * `id`: Unique identifier
  * `userId`: User who selected this subject
  * `subjectId`: Subject being selected
  * `skillLevel`: Skill level for this subject (beginner, intermediate, advanced, expert) - required
  * `type`: Type of relationship (learning or teaching) - required
  * `description`: Optional user-provided description/details for this subject selection
  * `languageIds`: Array of language IDs indicating which languages the teacher can teach this subject in (optional, applies only to type="teaching" records)
  * `rating`: Aggregate rating for this user-subject-type combination, calculated from session ratings using weighted average method (favoring recent ratings)
* **Relationships:** Belongs to User, belongs to Subject, references many Languages (through languageIds)
* **Constraints:** Users can have multiple UserSubject records for the same subject with different types (e.g., learning Math at beginner level and teaching Math at advanced level). languageIds field applies only to UserSubject records with type="teaching". If languageIds is empty or not specified for a teaching subject, teacher can offer the subject in any language they know.

### RegistrationKey

* **Attributes:**
  * `id`: Unique identifier
  * `key`: Unique registration key string
  * `email`: Email address invitation was sent to (optional)
  * `phoneNumber`: Phone number invitation was sent to (optional)
  * `expirationDate`: When the registration key expires
  * `isUsed`: Boolean indicating if key has been used
  * `usedAt`: Timestamp when key was used (if used)
  * `usedByUserId`: User ID who used the key (if used)
  * `createdBy`: Organization or admin that generated the key
  * `createdAt`: When the key was generated
* **Relationships:** Optionally used by one User, created by Organization (typically App Staff)

### Language

* **Attributes:**
  * `id`: Unique identifier
  * `name`: Language name (e.g., "English", "Spanish", "French")
  * `isoCode`: ISO 639 language code (optional, for standardization)
  * `nativeName`: Native name of the language (optional)
  * `isActive`: Whether language is available for selection
* **Relationships:** Has many UserLanguages (selected by many Users)

### UserLanguage

* **Attributes:**
  * `id`: Unique identifier
  * `userId`: User who selected this language
  * `languageId`: Language being selected
  * `spokenLevel`: Spoken proficiency level (beginner, intermediate, advanced, expert) - required
  * `writtenLevel`: Written proficiency level (beginner, intermediate, advanced, expert) - required
  * `teachingLevel`: Teaching proficiency level (beginner, intermediate, advanced, expert) - required
  * `description`: Optional user-provided description/details for this language selection
* **Relationships:** Belongs to User, belongs to Language
* **Constraints:** Users can have multiple UserLanguage records for different languages. Each language requires all three proficiency levels (spokenLevel, writtenLevel, teachingLevel) to be specified.

## Constraints

* Users must be invited to create accounts (no open registration initially)
* Registration keys are required for account creation and can only be used once
* Registration keys expire after a defined period (must be used before expiration)
* Users must have an active subscription to participate in sessions (learn or teach)
* Token balance cannot go negative - system must prevent transactions that would result in negative balance
* Users can belong to multiple organizations simultaneously
* Organization role-based permissions must be enforced (admin vs member)
* Sessions require both a learner and teacher to be active
* Subject library is curated and controlled by platform administrators (users cannot create custom subjects)
* Language library is curated and controlled by platform administrators (users cannot create custom languages)
* Languages are separate from subjects and have distinct data models
* Video and text chat capabilities require stable internet connection
* Video chat requires adequate bandwidth and device capabilities (camera, microphone)
* Text chat persists independently of video session availability
* Token purchases require valid payment method and successful payment processing
* Cancellation and missed session rules must be consistently applied based on defined time windows
* Organization seat management requires administrator permissions
* Monthly token allocation only occurs for users with active subscriptions
* Registration key generation and invitation management requires App Staff organization permissions
* Video chat must be integrated in early development stages (not deferred to later phases)

## Dependencies

* Email service for sending registration key invitations
* SMS/text messaging service for sending registration key invitations
* Payment processing system for in-app token purchases
* Video chat infrastructure for real-time video communication (must be integrated early)
* Real-time text chat infrastructure for persistent chat streams
* Notification system for session requests, acceptances, cancellations, and token allocations
* User authentication and authorization system
* Organization administration interface for seat management and invitation management
* Subject library management interface for platform administrators
* Language library management interface for platform administrators
* Chat persistence and storage system for maintaining chat history across sessions

## Assumptions

* Users have valid email addresses or phone numbers to receive registration key invitations
* Email and SMS delivery services are reliable and deliver invitations promptly
* Registration keys will have reasonable expiration periods (e.g., 7-30 days) to allow users time to register
* App Staff organization will manage invitation distribution appropriately
* Open registration may be enabled in the future but is not part of initial launch
* Users have stable internet connectivity for video and text chat sessions
* Users have devices with camera and microphone capabilities for video chat
* Users have adequate bandwidth for video chat (minimum requirements will be defined)
* Payment processing supports common payment methods (credit cards, digital wallets)
* Video and text chat infrastructure can scale to support concurrent sessions
* Text chat persistence will be maintained indefinitely or for a reasonable retention period
* Users understand that text chat persists beyond video sessions and can reference past conversations
* Users understand the token economy model and token values
* Teachers are motivated to maintain availability to earn tokens
* Learners are motivated to participate actively to maximize token value
* Platform administrators will curate and maintain subject library quality
* Organization administrators will responsibly manage seat allocations
* Cancellation and missed session rules will be clearly communicated to users
* Monthly token allocations will occur automatically via scheduled processes
* Session durations are reasonable (assumed 30-60 minutes typical, but not enforced as requirement)

## Out of Scope

* Open registration (invitation-only initially)
* Bulk invitation import/export tools (basic invitation management only)
* Pre-recorded content or courses (only live sessions)
* Group sessions (only one-on-one sessions specified)
* Token transfers between users (only earn/consume through teaching/learning)
* Custom subject creation by users (only curated library)
* Session recording or playback (video sessions are live-only, not recorded)
* Certification or credentialing system
* Social features beyond session interactions (profiles, messaging outside sessions)
* Mobile app specific features (requirements apply to all platforms)
* Integration with external learning management systems
* Chat features unrelated to learning sessions (only session-associated chat)

## Clarifications

### Session 2026-01-24

* Q: Rating system details and structure → A: Rating system applies to all sessions (not just missed). Three rating types: studentRating (teacher rates learner), teacherRating (student rates teacher), systemRating (both rate app/system). Values are 1-5 stars. Ratings can be submitted up to 1 month after session, then locked. No automatic ratings. Missing ratings don't affect overall rating. User ratings split into separate studentRating and teacherRating.
* Q: Organization membership structure → A: Users can belong to multiple organizations. Many-to-many relationship with roles (admin and member roles initially). Organization membership managed through UserOrganization junction table.
* Q: Text chat association model → A: Text chat is associated with the 1-to-1 relationship between session participants (learner and teacher), not directly with individual sessions. Chat can only be opened for the first time by scheduling or requesting teaching. Sessions create milestones/markers in the chat history for lookup.
* Q: Chat menu and navigation → A: Persistent chat is accessible from a "Chat" menu item that displays a list of all user's chats ordered by recency (most recent first). Users can click on any chat in the list to open that chat stream.
* Q: Rating aggregate calculation method → A: Weighted average favoring recent ratings (more recent ratings have higher weight). User's overall studentRating and teacherRating are calculated using weighted averages of submitted ratings.
* Q: Organization discount application for multi-organization users → A: Highest discount for the specific subscription package applies (user gets the best discount from all their organizations for that package). When a user belongs to multiple organizations, the system applies the highest discount rate available for the specific subscription package being subscribed to. (Note: Updated in Session 2026-01-29 to reflect per-package discount structure via OrganizationSubscription entity.)

### Session 2026-01-29

* Q: SubscriptionPackage entity completeness → A: SubscriptionPackage should include a description field for human-readable package descriptions.
* Q: Organization subscription package discount structure → A: Organizations have discounted rates for specific subscription packages. A many-to-many relationship table (OrganizationSubscription) links organizations to subscription packages with individual discountRate values per combination. This allows different discount rates per package per organization.
* Q: User registration flow details → A: Registration follows a 7-step process: (1) Enter required fields (email/phoneNumber, password/confirm password, or SSO), (2) Enter verification code from email/SMS, (3) Choose subscription package with organization discounts displayed, (4) Choose learning subjects, (5) Choose teaching subjects, (6) Complete optional fields (lastName, nickname, profile, ad-hoc setting, schedule widget), (7) System explains ratings and summarizes selections with note that all can be changed in account settings.
* Q: Account settings management structure → A: Account settings management screens include: Basic Info (email, phoneNumber, password, SSO, lastName, nickname, profile), Schedule (recurring schedule, ad-hoc toggle, schedule widget), Teaching (teaching subjects management), Learning (learning subjects management), Ratings Review (received ratings, history, trends), Tokens (balance display, transaction history, purchase CTA). All registration information can be modified in account settings.

### Session 2026-01-31

* Q: UserSubject data model structure → A: Users do not have learningSubjects or teachingSubjects fields. Instead, a UserSubject many-to-many model connects Users and Subjects with: userId, subjectId, skillLevel (beginner/intermediate/advanced/expert - required), type (learning/teaching - required), description (optional, no constraints), and rating (aggregate of session ratings for that subject/type, calculated using weighted average favoring recent ratings). Users can have separate UserSubject records for the same subject with different types. Users maintain overall aggregate studentRating and teacherRating in addition to subject-specific ratings.
* Q: Skill level requirement during subject selection → A: Users must specify skillLevel when selecting each subject during registration or in account settings. skillLevel is required and cannot be skipped.
* Q: Multiple UserSubject records for same subject → A: Yes, users can have separate UserSubject records with different types (learning/teaching) for the same subject. This allows users to learn a subject at one skill level while teaching it at another.
* Q: Subject-specific rating calculation method → A: Subject-specific ratings use the same weighted average method as overall user ratings, favoring recent session ratings. Each UserSubject record maintains its own rating aggregate based on sessions for that specific subject and type combination.
* Q: Description field constraints → A: Description field has no constraints - it can be any length and any format. It is optional and user-provided.
* Q: Skill level in teacher matching → A: Yes, skillLevel is filterable/searchable when browsing teachers by subject. Learners can filter teachers by skillLevel (beginner, intermediate, advanced, expert) for a given subject.
* Q: Relationship between languages and subjects → A: Languages are separate from subjects (distinct data model). Languages are not part of the subject library and have their own Language and UserLanguage models.
* Q: Language skill levels → A: Languages use the same skill levels as subjects (beginner, intermediate, advanced, expert). No separate "few words" level for languages.
* Q: Language selection in registration flow → A: Languages are optional and added to Step 6 (optional fields) along with other optional profile information.
* Q: Spoken vs written language proficiency → A: UserLanguage model includes three separate skillLevel fields: spokenLevel, writtenLevel, and teachingLevel. Each field uses the same skill levels (beginner, intermediate, advanced, expert).
* Q: Language filtering when finding teachers → A: Language filtering works by any level (spokenLevel, writtenLevel, or teachingLevel). Learners can filter teachers by language and any of these three proficiency levels.
* Q: UserLanguage description field → A: UserLanguage model includes an optional description field for user-provided details about their language selection, similar to UserSubject description field.
* Q: UserSubject languageIds field → A: UserSubject model includes an optional languageIds field (array of language IDs) that applies only to type="teaching" records. Teachers can specify which languages they can teach each subject in. If languageIds is empty or not specified, teacher can offer the subject in any language they know. System validates that teachers have UserLanguage records for specified languages.

## Open Questions

* All clarification questions have been resolved.
