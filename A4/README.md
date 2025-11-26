# Team: UXbusters
**Human Computer Interaction - 2025/2026**

# 1. Project Name
The project name is: **MoveMate**.

# 2. List of Violations

## 2.1. Smartphone
### H1 – Visibility of System Status
1. **Where:** Navigation bar (almost everywhere)  
   **What:** The currently selected icon (where the user is working) in the navigation bar (home, event map, calendar, add) is not highlighted.  
   **Why:** The user does not receive clear feedback about their current position.  
   **Severity:** 3

2. **Where:** Chat  
   **What:** Messages do not display a timestamp.  
   **Why:** The lack of temporal context may create confusion regarding how recent a message is, creating ambiguity in the conversation.  
   **Severity:** 2

3. **Where:** Chat  
   **What:** The sender of the message is not shown in the chat.  
   **Why:** The absence of the name or/and picture message sender in a group chat may cause confusion and make it difficult to follow the conversation flow.  
   **Severity:** 4

4. **Where:** Edit event  
   **What:** When opening the screen, the user is taken back to the event creation page where the “Create” button becomes “Delete”.  
   **Why:** The user cannot edit an existing event because no event-editing screen exists.  
   **Severity:** 4

5. **Where:** Past events page  
   **What:** There is no section showing past events organized by the user.  
   **Why:** The user cannot view the list of events they previously created.  
   **Severity:** 2

### H2 – Match Between System and the Real World
1. **Where:** Home – main page – “How are you feeling today.” / Homepage – emotion icons  
   **What:** The emojis look like interactive elements, but users cannot click them.  
   **Why:** Since emojis are often used as a rating system in real life, users may expect them to be clickable, creating a mismatch between interface appearance and actual functionality.  
   **Severity:** 2

2. **Where:** Everywhere / Homepage – emotion icons  
   **What:** The search icon does not reflect the action the user is expected to perform.  
   **Why:** The magnifying glass-icon suggests a search function and may confuse the user, preventing them from understanding that events are selected and explored through a map. A map icon would be more appropriate than the magnifying glass.  
   **Severity:** 3

### H3 – User Control and Freedom
1. **Where:** Daily Check-in (Task 1 / page)  
   **What:** The app does not allow users to move freely between questions, as there are no forward or back arrows to navigate through them.  
   **Why:** The lack of navigation controls in a numbered question flow restricts user freedom and forces a fixed path.  
   **Severity:** 2

2. **Where:** Plan an event (from “Edit” section of Picnic at the park)  
   **What:** The “Save/Update” button is missing after editing the event.  
   **Why:** The absence of a way to confirm the changes prevents users from finalizing their modification, making them feel like they can’t have control and uncertain whether their input has been modified.  
   **Severity:** 4

3. **Where:** Suggested events / Chat / Past events / Plan an event / Daily Check-in page  
   **What:** The page does not contain a Back button to return to the previous page or previous questions.  
   **Why:** The absence of a Back command limits the user’s freedom to move through the app and modify previous answers.  
   **Severity:** 2–3

### H4 – Consistency and Standards
1. **Where:** Plan an event – from “Edit” section of Picnic at the park  
   **What:** After pressing Edit, the page still displays “Plan,” which is not appropriate for the editing context.  
   **Why:** Misleads users into thinking they are creating a new event rather than modifying an existing one. “Update” would be more appropriate.  
   **Severity:** 3

2. **Where:** Plan an event  
   **What:** The “Create” button is not fully aligned with the wording used elsewhere, which focuses on “Plan.”  
   **Why:** Mild inconsistency in terminology slightly reduces clarity.  
   **Severity:** 1

3. **Where:** Plan an event – Typology  
   **What:** Multi-select checkbox allows selecting multiple categories, but events can belong to only one category.  
   **Why:** Confusion due to inconsistency between design and system logic.  
   **Severity:** 3

4. **Where:** Homepage – emotion icons  
   **What:** The second emoji looks happier than the first one.  
   **Why:** Visual inconsistency makes the emotional scale ambiguous.  
   **Severity:** 2

5. **Where:** Daily Check-in page  
   **What:** There are 5 emotional states on the home page, but only 4 in the quiz.  
   **Why:** Reduces content consistency and confuses the user about the emotional model used.  
   **Severity:** 3

6. **Where:** Chat screen  
   **What:** Sender name and message timestamps are missing.  
   **Why:** The message structure is inconsistent with standard chat applications.  
   **Severity:** 3

7. **Where:** Chat screen  
   **What:** The chat title does not match the event title.  
   **Why:** Users may expect them to match.  
   **Severity:** 2

8. **Where:** Bottom bar  
   **What:** When opening a screen reachable from the bottom bar but not the home page, the “Home” button remains highlighted.  
   **Why:** The indicator of the active screen is inconsistent.  
   **Severity:** 3

9. **Where:** Events map page  
   **What:** The icons representing event types do not appear on the map locations.  
   **Why:** Users cannot immediately recognize the type of each place without clicking on it.  
   **Severity:** 2

10. **Where:** Homepage – “2 events” text  
    **What:** The text “2 events” is underlined.  
    **Why:** Visually appears as emphasized text instead of a button, causing ambiguity.  
    **Severity:** 2

11. **Where:** Calendar page  
    **What:** “Organized by you!” appears inside each event.  
    **Why:** This label should be placed outside, grouping the user’s events instead of repeating it for each one.  
    **Severity:** 2

### H5 – Error Prevention
1. **Where:** Everywhere there is a Quit/Delete button / Daily Check-in page / Event page  
   **What:** No confirmation message before irreversible actions (quitting or deleting).  
   **Why:** Users may accidentally lose progress or unintentionally cancel participation in events.  
   **Severity:** 3–4

### H6 – Recognition Rather Than Recall
1. **Where:** Plan an event – after edit / Event map / Plan an event page  
   **What:** Event details or selected types are not shown.  
   **Why:** Forces the user to remember information before re-entering it, increasing the risk of mistakes.  
   **Severity:** 3–4

### H7 – Flexibility and Efficiency of Use
1. **Where:** Event map  
   **What:** Three pins are shown on the map, but only one displays information, and there is no scrolling mechanism.  
   **Why:** Limits navigation between multiple events in the selected area, reducing flexibility and efficiency.  
   **Severity:** 2

## 2.2. Smartwatch

### H1 – Visibility of System Status
1. **Where:** Self-reflection quiz and Create event screen  
   **What:** The app lacks a visual indicator to report quiz progress or the event creation step. The user does not know how long the quiz is or how many questions remain.  
   **Why:** The user doesn't know what percentage of progress they have reached. A progress bar appears on some pages but disappears on others, or is missing entirely.  
   **Severity:** 2

2. **Where:** Calendar, Event list, and Homepage  
   **What:** Feedback is ambiguous or missing. The "Check-in" button name doesn't explain the action. In the calendar, a small dot doesn't clarify if an event is booked or just scheduled. It is not visible which events were created by the user vs. others.  
   **Why:** The system does not provide appropriate and immediate feedback. The user must rely on memory or guess the button's function (e.g., "Check-in" actually means self-reflection).  
   **Severity:** 2–3

3. **Where:** Quiz and Event Creation flow  
   **What:** There is no feedback/confirmation screen after creating an event or finishing the quiz. It is not clear if the daily emotional check-in has already been done for the day.  
   **Why:** Users should be informed about the changes they requested (e.g., success state) and the frequency limits of actions.  
   **Severity:** 2–3

### H2 – Match Between System and the Real World
1. **Where:** Create event screen  
   **What:** The user cannot insert the title of the event during creation, yet existing events display a title.  
   **Why:** The app doesn't follow the normal event creation flow or mental model. Information requested is inconsistent with information displayed.  
   **Severity:** 3

2. **Where:** Homepage ("Check-in" Button)  
   **What:** The smiling emoji icon on the "Check-in" button does not suggest the idea of "Check-in" or self-reflection.  
   **Why:** Using an unfamiliar or ambiguous metaphor does not match the expected real-world function; a smiling face does not clearly convey the diary/mood function.  
   **Severity:** 3

3. **Where:** Event Details (Scrolling)  
   **What:** The scroll bar is digital rather than analog (e.g., using the watch crown).  
   **Why:** The interaction does not follow the familiar conventions expected for a smartwatch device.  
   **Severity:** 3

### H3 – User Control and Freedom
1. **Where:** Calendar and Event screens  
   **What:** The user cannot modify, delete, or check the summary of an event they created.  
   **Why:** Users should be able to correct information they have entered or manage events they organized.  
   **Severity:** 3–4

2. **Where:** Homepage and Quiz  
   **What:** The self-reflection quiz is mandatory to access other features (events) and can only be done once a day.  
   **Why:** The user is forced into a tunnel and cannot redo the task or access the main app features without completing the specific flow first.  
   **Severity:** 4

### H4 – Consistency and Standards
1. **Where:** Event List and Creation  
   **What:** Inconsistencies in logic and visuals: Users can set a radius filter in the list but create events outside that radius. Progress bars disappear on some pages. Selected data backgrounds vary (black vs white). Address formats differ (State included vs excluded).  
   **Why:** Users may believe they are creating an event within the filter distance. Visual inconsistencies confuse the user regarding system status and data formatting.  
   **Severity:** 1–3

2. **Where:** Event Details  
   **What:** The "Join" button is visible even for events created by the user. The "Leave" button is ambiguous regarding whether it means leaving the event or the screen.  
   **Why:** A user should not be able to "Join" their own event. Labels should clearly communicate the action (e.g., "Back" vs "Leave Event").  
   **Severity:** 3–4

### H5 – Error Prevention
1. **Where:** Quiz and Event Creation  
   **What:** Swiping right to go back causes immediate data loss without a confirmation warning.  
   **Why:** The application should prevent unwanted data loss from accidental navigation.  
   **Severity:** 4

2. **Where:** Input fields (Voice and Participants)  
   **What:** Voice dictation accepts text without validation. It is unclear if the participant number is a minimum or maximum.  
   **Why:** Users may enter invalid addresses or incorrect participant constraints because the fields are unclear or lack validation.  
   **Severity:** 3

### H6 – Recognition Rather Than Recall
1. **Where:** Calendar page  
   **What:** There are no arrows to indicate how to scroll to change the month.  
   **Why:** Users do not know, without trying, if they have to swipe up-down or left-right to change the view.  
   **Severity:** 1

2. **Where:** Calendar screen  
   **What:** The user cannot distinguish between an event they created and one they joined by looking at the calendar.  
   **Why:** The user has to remember which are the events they created versus the ones they joined.  
   **Severity:** 2

### H7 – Flexibility and Efficiency of Use
1. **Where:** List of events/activities  
   **What:** The "Create event" button is located only at the end of the list.  
   **Why:** This forces the user to scroll through the entire list to find the option, making the action inefficient if the list is long.  
   **Severity:** 2–3

2. **Where:** Input mechanisms (Distance, Voice, Participants)  
   **What:** Distance selection is limited to discrete values (1, 2, 5, 10 km) without custom or "All" options. Voice input for descriptions is chaotic. Scrolling through participant numbers is slow.  
   **Why:** Limits personalization (no custom radius), makes entering complex info chaotic, and scrolling large numbers is inefficient.  
   **Severity:** 1–4

3. **Where:** Mood Setting  
   **What:** The section uses a questionnaire instead of quick buttons (e.g., emojis) for mood selection.  
   **Why:** This approach is inefficient for a frequent action on a small device like a smartwatch.  
   **Severity:** 2

### H8 – Aesthetic and Minimalist Design
1. **Where:** Event Details (Scrolling)  
   **What:** When scrolling down, the absence of a background or visual support makes the experience feel "completely flat."  
   **Why:** Even for a low-fi prototype, the lack of visual hierarchy makes the experience feel less engaging.  
   **Severity:** 0

### H9 – Help Users Recognize, Diagnose, and Recover from Errors
1. **Where:** Screen of an event/activity  
   **What:** There is no check (confirmation) on the join/leave action.  
   **Why:** The user can accidentally join or leave an event without a safety net.  
   **Severity:** 2

# 3. Choosen Paper Prototype and Motivantion
We choose to move on with the **smartphone prototype**. Because it offers more flexibility (for instance, creating a new event is easier on the smartphone using the keyboard, whereas the smartwatch relies on a voice assistant, which can be more challenging to use). The smartphone is also simplet to use, it can supports more features and it is more widely accessible, as not everone owns a smartwatch, but almost everyone has a smartphone.

# 4. Screens of the Medium-Fidelity prototype

# 5. Plan for the High-Fidelity Prototype