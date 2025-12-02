# Team: UXbusters
**Human Computer Interaction**  
**2025/2026**

# 1. Project Name
The project name is: **MoveMate**.

# 2. List of Violations

## 2.1. Smartphone
### H1 – Visibility of System Status
1. **Where:** Navigation bar (almost everywhere)          
   **What:** The currently selected icon (where the user is working) in the navigation bar is not highlighted.  
   **Why:** The user does not receive clear feedback about their current position.  
   **Severity:** 3 

2. **Where:** Chat  
   **What:** Messages do not display a timestamp.  
   **Why:** The lack of temporal context may create confusion regarding how recent a message is.  
   **Severity:** 2-3  

3. **Where:** Chat  
   **What:** The sender of the message is not shown in the chat.  
   **Why:** The absence of the name or picture in a group chat makes it difficult to follow the conversation flow.  
   **Severity:** 3-4  

4. **Where:** Edit event  
   **What:** When opening the screen, the user is taken back to the event creation page where the “Create” button becomes “Delete”.  
   **Why:** The user cannot edit an existing event because no event-editing screen exists.  
   **Severity:** 4  

5. **Where:** Past events page  
   **What:** There is no section showing past events organized by the user.  
   **Why:** The user cannot view the list of events they previously created.  
   **Severity:** 2

### H2 – Match Between System and the Real World
1. **Where:** Home page – “How are you feeling today”  
   **What:** The emojis look like interactive elements, but users cannot click them.  
   **Why:** Users expect emojis to be clickable rating systems, creating a mismatch with functionality.  
   **Severity:** 2

2. **Where:** Everywhere / Homepage  
   **What:** The search icon (magnifying glass) does not reflect the action (exploring a map).  
   **Why:** The icon suggests a keyword search rather than map exploration.  
   **Severity:** 3

### H3 – User Control and Freedom
1. **Where:** Daily Check-in  
   **What:** The app does not allow users to move freely between questions (no forward/back arrows).  
   **Why:** The lack of navigation controls forces a fixed path.  
   **Severity:** 2

2. **Where:** Plan an event (from “Edit” section)  
   **What:** The “Save/Update” button is missing after editing the event.  
   **Why:** The absence of a way to confirm changes prevents users from finalizing modifications.  
   **Severity:** 4

3. **Where:** Suggested events / Chat / Past events / Plan an event  
   **What:** The page does not contain a Back button.  
   **Why:** Limits the user’s freedom to return to the previous screen.  
   **Severity:** 2–3

### H4 – Consistency and Standards
1. **Where:** Plan an event (Edit mode)  
   **What:** After pressing Edit, the page title still displays “Plan”.  
   **Why:** Misleads users into thinking they are creating a new event rather than modifying one.  
   **Severity:** 3

2. **Where:** Plan an event  
   **What:** The “Create” button is not fully aligned with the wording used elsewhere (“Plan”).  
   **Why:** Inconsistency in terminology reduces clarity.  
   **Severity:** 1

3. **Where:** Plan an event – Typology  
   **What:** Multi-select checkbox allows selecting multiple categories, but events can belong to only one.  
   **Why:** Inconsistency between interface design and system logic.  
   **Severity:** 3

4. **Where:** Homepage – emotion icons  
   **What:** The visual scale of emojis is inconsistent (second looks happier than first).  
   **Why:** Makes the emotional scale ambiguous.  
   **Severity:** 2  

5. **Where:** Daily Check-in page  
   **What:** Mismatch in number of emotional states (5 on home vs 4 in quiz).  
   **Why:** Confuses the user about the emotional model used.  
   **Severity:** 3

6. **Where:** Chat screen  
   **What:** The chat title does not match the event title.  
   **Why:** Users expect them to match for context.  
   **Severity:** 2

7. **Where:** Bottom bar  
   **What:** The “Home” button remains highlighted when on other screens.  
   **Why:** The indicator of the active screen is inconsistent.  
   **Severity:** 3

8. **Where:** Events map page  
   **What:** The icons representing event types do not appear on the map locations.  
   **Why:** Users cannot recognize the type of place without clicking.  
   **Severity:** 2

9. **Where:** Homepage – “2 events” text  
   **What:** The text “2 events” is underlined (looks like a link) rather than a button.  
   **Why:** Visually ambiguous.  
   **Severity:** 2

10. **Where:** Calendar page  
    **What:** “Organized by you!” appears inside each event card.  
    **Why:** Should be a section header rather than repeated content.  
    **Severity:** 2

### H5 – Error Prevention
1. **Where:** Quit/Delete buttons  
   **What:** No confirmation message before irreversible actions.  
   **Why:** Users may accidentally lose progress or cancel participation.  
   **Severity:** 3–4

### H6 – Recognition Rather Than Recall
1. **Where:** Plan an event (Edit)  
   **What:** Event details are not shown when re-entering the screen.  
   **Why:** Forces the user to remember information before re-entering it.  
   **Severity:** 3–4

### H7 – Flexibility and Efficiency of Use
1. **Where:** Event map  
   **What:** Only one pin displays info; no scrolling mechanism.  
   **Why:** Limits navigation between multiple events in the selected area.  
   **Severity:** 2

## 2.2. Smartwatch

### H1 – Visibility of System Status
1. **Where:** Homepage & Daily Check-in  
   **What:** The button label "Check-in" is ambiguous, and the daily limit (once per day) is not communicated.  
   **Why:** Users do not understand the function (emotional reflection) or the system rules regarding frequency.  
   **Severity:** 2–3

2. **Where:** Check-in Quiz & Event Creation  
   **What:** There is no progress indicator (e.g., stepper or progress bar) during the quiz or event creation flow.  
   **Why:** Users do not know how long the task is or how many steps remain.  
   **Severity:** 2

3. **Where:** Completion Screens  
   **What:** There is no success feedback or results summary after finishing a quiz or creating an event.  
   **Why:** Users are not informed if their action was successful or what their emotional result is.  
   **Severity:** 2–3

4. **Where:** Calendar & Event List  
   **What:** System status is abstract or missing: small dots on the calendar are unclear, and the list does not distinguish between user-created events and others.  
   **Why:** Users cannot instantly recognize the status of events (booked vs. available vs. created).  
   **Severity:** 3

### H2 – Match Between System and the Real World
1. **Where:** Homepage ("Check-in")  
   **What:** The smiling emoji icon does not represent a diary/self-reflection function.  
   **Why:** The metaphor is ambiguous; a smile suggests a mood rather than an action.  
   **Severity:** 3

2. **Where:** Event Creation  
   **What:** The user cannot insert a Title for the event, yet existing events display titles.  
   **Why:** Mismatch with the user's mental model of how events are created and displayed.  
   **Severity:** 3

3. **Where:** Scrolling Interaction  
   **What:** The scroll bar is digital/visual only.  
   **Why:** It ignores the smartwatch hardware convention (analog crown) for scrolling.  
   **Severity:** 3

### H3 – User Control and Freedom
1. **Where:** Event Management  
   **What:** Users cannot edit or delete an event they created.  
   **Why:** Prevents users from recovering from errors or changing plans.  
   **Severity:** 3–4

2. **Where:** Workflow Tunnel  
   **What:** The self-reflection quiz is mandatory before accessing other features.  
   **Why:** Restricts freedom; users cannot access the main app (events) without performing a specific task first.   
   **Severity:** 4

### H4 – Consistency and Standards
1. **Where:** Event Creation (Logic & Visuals)  
   **What:** Inconsistency between radius filter (limited) and creation address (unlimited); visual inconsistencies in progress bars and data backgrounds.  
   **Why:** Confusing system logic and lack of standard UI patterns.  
   **Severity:** 1–3

2. **Where:** Event Interaction  
   **What:** The "Join" button appears on events the user created; the "Leave" button is ambiguous (leave event vs. leave screen).  
   **Why:** Users should not be able to join their own event; labels must be unambiguous.  
   **Severity:** 3–4

### H5 – Error Prevention
1. **Where:** Navigation (Swipe Back)  
   **What:** Swiping right to go back in the Quiz or Creation flow causes immediate data loss without warning.  
   **Why:** High risk of accidental data loss.  
   **Severity:** 4

2. **Where:** Input Validation  
   **What:** Voice dictation accepts any text without validation; Participant limits are unclear (min vs max).  
   **Why:** Allows entry of invalid or incorrect data.  
   **Severity:** 3

### H6 – Recognition Rather Than Recall
1. **Where:** Calendar Navigation  
   **What:** No arrows or cues to indicate how to scroll months.  
   **Why:** Users must guess the interaction (swipe vs. tap) or rely on memory.  
   **Severity:** 1

2. **Where:** Event Identification  
   **What:** Users cannot distinguish joined events from created events in the calendar/list view.  
   **Why:** Forces users to rely on memory to track their own activities.  
   **Severity:** 2

### H7 – Flexibility and Efficiency of Use
1. **Where:** Event List  
   **What:** The "Create Event" button is at the bottom of a potentially long list.  
   **Why:** Inefficient; forces extensive scrolling to perform a primary action.  
   **Severity:** 2–3

2. **Where:** Input Efficiency  
   **What:** Distance selection is discrete (no custom values); Participant selection is slow (scrolling); Voice input is chaotic for long descriptions; Mood selection uses a questionnaire instead of quick buttons.  
   **Why:** The interface lacks accelerators and makes data entry slow on a wearable device.  
   **Severity:** 2–4

### H8 – Aesthetic and Minimalist Design
1. **Where:** Event Details  
   **What:** Scrolling content lacks background/visual hierarchy.  
   **Why:** Experience feels "flat" (minor issue).  
   **Severity:** 0

### H9 – Help Users Recognize, Diagnose, and Recover from Errors
1. **Where:** Join/Leave Action  
   **What:** No confirmation dialog for joining or leaving events.  
   **Why:** Users might accidentally trigger actions without a safety net.  
   **Severity:** 2

# 3. Selected Prototype and Motivation
We have chosen to move forward with the **Smartphone Prototype**.

**Motivation:**
The smartphone platform offers significantly higher flexibility and efficiency for our specific use cases. Specifically, complex tasks such as creating a new event are much more usable on a smartphone interface (utilizing a full keyboard) compared to the smartwatch, which relies heavily on voice assistants or limited inputs which are features that proved challenging and error-prone in our low-fidelity testing. Furthermore, the smartphone is more widely accessible and capable of supporting the rich feature set required for *MoveMate*.

We did not explicitly move features from the Smartwatch to the Smartphone, as the Smartphone prototype already encompassed the core functionality with better usability potential.

# 4. Medium-Fidelity Prototype Screens
We have created two interactive medium-fidelity screens in Figma, focusing on the **Home Page** and the **Plan an Event** flow. These screens were selected because they represent the most frequent user actions and contained several high-priority violations regarding consistency and navigation.

![Screen 1 and 2](img/screens.png)

**Public Link:** [Figma Public Link](https://www.figma.com/design/I6HEvXqhgwLMr2Npo5V78G/MoveMate-Medium-Fidelity?node-id=0-1&t=TzLgnOvgrvSNZiAq-1)

**Note:** In the Figma link there is an interactive sequence that can be run as a prototype, with some elements implemented. To correctly view the interactions, start from the "Home Page". Also, the “Plan an Event" screen in the screenshot above shows the empty skeleton (what a user sees before entering any data), while in the interactive prototype example, the fields appear already filled in.

**Fixed Violations in these screens:**
* **H1.1 & H4.7 (Visibility & Consistency):** The navigation bar now clearly highlights the active screen (Home icon vs. Plus icon) to show system status.
* **H2.1, H4.4 & H4.5 (Match with Real World & Consistency):** We removed the ambiguous emoji rating system from the Home Page check-in to resolve inconsistencies in the emotional model and clickability issues.
* **H2.2 (Match with Real World):** The confusing magnifying glass icon has been replaced with a Map icon to correctly represent the "Events Map" feature.
* **H4.2 (Consistency):** The "Create" button has been renamed to "**Plan** the Event!" to match the page title and terminology used throughout the app.
* **H4.3 (Standards):** The "Event Category" selection is now a **Dropdown menu** instead of a multi-select checkbox, enforcing the logic that an event can only have one category.
* **H4.9 (Consistency):** The "2 events" text on the Home page is now a clearly defined button.
* **H5.1 (Error Prevention):** We demonstrated a confirmation modal ("Are you sure...?") in the Plan Event flow to prevent accidental data loss.

# 5. Plan for the High-Fidelity Prototype
In the upcoming High-Fidelity prototype, we will address the remaining violations (Severity 3 and 4) along with several Severity 2 issues to improve overall usability. Below is the detailed plan mapping our intended fixes to the specific violations listed in Section 2.

### Navigation and Feedback (H1, H3, H5, H7)
* **[Violation 2.1 H1.2] Chat Timestamp:** We will implement timestamps inside message bubbles to provide necessary temporal context.
* **[Violation 2.1 H1.3] Chat Sender:** We will display the sender's name or avatar over message bubbles in group chats to reduce confusion.
* **[Violation 2.1 H1.5] Past Events:** We will add a dedicated section (accessible via an "# events" button or nav icon) listing events organized by the user, sorted chronologically.
* **[Violation 2.1 H3.1] Daily Check-in Navigation:** We will insert backward and forward arrows to allow users to navigate freely between emotional check-in questions.
* **[Violation 2.1 H3.3] Global Navigation:** We will ensure a "Back" button is present on all sub-pages (Suggested events, Chat, Past events, Plan event) to prevent dead ends.
* **[Violation 2.1 H5.1] Error Prevention:** We will implement confirmation dialogs that appear when a user attempts to "Quit" a check-in or "Delete" an event to prevent accidental data loss (similar to the modal demonstrated in our Mid-Fi "Plan Event" flow).
* **[Violation 2.1 H7.1] Map Browsing:** We will implement a horizontal scrolling mechanism for the event preview card on the map, allowing users to browse all events in the selected area efficiently.

### Event Management and Consistency (H1, H3, H4, H6)
* **[Violation 2.1 H1.4 & H6.1] Edit Mode Layout:** We will design a dedicated "Edit Event" screen. When accessing this, fields will be pre-populated with existing data (Recognition rather than Recall).
* **[Violation 2.1 H3.2] Save Actions:** We will add a clear "Save" or "Update" button at the bottom of the editing screen to confirm changes.
* **[Violation 2.1 H4.1] Terminology:** The page title will dynamically change from "Plan an event" to "Edit Event" when in editing mode.
* **[Violation 2.1 H4.6] Chat Consistency:** We will ensure the Chat title matches the specific Event title.
* **[Violation 2.1 H4.8] Map Markers:** We will replace generic pins with specific icons representing the event type on the map for immediate recognition.
* **[Violation 2.1 H4.10] Calendar Grouping:** We will group user-created events under a single header "Organized by you!" rather than repeating the label for every entry.