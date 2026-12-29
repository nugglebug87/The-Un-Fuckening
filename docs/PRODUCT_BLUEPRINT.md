# The UnFuckening: Complete Product and Technical Blueprint

**Subtitle:** Chaos Control  
**Tagline:** Fuck perfection. Celebrate progress.  
**Publisher:** Unfiltered Ink  
**Mascot:** Karma  
**Category:** Home organization, cleaning management, household productivity, and body doubling  
**Target platforms:** Android, iOS, and responsive web

## 1. Product vision

Build an original, fully functional household cleaning companion inspired by commonly available cleaning-app capabilities. Do not copy another company's source code, proprietary artwork, branding, or exact interface.

The product helps people who experience executive dysfunction, ADHD, depression, physical limitations, chronic overwhelm, busy households, clutter, or inconsistent routines answer: “Where do I even start?”

The application must reduce decision fatigue, break work into small actions, adapt to real-life interruptions, and celebrate progress rather than perfection. Users must be able to begin with a messy home and incomplete information. They must not need to organize the entire house before using the app.

## 2. Brand and visual design

Use Unfiltered Ink's gothic-luxury and rebellious street-art identity.

Palette: deep charcoal, matte black, hot pink, metallic silver, chrome, deep crimson, and white for contrast.

Visual direction:
- Bold, readable typography.
- Polished mobile-first layouts.
- Subtle transitions and restrained animation.
- Rose-inspired details.
- High-contrast accessibility.
- Clean, uncluttered cards and intuitive controls.
- No childish cartoon styling or generic corporate productivity aesthetic.

## 3. Mascot: Karma

Karma is the official interactive cleaning companion. Use the supplied Muse avatar as the reference: a gray bully-type dog with a white chest and toes, upright ears, headphones, and an ornate spiked collar featuring a pink rose.

Personality: loyal, calm, witty, encouraging, patient, occasionally sarcastic, and never judgmental.

Visual states: idle, encouraging, thinking, cleaning, celebrating, resting, mischievous, and supportive.

Example messages:
- “Pick up five things. That's it.”
- “Bad day? Minimum effort still counts.”
- “Let's handle one thing.”
- “Five minutes is better than five hours of thinking about it.”
- “Look at you, making progress.”

Support contextual messages and optional speech when a real text-to-speech integration is configured. Users control voice volume and frequency. Do not substitute another mascot.

## 4. Account creation and onboarding

Create a short onboarding flow collecting:
1. Display name.
2. Household name.
3. Household size.
4. Home type.
5. Number and types of rooms.
6. Available cleaning time.
7. Preferred cleaning days.
8. Reminder frequency and quiet hours.
9. Tasks to exclude or adapt for physical limitations.
10. Preferred motivational style.
11. Whether AI plans are desired.
12. Whether voice body doubling is desired.

Allow skipping and later editing. Offer room templates for kitchen, living room, dining room, bedrooms, bathrooms, laundry, entryway, hallways, storage rooms, garage, basement, and custom rooms. Support custom rooms subject to reasonable platform limits.

After onboarding, generate a starter cleaning plan automatically. Do not require manual entry of every chore.

## 5. Main dashboard

Show Karma, date, today's priorities, completed and remaining tasks, household progress, current streak, room status, and quick actions for starting a cleaning session, generating an AI plan, starting Body Double, adding a task, and running a quick reset.

Prominent section: **WHAT NEEDS UNFUCKING TODAY?**

Default to a manageable number of priorities, not the entire household backlog.

Daily capacity modes:
- Bare Minimum
- Low Energy
- Normal Day
- Productive Day
- Full Reset

Adjust workload to the selected capacity.

## 6. Interactive room system

Each room profile includes room name, image or illustration, cleanliness level, last-cleaned date, pending and completed chores, recurring tasks, notes, and cleaning history.

Provide visual room progression:
1. Freshly cleaned.
2. Slightly untidy.
3. Needs attention.
4. Messy.
5. Needs a reset.

Room appearance improves as tasks are completed. Progression must be based on configured task frequencies and elapsed time, not random punishment. Let users customize room imagery and cleanliness thresholds. Never permanently mark a room as failed because tasks were missed.

## 7. AI cleaning plan generator

Users describe what needs attention, for example: “My kitchen is a disaster,” “I need to clean the bathroom,” or “My bedroom has clothes everywhere.”

Convert descriptions into actionable tasks with:
- Task name and individual steps.
- Estimated time.
- Priority.
- Required supplies.
- Optional instructions.
- Completion tracking.

Distinguish cleaning, organizing, decluttering, sanitizing, and deep cleaning. Never recommend discarding belongings without user direction.

Controls:
- **MAKE THIS EASIER:** simplify the plan.
- **JUST GIVE ME THE FIRST STEP:** show one actionable instruction.

Users can edit, delete, reorder, and save plans. AI must use a real configured service. If no service is configured, show a clear unavailable state rather than fabricated output.

## 8. One-step-at-a-time cleaning mode

When a chore starts, show the current task, one instruction at a time, estimated time, progress, start/pause, complete, skip, need-help controls, and Karma's encouragement.

Example: Clean the kitchen counter.
1. Clear one section of the counter.
2. Remove obvious trash.
3. Put items that belong elsewhere into a temporary basket.
4. Wipe the cleared section.
5. Return remaining items to their places.

Track each step independently. Preserve partial progress when the user exits and resume at the last unfinished step.

## 9. Body Double mode

Provide a focused cleaning companion with room/chore selection, duration, voice or silent guidance, and optional background audio.

Durations: 5, 10, 15, 20, 30 minutes, or custom.

Include session timer, pause, resume, end, progress, optional spoken guidance, and session history. Karma offers occasional prompts, not constant chatter. Use real text-to-speech or voice integration when configured.

## 10. Before-and-after photos

Allow private before and after photographs associated with a room, chore, or session. Display side-by-side comparisons and historical progress. Users control access and deletion. Never publish or share images without explicit permission.

## 11. Household management

Support multiple household members with display names, profile images, assigned rooms and chores, task history, completion statistics, and configurable permissions.

Administrators can assign, reassign, and make chores available for claiming. Members can claim available chores. Respect individual abilities and restrictions; never assume all members have identical responsibilities or capacity.

## 12. Chore management

Each chore supports:
- Custom title and description.
- Room and household association.
- Assigned member.
- Priority and estimated duration.
- Frequency and due date.
- Individual steps.
- Required supplies.
- Completion status and history.

Frequencies: one-time, daily, every few days, weekly, biweekly, monthly, quarterly, every six months, annually, or custom.

On completion, calculate the next due date. Editing a recurrence must preserve historical completion records.

## 13. Smart cleaning schedule

Generate schedules using room and household size, available time, task frequency, capacity, assignments, events, missed tasks, and preferences.

If a day is missed, do not stack every missed task onto the next day. Redistribute based on priority, capacity, and available time.

Include **REBUILD MY SCHEDULE** to reorganize upcoming tasks. Include Guest Preparation mode to prioritize visible essentials before an event, and Quick Reset mode to restore basic household function.

## 14. Quick cleaning modes

Provide editable presets:
- Five Minute Rescue
- Kitchen Reset
- Bathroom Reset
- Living Room Reset
- Bedroom Reset
- Whole House Reset
- Company Is Coming
- Laundry Rescue
- Clutter Control
- Deep Cleaning
- Low Energy Mode
- Weekend Reset

Each preset generates suitable steps and estimated durations.

## 15. Motivation and rewards

Award points for completed tasks, individual steps, cleaning sessions, returning after missed days, weekly goals, and recurring routines.

Include XP, levels, badges, achievement cards, weekly progress, and personal records. Celebrate participation, not perfection. Never remove earned points for missed days and never shame users for broken streaks.

First-task achievement: **THE UNFUCKENING BEGINS.**

## 16. Household supplies inventory

Optional inventory fields: product name, category, quantity, storage location, low-supply threshold, and notes.

Categories include cleaning products, laundry supplies, paper products, trash bags, sponges, brushes, and household essentials. Associate supplies with chores when useful.

## 17. Notifications

Support configurable daily check-ins, upcoming chores, recurring tasks, household assignments, encouragement, and weekly summaries.

Respect quiet hours and frequency settings. Never repeatedly nag users about overdue tasks. Allow all notifications to be disabled.

## 18. Cleaning history and analytics

Track completed chores and steps, time spent, frequently cleaned rooms, cleaning intervals, household participation, weekly accomplishments, and photo comparisons.

Present useful visual summaries without shaming or ranking household members.

## 19. Customization

Allow customization of theme, room names and images, chore categories, frequencies, instructions, reminders, Karma messages, duration estimates, household members, and reward preferences.

## 20. Database design

Create normalized, properly related collections/tables with unique identifiers, timestamps, validation, and ownership rules.

### Users
User ID, display name, email, profile image, preferences, account settings.

### Households
Household ID, owner ID, name, settings.

### Household Members
Member ID, household ID, user ID, role, permissions.

### Rooms
Room ID, household ID, name, image, cleanliness state, last-cleaned date.

### Chores
Chore ID, room ID, household ID, title, description, priority, frequency, due date, assigned member, estimated duration, status.

### Chore Steps
Step ID, chore ID, instruction, sequence, completion status, completion timestamp.

### Cleaning Sessions
Session ID, user ID, room ID, chore ID, start time, end time, duration, status.

### Cleaning Plans
Plan ID, user ID, room ID, title, generated instructions, creation date.

### Photos
Photo ID, user ID, room ID, chore ID, secure image location, photo type, creation date.

### Rewards
Reward ID, user ID, points, level, achievement, date earned.

### Notifications
Notification ID, user ID, notification type, scheduled time, status.

### Supplies
Supply ID, household ID, name, category, quantity, location, low-supply threshold.

### Cleaning History
History ID, household ID, room ID, chore ID, user ID, completion date, duration.

Enforce household-level authorization and user ownership on every read and write. Prevent cross-household data leakage.

## 21. Navigation

Main navigation:
1. Home
2. Rooms
3. Clean
4. Schedule
5. Household
6. Progress
7. Settings

Make the primary cleaning action accessible from every major screen. Keep navigation consistent and intuitive.

## 22. Technical requirements

Build a real working application, not a static mockup.

Required:
- Functional authentication.
- Persistent database.
- Correct user and household permissions.
- Responsive mobile-first interface.
- Android and iOS support.
- Error handling and validation.
- Loading and empty states.
- Search and filtering.
- Image upload and secure storage.
- Reliable task completion and recurring scheduling.
- Persistent session and cleaning history.
- Accessible text sizing and contrast.
- Time-zone-aware scheduling.
- Secure handling of personal data and photos.

Every button must perform its intended action. Every form must save. Navigation must work. Do not label placeholders as functional features. Identify external integrations that require configuration.

## 23. Build phases

### Phase 1: Functional foundation
Authentication, onboarding, household setup, rooms, chores, database, and dashboard.

### Phase 2: Cleaning engine
Task generation, individual steps, completion tracking, recurring schedules, and room progression.

### Phase 3: Karma companion
Mascot integration, contextual messages, motivational prompts, and visual states.

### Phase 4: Body Double
Session timer, guided instructions, voice integration, and session history.

### Phase 5: Advanced features
AI cleaning plans, before-and-after photos, household collaboration, rewards, inventory, and analytics.

### Phase 6: Polish and testing
Responsive design, accessibility, performance, error handling, security, and complete functional testing.

## 24. Acceptance tests

Before release, verify:
1. A new user can register and sign in.
2. A user can create a household.
3. A user can add and edit rooms.
4. A user can create custom chores.
5. AI plans work when configured and show a proper unavailable state otherwise.
6. Chores support multiple steps.
7. Steps can be completed independently.
8. Progress persists after leaving and reopening the app.
9. Recurring tasks calculate correct next due dates.
10. Room cleanliness states update correctly.
11. Body Double sessions start, pause, resume, and finish.
12. Cleaning history records completed work.
13. Household members receive appropriate assignments.
14. Before-and-after photos can be saved and deleted.
15. Rewards calculate correctly and are never revoked for missed days.
16. Notifications respect preferences and quiet hours.
17. Mobile layouts work on supported screen sizes.
18. Users can edit and delete their own data.
19. Missed tasks do not create an overwhelming backlog.
20. No feature is presented as working when it is not.
21. Household data cannot be accessed by unauthorized users.
22. Time-zone and daylight-saving changes do not corrupt schedules.

## 25. Product standard

The UnFuckening must feel like a personal cleaning companion, not another boring checklist. It recognizes that a messy house and an overwhelming life are not the same thing.

The experience should make starting easier, progress visible, and household maintenance more manageable without demanding perfection.

**You do not have to finish everything. You just have to start somewhere.**

**THE UNFUCKENING — CHAOS CONTROL**  
*Fuck perfection. Celebrate progress.*  
**By Unfiltered Ink.**
