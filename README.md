# Study App - Live Coding Spec

Overview
A simple subject-based study app with a context-aware AI chatbot that knows what the student is currently viewing.
Pages & Layout
```
+------------------+--------------------------------+
|                  |                                |
|   Left Nav       |        Main Content            |
|                  |                                |
|   > Math         |   [Topic Card] [Topic Card]    |
|   > Science      |   [Topic Card]                 |
|   > History      |                                |
|                  |                                |
+------------------+--------------------------------+
                                    [💬 Chatbot FAB]
```

Feature list (in build order)
1. App shell

* Left nav with 3 subjects
* Active subject highlighted
* Content area on the right

2. Subject → topic cards

* Clicking a subject loads its topic cards in the main area
* Each card shows just the topic title
* Clicking a card marks it as "selected" (highlighted border)

3. Floating chatbot

* Fixed bottom-right button (💬)
* Clicking opens a chat panel above it
* Has a message input + send button

4. Context wiring (the key part)

* Bot knows current subject at all times
* Bot knows selected topic if one is clicked
* Changing subject resets selected topic

Seed data
Take from any LLM.
Edge cases to handle

* No topic selected → bot still works, just with subject context
* Switching subject → clears selected topic + adds a system note in chat
* Send button disabled while awaiting API response

Stretch goals

* "Currently viewing: Math > Algebra" shown inside the chat header
* Persist login state in memory so refresh doesn't log out mid-demo

