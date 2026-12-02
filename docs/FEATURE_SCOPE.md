# LittleShelf – Feature Scope Document

**Document Version:** 1.0  
**Status:** Product Definition – Draft  
**Product:** LittleShelf  
**Document Type:** Feature Scope Specification  
**Product Category:** Children's Digital Reading Platform  
**Primary Audience:** Children aged 0–12  
**Supporting Users:** Parents, Educators, Administrators and Content Managers

---

# 1. Introduction

## 1.1 Purpose of This Document

This document defines the functional scope, feature boundaries, user capabilities, business rules and acceptance criteria for the LittleShelf platform.

It establishes what will be developed during the initial Minimum Viable Product (MVP), what will be introduced in subsequent releases and what is explicitly excluded from the initial implementation.

The document serves as a reference for:

- Product development.
- Software architecture and technical design.
- Frontend and backend implementation.
- Database design.
- API development.
- Quality assurance and testing.
- Security implementation.
- Deployment planning.
- Future product enhancements.

Every feature defined in this document should eventually translate into technical implementation tasks, API specifications, database requirements, test cases and documentation.

## 1.2 Product Overview

LittleShelf is an independent digital reading platform designed to encourage children to discover, read, listen to and engage with age-appropriate educational content.

The platform will provide a curated digital library containing children's books, illustrated stories, educational resources and other reading materials.

It will connect four major experiences:

1. Kids Reading Application.
2. Parent Dashboard.
3. Educator Dashboard.
4. Admin and Content Management Platform.

The platform will allow children to access appropriate reading materials while giving parents and educators the ability to monitor reading activity and encourage consistent reading habits.

Administrators and content managers will control the digital catalogue, content classification, publishing workflows and platform operations.

## 1.3 Product Vision

To make quality digital reading accessible, engaging and safe for every child while helping families and educators develop a lifelong reading culture.

**Product tagline:**

Discover. Read. Listen. Grow.

## 1.4 Product Objectives

The primary objectives are:

1. Build a child-friendly digital reading environment.
2. Provide an organised digital library of educational content.
3. Support different age groups and reading abilities.
4. Make discovering and reading books simple.
5. Allow children to maintain personal reading progress.
6. Help parents understand their children's reading habits.
7. Enable educators to encourage classroom reading.
8. Provide administrators with complete content management capabilities.
9. Implement secure access controls for different user types.
10. Build a scalable foundation for future educational features.

---

# 2. Target Users and User Roles

LittleShelf will support four primary user categories.

## 2.1 Children (Primary Users)

Children are the primary consumers of the reading experience.

The platform will support four proposed age groups.

### Group A: Ages 0–2 – Babies and Toddlers

Expected experience:

- Picture-based books.
- Large illustrations.
- Parent-assisted reading.
- Read-aloud experiences.
- Simple audio stories.
- Minimal navigation complexity.

Account management will be handled by the parent or caregiver.

### Group B: Ages 3–5 – Early Readers

Expected experience:

- Illustrated storybooks.
- Alphabet and phonics-friendly content.
- Read-To-Me books.
- Audio-supported reading.
- Simple vocabulary activities.
- Basic comprehension interactions.

### Group C: Ages 6–8 – Developing Readers

Expected experience:

- Early chapter books.
- Fiction and nonfiction.
- Independent reading.
- Vocabulary exploration.
- Reading history.
- Reading progress tracking.
- Comprehension quizzes.
- Reading goals.

### Group D: Ages 9–12 – Independent Readers

Expected experience:

- Chapter books.
- Longer stories.
- Science and history content.
- Educational nonfiction.
- Advanced vocabulary.
- Independent reading.
- Audiobooks.
- Comprehension assessments.
- Personalised book discovery.

**Age classification rule:** Age alone must not determine whether content is suitable. Books should also contain reading-level, language, topic and content-suitability metadata.

## 2.2 Parents

Parents are responsible for managing child accounts and supervising reading activities.

Parent capabilities:

- Create an account.
- Authenticate securely.
- Create multiple child profiles.
- Update child information.
- Select age groups.
- Configure reading preferences.
- Monitor reading activity.
- View reading history.
- Track reading duration.
- Review completed books.
- Set reading goals.
- Manage content restrictions.
- View reading summaries.

## 2.3 Educators

Educators use LittleShelf to encourage reading within educational environments.

Educator capabilities:

- Register and authenticate.
- Manage school information.
- Create classrooms.
- Add or manage student memberships.
- Create reading collections.
- Assign books.
- Set reading goals.
- Monitor assignment completion.
- View student reading progress.
- Review classroom reading activity.
- Generate student progress reports.

## 2.4 Administrators

Administrators are responsible for managing the platform.

Administrator capabilities:

- Manage users.
- Manage roles and permissions.
- Review user accounts.
- Manage books and content.
- Manage authors and publishers.
- Manage categories and topics.
- Configure age suitability.
- Configure reading levels.
- Review content.
- Publish and unpublish books.
- Manage content assets.
- Access audit logs.
- Monitor platform activity.

## 2.5 Content Managers

Content managers are responsible for maintaining the digital library.

Their responsibilities include:

- Creating book records.
- Uploading book assets.
- Updating descriptions.
- Managing authors and publishers.
- Assigning categories.
- Configuring age suitability.
- Setting reading levels.
- Managing content formats.
- Submitting books for review.
- Updating published content.

Content managers should not automatically receive unrestricted administrative permissions.

---

# 3. Feature Scope Classification

Features will be classified into three delivery categories.

| Classification | Meaning |
|---|---|
| MVP – Must Have | Required for the initial usable product |
| Post-MVP – Should Have | Planned enhancement after the initial release |
| Future – Could Have | Advanced functionality requiring additional research or infrastructure |

The initial MVP should prioritise a complete reading journey instead of implementing every advanced feature.

The main MVP journey is:

Parent Registration → Child Profile Creation → Book Discovery → Book Selection → Reading → Progress Tracking → Parent Monitoring.

Educator and administration workflows will be delivered as supporting product capabilities, with the initial release prioritising the essential classroom and content-management workflows.

---

# 4. Kids Reading Application

The Kids Reading Application is the primary user-facing experience.

## 4.1 Child Profile Selection

**Priority:** MVP

### Description

Children should be able to access their individual reading environment through a profile managed by a parent.

A parent may create multiple child profiles under one account.

### Functional Requirements

- Display available child profiles.
- Allow the parent to create a child profile.
- Allow the parent to edit profile information.
- Display profile name and avatar.
- Associate reading activity with the correct child.
- Allow switching between authorised profiles.
- Prevent one child from accessing another child's private reading information.

### Business Rules

1. Every child profile must belong to a valid parent account.
2. A child profile cannot exist without an associated parent.
3. Child reading activity must be associated with the selected profile.
4. Profile ownership must be validated on the backend.
5. Profile switching must not expose another child's private information.

### Acceptance Criteria

- A parent can create a child profile.
- A parent can create multiple child profiles.
- A child can access the appropriate reading environment.
- Reading activity is stored against the correct profile.
- Unauthorised profile access is rejected.

## 4.2 Personalised Home Page

**Priority:** MVP

### Description

The home page provides a central location where children can discover books and continue their reading activities.

### Functional Requirements

The home page should support:

- Welcome section.
- Child profile information.
- Recommended books.
- Recently read books.
- Popular books.
- New additions.
- Books organised by category.
- Continue Reading section.
- Age-appropriate collections.

### Business Rules

- Only published and available books should appear.
- Recommendations must respect the child's configured content restrictions.
- Recently read books must belong to the active child profile.
- Books should be displayed using relevant classification metadata.

### Acceptance Criteria

- The home page loads the active child's reading information.
- Available books appear in appropriate sections.
- Recently read books are displayed correctly.
- Selecting a book opens its details page.

## 4.3 Digital Book Discovery

**Priority:** MVP

### Description

Children should be able to explore the available digital library.

### Functional Requirements

Users should be able to discover books through:

- Categories.
- Topics.
- Age groups.
- Reading levels.
- Languages.
- Fiction and nonfiction.
- Featured collections.
- Recently added books.

### Business Rules

- Only published books are available to children.
- Age suitability must be evaluated using the child's profile.
- Content restrictions must be respected.
- Unavailable books must not appear in normal discovery results.

### Acceptance Criteria

- Children can browse the available catalogue.
- Books are organised into categories.
- Books display relevant metadata.
- Age and content restrictions are applied.
- Selecting a book opens the book details page.

## 4.4 Search and Filtering

**Priority:** MVP

### Description

Provide search functionality that helps children and other authorised users locate books.

### Search Capabilities

- Search by title.
- Search by author.
- Search by topic.
- Search by category.
- Search by keyword.

### Filtering Capabilities

- Age suitability.
- Reading level.
- Language.
- Category.
- Content format.

### Business Rules

- Search must only return books the user is authorised to access.
- Unpublished books must not appear in children's search results.
- Search input must be validated.
- Filtering should support combinations of multiple criteria.

### Acceptance Criteria

- Users can search by book title.
- Users can search by author and topic.
- Users can apply multiple filters.
- Search results match the requested criteria.
- Empty results display an appropriate message.

## 4.5 Book Details Page

**Priority:** MVP

### Description

Each book should have a dedicated details page.

### Required Information

- Book title.
- Book cover.
- Description.
- Author.
- Publisher.
- Language.
- Category.
- Topic.
- Recommended age range.
- Reading level.
- Available format.
- Content suitability information.

### Available Actions

- Start Reading.
- Continue Reading.
- Add to Favourites.
- View book information.

### Acceptance Criteria

- The correct book information is displayed.
- Only available formats are shown.
- The reading action opens the appropriate reader.
- Unavailable content cannot be opened.

## 4.6 Digital Book Reader

**Priority:** MVP

### Description

The digital reader is the central reading component of LittleShelf.

It allows children to open and read digital books through a browser-based reading interface.

### Functional Requirements

- Open supported digital books.
- Display book pages.
- Navigate to the next page.
- Navigate to the previous page.
- Display the current reading position.
- Support appropriate reading layouts.
- Provide a reading exit action.
- Save reading progress.
- Resume from the previous reading position.

### Reading Experience Requirements

The reader should prioritise:

- Readable typography.
- Appropriate font sizes.
- Clear navigation.
- Minimal distractions.
- Child-friendly controls.
- Responsive layouts.
- Accessible interaction controls.

### Business Rules

1. Only authorised users can access book content.
2. The reader must validate book availability.
3. Reading progress must belong to the active child profile.
4. Progress updates should not overwrite newer progress with stale data.
5. The system must handle interrupted reading sessions gracefully.

### Acceptance Criteria

- A child can open an available book.
- The book displays correctly.
- The child can navigate between pages.
- The system records the reading position.
- The child can resume reading.
- Unauthorised content requests are rejected.

## 4.7 Reading Progress Tracking

**Priority:** MVP

### Description

LittleShelf should record the child's reading progress and maintain information about completed and ongoing books.

### Functional Requirements

Track:

- Book identifier.
- Child profile identifier.
- Current page or reading position.
- Total pages, where applicable.
- Reading status.
- Last reading activity.
- Reading session start and end.
- Completion status.

### Reading Status

The initial system should support:

- Not Started.
- In Progress.
- Completed.

### Business Rules

- Reading progress must be associated with a child profile.
- Progress must be updated when meaningful reading activity occurs.
- A book should not be marked completed merely because it was opened.
- Reopening a book should restore its last saved position.
- Progress updates must be validated on the backend.

### Acceptance Criteria

- Reading progress is saved.
- Progress survives browser refreshes.
- A child can continue reading from the saved position.
- Completed books appear in reading history.
- Progress cannot be modified by an unauthorised user.

## 4.8 Reading History

**Priority:** MVP

### Description

Maintain a history of books accessed by each child.

### Functional Requirements

- Display recently read books.
- Display completed books.
- Display ongoing books.
- Show the last reading activity.
- Show reading progress.
- Allow authorised parents to review reading history.

### Acceptance Criteria

- Reading history is stored correctly.
- History belongs to the correct child.
- Recently accessed books appear in the correct order.
- Parents can view their children's reading history.

## 4.9 Bookmarks

**Priority:** MVP

### Description

Allow children to save important reading positions within a book.

### Functional Requirements

- Add a bookmark.
- Remove a bookmark.
- View saved bookmarks.
- Navigate to a bookmarked position.
- Associate bookmarks with the active child profile.

### Business Rules

- Bookmarks must belong to a child and a specific book.
- A bookmark must reference a valid reading position.
- Children must not access another child's bookmarks.

### Acceptance Criteria

- A child can create a bookmark.
- Saved bookmarks remain available after logging out and back in.
- A child can return to a saved position.
- Bookmarks can be removed.

## 4.10 Favourites

**Priority:** MVP

### Description

Allow children to maintain a personal collection of favourite books.

### Functional Requirements

- Add books to favourites.
- Remove books from favourites.
- Display favourite books.
- Open a favourite book.
- Maintain separate favourites for each child.

### Acceptance Criteria

- Favourite books are saved.
- Favourite collections are profile-specific.
- Removing a favourite updates the collection.
- Unavailable books cannot be opened.

## 4.11 Read-To-Me Experience

**Priority:** Post-MVP

### Description

Provide audio-supported reading for children who benefit from narrated books.

### Planned Capabilities

- Play narration.
- Pause narration.
- Resume narration.
- Adjust volume.
- Navigate through supported audio segments.
- Synchronise narration with book pages where supported.

### Dependencies

- Licensed narration or original audio content.
- Audio asset storage.
- Audio player implementation.
- Media delivery infrastructure.

## 4.12 Audiobook Player

**Priority:** Post-MVP

### Description

Allow children to listen to complete audiobooks.

### Planned Capabilities

- Play and pause.
- Seek forward and backward.
- Display playback progress.
- Resume from the previous position.
- Control volume.
- Display audiobook details.

## 4.13 Educational Video Player

**Priority:** Future

### Description

Provide educational video content associated with books and learning collections.

### Planned Capabilities

- Video playback.
- Playback controls.
- Content classification.
- Video descriptions.
- Association with books or topics.

External links and unrestricted third-party video browsing are not included in the MVP.

## 4.14 Reading Goals

**Priority:** Post-MVP

### Description

Allow children to develop consistent reading habits through achievable goals.

### Planned Capabilities

- Daily reading goals.
- Weekly reading goals.
- Book completion goals.
- Reading activity summaries.
- Goal completion indicators.

## 4.15 Comprehension Quizzes

**Priority:** Post-MVP

### Description

Provide simple assessments to help children understand the books they read.

### Planned Capabilities

- Multiple-choice questions.
- Question and answer options.
- Score calculation.
- Quiz completion status.
- Results associated with the child profile.

Questions must be associated with appropriate books and age groups.

## 4.16 Badges and Achievements

**Priority:** Future

### Description

Introduce reading achievements to encourage continued engagement.

Possible achievements:

- First Book Completed.
- Five Books Read.
- Reading Streak.
- Weekly Reading Goal.
- Explorer Badge.

Achievements must reward meaningful reading activity rather than simply repeated clicks or page openings.

## 4.17 Personalised Recommendations

**Priority:** Future

### Description

Recommend books based on a child's reading preferences and activity.

Potential recommendation signals:

- Age group.
- Reading level.
- Favourite categories.
- Previous reading activity.
- Completed books.
- Language preferences.

Advanced machine-learning recommendations are outside the initial MVP.

---

# 5. Parent Dashboard

The Parent Dashboard provides account management and reading supervision capabilities.

## 5.1 Parent Registration

**Priority:** MVP

### Description

Parents must be able to create an account to manage their children's reading experience.

### Functional Requirements

- Registration form.
- Parent name.
- Email address.
- Password.
- Input validation.
- Secure password storage.
- Account creation.
- Appropriate verification workflow.

### Business Rules

- Email addresses must be unique.
- Passwords must never be stored in plaintext.
- Registration must validate all required fields.
- Account creation must follow the platform's security and privacy requirements.

### Acceptance Criteria

- A parent can register.
- Invalid registration requests are rejected.
- Duplicate email addresses are handled.
- Passwords are securely stored.

## 5.2 Parent Authentication

**Priority:** MVP

### Functional Requirements

- Login.
- Logout.
- Session management.
- Authentication error handling.
- Password recovery.
- Protected dashboard access.

### Acceptance Criteria

- Registered parents can log in.
- Invalid credentials are rejected.
- Protected pages require authentication.
- Logout invalidates the active session.

## 5.3 Child Profile Management

**Priority:** MVP

### Functional Requirements

Parents should be able to:

- Create child profiles.
- Update child profiles.
- View child profiles.
- Select age groups.
- Set reading preferences.
- Select supported languages.
- Configure profile avatars.
- Manage profile access.

### Required Profile Information

- Display name.
- Date of birth or age information.
- Age group.
- Reading preferences.
- Preferred language.
- Profile avatar.

Only information necessary for the reading experience should be collected.

## 5.4 Reading Activity Overview

**Priority:** MVP

### Description

Display a summary of the child's reading activity.

### Dashboard Information

- Total books accessed.
- Completed books.
- Books currently in progress.
- Recent reading activity.
- Last reading date.
- Reading duration, where reliably measured.

### Acceptance Criteria

- Parent can select a child profile.
- The dashboard displays the selected child's activity.
- Reading information matches stored records.
- Data belonging to another parent is inaccessible.

## 5.5 Reading History and Reports

**Priority:** MVP

### Planned Capabilities

- View recently read books.
- View completed books.
- Review reading progress.
- View reading sessions.
- View activity over a selected period.

Weekly summaries and more advanced reporting can be introduced incrementally.

## 5.6 Reading Goals Management

**Priority:** Post-MVP

Parents will be able to configure reading goals for their children.

Potential capabilities:

- Set daily goals.
- Set weekly goals.
- Set book completion targets.
- Monitor goal progress.
- Review goal completion.

## 5.7 Content Preferences and Restrictions

**Priority:** Post-MVP

Parents should eventually be able to configure:

- Preferred reading categories.
- Supported languages.
- Content restrictions.
- Reading-level preferences.
- Suitable age ranges.

The MVP must still enforce age suitability and basic content restrictions at the platform level.

## 5.8 Family Subscription Management

**Priority:** Future

Potential capabilities:

- Subscription plans.
- Payment processing.
- Subscription renewal.
- Billing history.
- Account upgrades.
- Subscription cancellation.

Payment infrastructure is not part of the initial MVP.

---

# 6. Educator Dashboard

The Educator Dashboard supports classroom reading activities.

## 6.1 Educator Authentication

**Priority:** MVP

### Functional Requirements

- Educator account creation or authorised onboarding.
- Login.
- Logout.
- Session management.
- Protected educator dashboard.

Educator access must be separated from parent access.

## 6.2 School Management

**Priority:** Post-MVP

### Description

Allow authorised educators or school administrators to manage school information.

### Planned Capabilities

- School registration.
- School information.
- School membership.
- Educator association.
- School-level administration.

## 6.3 Classroom Management

**Priority:** MVP

### Description

Educators should be able to create and manage classrooms.

### Functional Requirements

- Create classroom.
- Update classroom information.
- View classroom.
- Manage classroom membership.
- View associated students.

### Business Rules

- An educator can only manage authorised classrooms.
- Classroom membership must be validated.
- Student information must not be accessible to unrelated educators.

## 6.4 Student Management

**Priority:** MVP

### Functional Requirements

- Add students to classrooms.
- View classroom members.
- Manage student membership.
- Remove authorised memberships.
- Associate student activity with the correct classroom.

The initial implementation should use privacy-conscious student identifiers and avoid collecting unnecessary personal information.

## 6.5 Book Assignments

**Priority:** MVP

### Description

Allow educators to assign books to students or classrooms.

### Functional Requirements

- Select a book.
- Select a classroom.
- Create an assignment.
- Define an assignment deadline where required.
- View assigned books.
- Track assignment completion.
- View student progress.

### Business Rules

- Only published books may be assigned.
- Assigned content must be appropriate for the intended students.
- Students must belong to the relevant classroom.
- Assignment completion must be associated with the correct student.

## 6.6 Reading Collections

**Priority:** Post-MVP

Educators should be able to create collections of books for classroom activities.

Planned capabilities:

- Create collections.
- Add books.
- Remove books.
- Share collections with authorised classrooms.

## 6.7 Student Progress Reports

**Priority:** MVP

### Functional Requirements

Display:

- Assigned books.
- Completed assignments.
- Pending assignments.
- Reading progress.
- Reading activity.
- Completion information.

### Acceptance Criteria

- Educators can view authorised classroom information.
- Assignment status is accurate.
- Student reading progress is associated with the correct student.
- Unauthorised classroom data is inaccessible.

## 6.8 Classroom Analytics

**Priority:** Post-MVP

Potential capabilities:

- Classroom reading activity.
- Assignment completion rates.
- Books completed.
- Reading trends.
- Student participation summaries.

---

# 7. Admin and Content Management Platform

The administration platform controls the digital library and operational aspects of LittleShelf.

## 7.1 Admin Authentication

**Priority:** MVP

### Functional Requirements

- Secure administrator login.
- Protected admin routes.
- Session management.
- Role-based authorisation.
- Logout.
- Administrative activity logging.

Administrative permissions must be enforced on the backend, not only through frontend navigation.

## 7.2 User Management

**Priority:** MVP

Administrators should be able to:

- View registered users.
- Search users.
- Filter users by role.
- View account information.
- Manage authorised account statuses.
- Review user activity where permitted.

## 7.3 Role and Permission Management

**Priority:** MVP

The platform should support controlled access for:

- Parents.
- Educators.
- Administrators.
- Content Managers.

Permissions should follow the principle of least privilege.

## 7.4 Book Catalogue Management

**Priority:** MVP

### Description

Provide a central system for managing all books available on LittleShelf.

### Functional Requirements

- Create book records.
- Edit book records.
- View book information.
- Manage book descriptions.
- Upload cover images.
- Associate authors.
- Associate publishers.
- Assign categories.
- Assign topics.
- Configure age suitability.
- Configure reading levels.
- Configure language.
- Configure content format.
- Manage publication status.

### Book Metadata

Each book should support:

| Attribute | Description |
|---|---|
| Book ID | Unique identifier |
| Title | Book title |
| Description | Book summary |
| Cover Image | Book cover asset |
| Author | Associated author |
| Publisher | Associated publisher |
| Publication Date | Original publication date |
| Language | Content language |
| Categories | Book categories |
| Topics | Related topics |
| Minimum Age | Minimum recommended age |
| Maximum Age | Maximum recommended age |
| Reading Level | Reading difficulty |
| Content Format | Digital book, audiobook, etc. |
| Content Suitability | Suitability classification |
| Publication Status | Draft, review, published, archived |

## 7.5 Author Management

**Priority:** MVP

Administrators and authorised content managers should be able to:

- Create authors.
- Update author information.
- View author details.
- Associate authors with books.

## 7.6 Publisher Management

**Priority:** MVP

Capabilities:

- Create publisher records.
- Update publisher details.
- View publisher information.
- Associate publishers with books.

## 7.7 Category and Topic Management

**Priority:** MVP

The system should support structured book classification.

Examples:

- Fiction.
- Nonfiction.
- Science.
- Mathematics.
- History.
- Adventure.
- Fantasy.
- Animals.
- Nature.

Administrators should be able to create, update and manage categories and topics.

## 7.8 Age and Reading-Level Classification

**Priority:** MVP

Every published book should have suitable classification metadata.

The system should support:

- Recommended minimum age.
- Recommended maximum age.
- Reading level.
- Language.
- Content suitability.
- Content format.

The classification system should be extensible so that future reading-level standards can be introduced without redesigning the entire catalogue.

## 7.9 Digital Asset Management

**Priority:** MVP

### Description

Manage the digital files associated with books.

### Supported Initial Assets

- Book cover images.
- Digital book files.
- Supporting images.

### Functional Requirements

- Upload assets.
- Validate supported file types.
- Validate file size.
- Associate assets with books.
- Replace assets through authorised workflows.
- Remove or archive obsolete assets.
- Securely deliver authorised content.

Audio and video asset management will be expanded in later releases.

## 7.10 Content Review and Approval

**Priority:** MVP

### Description

Books must pass through an appropriate publishing workflow before appearing in the children's library.

### Initial Publishing States

1. Draft.
2. Pending Review.
3. Approved.
4. Published.
5. Rejected.
6. Archived.

### Workflow

Content Manager Creates Book → Adds Metadata and Assets → Submits for Review → Administrator Reviews → Approves or Rejects → Approved Content Is Published.

### Business Rules

- Draft books must not be visible to children.
- Pending-review books must not appear in the public catalogue.
- Only authorised users can approve content.
- Publishing must validate required metadata.
- Archived content must not appear in normal discovery results.
- Publishing actions should be recorded in audit logs.

## 7.11 Quiz Management

**Priority:** Post-MVP

Administrators and content managers should eventually be able to:

- Create quizzes.
- Associate quizzes with books.
- Add questions.
- Configure answer options.
- Define correct answers.
- Configure scoring.
- Publish or unpublish quizzes.

## 7.12 Audit Logs

**Priority:** MVP

Record important administrative operations.

Examples:

- User role changes.
- Book publication.
- Book removal or archival.
- Permission changes.
- Content updates.
- Administrative account actions.

Audit records should include the actor, action, affected resource and timestamp.

## 7.13 Platform Analytics

**Priority:** Future

Provide administrators with platform-level reporting.

Potential metrics:

- Registered parents.
- Active child profiles.
- Total published books.
- Books opened.
- Books completed.
- Reading sessions.
- Classroom activity.
- Assignment completion.

Analytics definitions must be established before metrics are used for operational decisions.

---

# 8. Content Discovery and Classification Rules

## 8.1 Content Visibility

Content visibility must depend on:

- Publication status.
- User permissions.
- Child age suitability.
- Parent-configured restrictions, when available.
- Content availability.

## 8.2 Age Suitability

The platform should support the proposed age groups:

- 0–2.
- 3–5.
- 6–8.
- 9–12.

The data model should support more granular age classifications if required.

## 8.3 Reading-Level Classification

Age and reading level must be treated as separate classification dimensions.

Two children of the same age may have different reading abilities.

The platform should therefore allow books to be classified by reading difficulty independently of their recommended age.

## 8.4 Language Classification

Every book should have an associated language.

Future discovery features should support filtering by preferred language.

## 8.5 Content Formats

The product should support the following content-format classifications:

1. Digital books.
2. Read-To-Me books.
3. Audiobooks.
4. Educational videos.

The MVP will prioritise digital books.

---

# 9. User Access and Permission Scope

Access control must be enforced through backend authorisation.

| Capability | Child | Parent | Educator | Admin | Content Manager |
|---|---|---|---|---|---|
| Browse published books | Yes | Yes | Yes | Yes | Yes |
| Read available books | Yes | Yes | Yes | As authorised | As authorised |
| Manage child profiles | No | Yes | No | As authorised | No |
| View child reading history | Own profile | Own children | Authorised students | As authorised | No |
| Manage classrooms | No | No | Yes | As authorised | No |
| Assign books | No | No | Yes | As authorised | No |
| Manage books | No | No | No | Yes | Yes, within permissions |
| Publish books | No | No | No | Yes | No |
| Manage users | No | No | No | Yes | No |
| Manage roles | No | No | No | Yes | No |
| View audit logs | No | No | No | Yes | No |

Additional rules:

1. Children must not manage their own account permissions.
2. Parents can only manage their associated children.
3. Educators can only access authorised classrooms and students.
4. Content managers cannot automatically publish content.
5. Administrative access must be explicitly authorised.
6. All sensitive operations must be validated by the backend.

---

# 10. Cross-Cutting Functional Requirements

The following requirements apply across multiple product modules.

## 10.1 Authentication and Session Management

- Secure login.
- Secure logout.
- Password hashing.
- Session or token management.
- Authentication expiry.
- Protected application routes.
- Appropriate authentication error handling.

## 10.2 Authorisation

- Role-based access control.
- Resource-level access validation.
- Parent-child relationship validation.
- Educator-classroom relationship validation.
- Administrative permission checks.

## 10.3 Input Validation

- Validate required fields.
- Validate data types.
- Validate file uploads.
- Validate identifiers.
- Reject malformed API requests.
- Return consistent validation errors.

## 10.4 Error Handling

The platform should provide consistent error responses for:

- Authentication failures.
- Authorisation failures.
- Missing resources.
- Invalid input.
- File upload failures.
- Database errors.
- Unexpected server errors.

Internal technical information must not be exposed to end users.

## 10.5 Notifications

**Priority:** Future

Potential notifications:

- Reading goal completion.
- Assignment reminders.
- Weekly reading summaries.
- Newly available books.
- Account-related notifications.

Notifications must follow parental and educator privacy requirements.

---

# 11. Non-Functional Scope

## 11.1 Security

The platform must implement:

- Secure authentication.
- Server-side authorisation.
- Role-based access control.
- Input validation.
- Secure password storage.
- Protection against SQL injection.
- Protection against cross-site scripting.
- CSRF protection where applicable.
- Secure file access.
- Rate limiting for sensitive endpoints.
- Audit logging.
- Secure configuration management.

## 11.2 Child Privacy and Safety

Because LittleShelf serves children, privacy and safety must influence the entire design.

Requirements:

- Collect only necessary personal information.
- Restrict access to child profiles.
- Avoid unnecessary public child information.
- Prevent unrestricted external navigation from the reading experience.
- Apply content suitability restrictions.
- Avoid behavioural advertising in the child experience.
- Securely manage parent-child relationships.
- Define data retention and deletion procedures.
- Review applicable child privacy and data protection requirements before public launch.

## 11.3 Performance

- Optimised book catalogue queries.
- Appropriate database indexes.
- Pagination for large datasets.
- Optimised image delivery.
- Efficient reading progress updates.
- Appropriate caching.
- Responsive user interactions.

## 11.4 Reliability

- Reliable reading progress persistence.
- Graceful error handling.
- Database transaction management.
- Application logging.
- Database backup procedures.
- Recovery planning.
- Monitoring of critical application operations.

## 11.5 Scalability

- Modular backend architecture.
- Efficient relational database design.
- Object storage for digital assets.
- Background processing where appropriate.
- Stateless API design where practical.
- Separation of analytics workloads when justified.

## 11.6 Accessibility and Usability

- Responsive design.
- Child-friendly navigation.
- Readable typography.
- Appropriate colour contrast.
- Keyboard accessibility.
- Accessible interactive controls.
- Clear error messages.
- Consistent navigation patterns.
- Accessible media controls.

---

# 12. MVP Feature Matrix

The following matrix defines the initial delivery boundary.

| Module | Feature | Priority |
|---|---|---|
| Kids App | Child profile selection | MVP |
| Kids App | Personalised home page | MVP |
| Kids App | Book discovery | MVP |
| Kids App | Search and filtering | MVP |
| Kids App | Book details | MVP |
| Kids App | Digital book reader | MVP |
| Kids App | Reading progress | MVP |
| Kids App | Reading history | MVP |
| Kids App | Bookmarks | MVP |
| Kids App | Favourites | MVP |
| Kids App | Read-To-Me | Post-MVP |
| Kids App | Audiobooks | Post-MVP |
| Kids App | Educational videos | Future |
| Kids App | Reading goals | Post-MVP |
| Kids App | Comprehension quizzes | Post-MVP |
| Kids App | Achievements | Future |
| Kids App | AI recommendations | Future |
| Parent | Registration and login | MVP |
| Parent | Child profile management | MVP |
| Parent | Reading activity dashboard | MVP |
| Parent | Reading history | MVP |
| Parent | Reading goals | Post-MVP |
| Parent | Content restrictions | Post-MVP |
| Parent | Subscription management | Future |
| Educator | Authentication | MVP |
| Educator | Classroom management | MVP |
| Educator | Student management | MVP |
| Educator | Book assignments | MVP |
| Educator | Student progress reports | MVP |
| Educator | Reading collections | Post-MVP |
| Educator | Classroom analytics | Post-MVP |
| Admin | Authentication | MVP |
| Admin | User management | MVP |
| Admin | Role and permission management | MVP |
| Admin | Book catalogue management | MVP |
| Admin | Author management | MVP |
| Admin | Publisher management | MVP |
| Admin | Category management | MVP |
| Admin | Age and reading-level classification | MVP |
| Admin | Digital asset management | MVP |
| Admin | Publishing workflow | MVP |
| Admin | Audit logs | MVP |
| Admin | Quiz management | Post-MVP |
| Admin | Platform analytics | Future |

---

# 13. Explicitly Excluded from MVP

The following features will not be included in the initial release.

## 13.1 Advanced Artificial Intelligence

- AI-generated stories.
- AI reading tutors.
- AI voice conversations.
- Advanced recommendation engines.
- Automated reading-level prediction.

These features require additional product research, safety evaluation and infrastructure.

## 13.2 Social Networking

- Public child profiles.
- Child-to-child messaging.
- Public comments.
- Public discussion forums.
- Social media sharing from child accounts.

## 13.3 Advanced Monetisation

- Family subscription billing.
- Multiple subscription tiers.
- Payment gateway integration.
- In-app purchases.
- Promotional campaigns.

## 13.4 Offline Synchronisation

- Downloading complete libraries.
- Offline account synchronisation.
- Cross-device offline progress reconciliation.

## 13.5 Advanced Analytics

- Predictive reading analytics.
- Machine-learning-based recommendations.
- Complex engagement scoring.
- Real-time analytics dashboards.

These exclusions keep the MVP focused on delivering a reliable and secure digital reading experience.

---

# 14. Feature Dependencies

Features must be implemented in an order that respects their technical dependencies.

| Feature | Dependency |
|---|---|
| Child Profiles | Parent Authentication |
| Profile Selection | Child Profiles |
| Book Discovery | Book Catalogue |
| Search | Book Catalogue and Metadata |
| Book Details | Book Catalogue |
| Digital Reader | Digital Book Assets and Access Control |
| Reading Progress | Child Profiles and Digital Reader |
| Reading History | Reading Progress and Sessions |
| Bookmarks | Child Profiles and Book Catalogue |
| Favourites | Child Profiles and Book Catalogue |
| Parent Dashboard | Child Profiles and Reading Data |
| Classroom Management | Educator Authentication |
| Student Management | Classroom Management |
| Book Assignments | Classroom and Book Catalogue |
| Student Reports | Assignments and Reading Data |
| Content Publishing | Book Catalogue and Approval Workflow |
| Audit Logs | Administrative Operations |

Implementation must respect these dependencies to avoid building features on incomplete foundations.

---

# 15. MVP Delivery Phases

## Phase 1 – Platform Foundation

Objectives:

Establish the application foundation and secure user management.

Deliverables:

- Repository and project structure.
- Angular application foundation.
- Symfony backend foundation.
- MySQL database configuration.
- Authentication.
- Parent accounts.
- Child profiles.
- Role-based access control.
- Basic automated tests.

## Phase 2 – Digital Library

Objectives:

Develop the content catalogue and discovery experience.

Deliverables:

- Book database structure.
- Book management.
- Author management.
- Publisher management.
- Categories and topics.
- Age classification.
- Reading-level classification.
- Book asset management.
- Search and filtering.
- Book details.
- Publishing workflow.

## Phase 3 – Reading Experience

Objectives:

Deliver the primary child reading journey.

Deliverables:

- Child reading home page.
- Book discovery.
- Digital reader.
- Reading sessions.
- Progress tracking.
- Reading history.
- Bookmarks.
- Favourites.

## Phase 4 – Parent and Educator Experiences

Objectives:

Provide reading supervision and classroom capabilities.

Deliverables:

- Parent dashboard.
- Reading activity reports.
- Educator authentication.
- Classroom management.
- Student management.
- Book assignments.
- Student progress reports.

## Phase 5 – Production Readiness

Objectives:

Prepare the platform for a reliable production deployment.

Deliverables:

- Automated unit tests.
- Integration tests.
- API tests.
- End-to-end tests for critical workflows.
- Docker configuration.
- CI/CD pipelines.
- Cloud deployment.
- Database backup strategy.
- Application logging.
- Monitoring.
- Security review.
- Technical documentation.

---

# 16. Testing and Acceptance Strategy

Every feature must be tested before it is considered complete.

## 16.1 Unit Testing

Test individual application components and business logic.

Examples:

- Age suitability validation.
- Book publication status.
- Reading progress calculations.
- Favourite management.
- Bookmark validation.
- Role permission checks.

## 16.2 Integration Testing

Test interactions between application modules.

Examples:

- Parent account and child profile creation.
- Child profile and reading history.
- Book catalogue and search.
- Reader and progress persistence.
- Educator and classroom management.
- Assignment and student progress.

## 16.3 API Testing

Validate:

- HTTP methods.
- Request validation.
- Response structures.
- Authentication requirements.
- Authorisation rules.
- Error responses.
- Pagination.
- Resource ownership.

## 16.4 End-to-End Testing

The following journeys must be tested.

### Journey 1: Parent Registration

1. Parent opens registration.
2. Parent submits valid details.
3. System validates the request.
4. Parent account is created.
5. Parent can authenticate.
6. Parent can access the dashboard.

Expected result: A valid parent account is created and accessible.

### Journey 2: Child Profile Creation

1. Parent logs in.
2. Parent opens profile management.
3. Parent creates a child profile.
4. Parent enters the required information.
5. System validates the information.
6. Profile is saved.
7. Profile appears in the profile selection screen.

Expected result: The child profile belongs to the correct parent.

### Journey 3: Book Discovery

1. Child selects a profile.
2. Child opens the home page.
3. System loads suitable books.
4. Child searches for a book.
5. Child applies filters.
6. Child opens a book.

Expected result: The child can discover and open an available suitable book.

### Journey 4: Reading Progress

1. Child opens a book.
2. Child reads several pages.
3. System records the reading position.
4. Child exits the reader.
5. Child returns later.
6. System restores the saved position.

Expected result: Reading progress is correctly persisted and restored.

### Journey 5: Parent Reading Monitoring

1. Parent logs in.
2. Parent selects a child.
3. Parent opens the reading dashboard.
4. System retrieves reading activity.
5. Parent views completed and ongoing books.

Expected result: The parent sees accurate information for their own child.

### Journey 6: Educator Book Assignment

1. Educator logs in.
2. Educator selects a classroom.
3. Educator selects an available book.
4. Educator creates an assignment.
5. Students access the assignment.
6. Students complete the reading activity.
7. Educator reviews progress.

Expected result: Assignment information and progress are correctly associated with the classroom and students.

### Journey 7: Content Publishing

1. Content manager creates a book.
2. Content manager adds metadata.
3. Content manager uploads the required assets.
4. Content manager submits the book for review.
5. Administrator reviews the book.
6. Administrator approves and publishes it.
7. Book appears in the children's catalogue.

Expected result: Only authorised and published content becomes available to children.

---

# 17. Definition of Done

A feature will be considered complete only when the following conditions are satisfied.

- [ ] Functional requirements are implemented.
- [ ] Frontend functionality is completed.
- [ ] Backend functionality is completed.
- [ ] Required database changes are implemented.
- [ ] API contracts are documented.
- [ ] Authentication and authorisation are validated.
- [ ] Input validation is implemented.
- [ ] Error handling is implemented.
- [ ] Unit tests are written.
- [ ] Integration tests are written where applicable.
- [ ] Relevant end-to-end tests pass.
- [ ] Security implications are reviewed.
- [ ] Code review is completed.
- [ ] Documentation is updated.
- [ ] Changes are merged into the appropriate branch.

A feature must not be marked complete merely because its interface is visible or its API returns a successful response.

---

# 18. Success Criteria

The MVP will be considered functionally successful when:

1. Parents can register and authenticate.
2. Parents can create and manage multiple child profiles.
3. Children can access their reading environments.
4. Children can discover age-appropriate books.
5. Children can search and filter the digital library.
6. Children can open and read available books.
7. Reading progress is persisted correctly.
8. Children can access their reading history.
9. Children can maintain bookmarks and favourites.
10. Parents can monitor their children's reading activity.
11. Educators can manage classrooms and students.
12. Educators can assign books.
13. Administrators can manage the book catalogue.
14. Content managers can submit books for approval.
15. Published content follows the required classification rules.
16. Role-based permissions are enforced on the backend.
17. Critical workflows have automated test coverage.
18. The application can be deployed using documented procedures.
19. Logging and monitoring are available.
20. Security and child privacy requirements have been reviewed.

---

# 19. Future Product Roadmap

After the MVP, LittleShelf can evolve through the following capabilities.

## Release 2 – Enhanced Reading Experience

- Audiobooks.
- Read-To-Me functionality.
- Audio narration.
- Reading goals.
- Comprehension quizzes.
- Enhanced reading reports.

## Release 3 – Personalisation

- Personalised book recommendations.
- Advanced discovery.
- Reading-level-based recommendations.
- Learning collections.
- Improved child reading preferences.

## Release 4 – Advanced Educational Capabilities

- AI-assisted learning experiences.
- Intelligent reading recommendations.
- Advanced educator analytics.
- Reading assessments.
- Personalised learning journeys.

## Release 5 – Platform Expansion

- Offline reading.
- Subscription management.
- Multi-language expansion.
- Advanced media delivery.
- Scalable analytics infrastructure.
- Additional educational content formats.

The roadmap is directional and does not represent a commitment to implement every feature.

---

# 20. Assumptions and Open Decisions

The following decisions must be validated before their related features are implemented.

1. Which digital book formats will the initial reader support?
2. Will the initial library contain licensed books, original books or both?
3. Which languages will be supported at launch?
4. What reading-level classification system will be used?
5. How will parent-managed child access work?
6. How will educators onboard students?
7. What student information is strictly necessary?
8. What are the applicable child privacy and data retention requirements?
9. How will digital book assets be stored and delivered?
10. How will book licensing and publishing permissions be verified?
11. What reading events will be recorded?
12. How will reading duration be calculated?
13. Will the initial product be available to individual families, schools or both?
14. What accessibility requirements will apply to the reader?
15. What content moderation and approval policies will be established?

These decisions should be documented before implementation of the affected features.

---

# 21. Product Reference and Independence

Primary product reference:

Epic Kids – https://www.getepic.com/in/

LittleShelf takes inspiration from the broader children's digital reading platform category.

However, LittleShelf will maintain its own:

- Product identity.
- Brand and visual design.
- Application architecture.
- Database design.
- Source code.
- Digital content.
- Reading experience.
- Product workflows.

The objective is to develop an independent, production-quality educational technology platform rather than reproduce another company's proprietary implementation.

---

# 22. Document Ownership and Maintenance

This document is the primary reference for LittleShelf feature scope.

It must be updated when:

- New features are approved.
- Existing requirements change.
- MVP boundaries change.
- Business rules are revised.
- Features are moved between releases.
- Acceptance criteria are modified.

All significant changes should be reflected in the document version history.

| Version | Description | Status |
|---|---|---|
| 1.0 | Initial detailed feature scope | Draft |

---

**End of Document**

**LittleShelf – Discover. Read. Listen. Grow.**