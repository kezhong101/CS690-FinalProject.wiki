# Assigned Scenario:

### Morning

Ethan laces up his running shoes and sets out for his morning jog. Halfway through, he remembers he was supposed to beat histime fromlast week. “Was it 15 minutes or 17?”hewonders, realizing hedidn’twrite it down anywhere.

### Late Morning

At work, Ethan mentions his fitness goals to a colleague. “I’m doing a 30-day fitness challenge,” he says. “But it’s hard to stay motivated when I can’t see my progress.”
The colleague suggests using an app to track workouts, but Ethan shakes his head. “They’retoo complicated. I just need something simple to track whatI’vedone.”

### Lunch

During lunch, Ethan scrolls through a fitness blog and finds a new challenge: 100 push-ups ina week. “That sounds fun,” he thinks, but he wonders howhe’llkeep track of daily totals. “If I don’t log it somewhere, I’ll forget,” he mutters.

### Afternoon

After work, Ethan heads to the gym to do his strength training. While there, he chats with a friend about their shared goal to do a marathon next year. “We should track our training together,” the friend says. Ethan nods, thinking about how helpful it would be to see both of their progress in one place.

### Evening

Back home, Ethan glances at his notebook, which is filled with half-completed workout logs and scribbled goals. He flips through the pages, feeling frustrated by how disorganized it all is. “I need something better to stay on top of this,” he thinks.


# Business Requirement

Users like Ethan need a simple, intuitive fitness tracking solution that allows them to log workouts, track progress, and optionally collaborate with others without complexity fitness apps.

# Use Cases
* UC1: The user selects their name to identify themselves before recording any fitness activities.
  * [FR1: User Identification](https://github.com/kezhong101/CS690-FinalProject/issues/1#issue-3886884096)
  * [FR2: User-Associated Activities](https://github.com/kezhong101/CS690-FinalProject/issues/2#issue-3886911372)

* UC2: The user logs activities along with their associated attributes.
  * [FR3: Record jog start time and end time](https://github.com/kezhong101/CS690-FinalProject/issues/3#issue-3887038887)
  * [FR9: Log push-up counts multiple times per day](https://github.com/kezhong101/CS690-FinalProject/issues/9#issue-3887052333)
  * [FR5: Persistently store workout records](https://github.com/kezhong101/CS690-FinalProject/issues/5#issue-3887044254)

* UC3: The user views past workout records and compares performance data across different sessions or time periods.
  * [FR4: Calculate and display jog duration](https://github.com/kezhong101/CS690-FinalProject/issues/4#issue-3887042616)
  * [FR6: View and compare workout history by date](https://github.com/kezhong101/CS690-FinalProject/issues/6#issue-3887046153)
  * [FR10: Calculate and display daily push-up total](https://github.com/kezhong101/CS690-FinalProject/issues/10#issue-3887054625)

* UC4: The user tracks progress toward a defined fitness goal or challenge (e.g., completing 100 push-ups within a week).
  * [FR7: Create fitness goals or challenges](https://github.com/kezhong101/CS690-FinalProject/issues/7#issue-3887048109)
  * [FR8: Track and display goal progress](https://github.com/kezhong101/CS690-FinalProject/issues/8#issue-3887050229)

* UC5: Two or more users track and view their training progress together for a shared fitness goal.
  * [FR11: Join a shared fitness goal](https://github.com/kezhong101/CS690-FinalProject/issues/11#issue-3887056609)
  * [FR12: View individual progress for shared goals](https://github.com/kezhong101/CS690-FinalProject/issues/12#issue-3887058095)

# Non-functional requirements
 * [NFR1: Simple and intuitive console interaction](https://github.com/kezhong101/CS690-FinalProject/issues/13#issue-3903465106)
 * [NFR2: Maintainable and modular system design](https://github.com/kezhong101/CS690-FinalProject/issues/14#issue-3903467411)


# Constraints
  * The UI will be console-based.
  * You have to use dotnet latest version (10 currently).



# Prototype

A low-fidelity prototype created in Excalidraw illustrating:

Main menu

User name selection

Workout logging flow

<img width="1130" height="579" alt="Screenshot 2026-02-05 at 2 23 49 PM" src="https://github.com/user-attachments/assets/d212a796-f8ff-4997-8447-5d7f6f69bd99" />


# Prioritization

### Use Case Prioritization
High Priority: UC1, UC2
  * These are core functionalities required for basic system operation.

Medium Priority: UC3, UC4
  * Important for daily tracking but not system-critical.

Low Priority: UC5
  * Enhances collaboration but is not essential for initial functionality.

### Requirement Prioritization Rationale
Core features such as user identification, workout logging, and progress tracking are prioritized to ensure the system fulfills its main purpose. Shared tracking and advanced comparisons are lower priority since they add value but are not required for minimal system viability.

# Domain model
<img width="785" height="525" alt="Screenshot 2026-02-18 at 7 33 28 PM" src="https://github.com/user-attachments/assets/6d589566-91a7-4e85-a1e8-5ea032e6ccd5" />

# Activity diagrams

* UC1: The user selects their name to identify themselves before recording any fitness activities.
<img width="569" height="404" alt="Screenshot 2026-02-18 at 7 58 08 PM" src="https://github.com/user-attachments/assets/c377c8ba-9505-4d15-9b1d-2ada564fdadd" />

* UC2: The user logs activities along with their associated attributes.
<img width="688" height="1015" alt="Screenshot 2026-02-18 at 8 23 14 PM" src="https://github.com/user-attachments/assets/a14607cc-ae28-4925-b85d-ea64a2fdfeef" />

* UC3: The user views past workout records and compares performance data across different sessions or time periods.
<img width="615" height="559" alt="Screenshot 2026-02-18 at 8 31 51 PM" src="https://github.com/user-attachments/assets/2057222b-986b-4349-b304-d38fa764858f" />

* UC4: The user tracks progress toward a defined fitness goal or challenge (e.g., completing 100 push-ups within a week).
<img width="644" height="454" alt="Screenshot 2026-02-18 at 8 38 27 PM" src="https://github.com/user-attachments/assets/2f685618-0a90-4021-bacd-002820575d94" />

* UC5: Two or more users track and view their training progress together for a shared fitness goal.
<img width="651" height="420" alt="Screenshot 2026-02-18 at 8 47 50 PM" src="https://github.com/user-attachments/assets/a3dbfb6d-6f44-44f9-8f1d-14183ecb51a7" />

# Architecture
<img width="492" height="507" alt="Screenshot 2026-02-18 at 9 00 11 PM" src="https://github.com/user-attachments/assets/4f7c1fee-fa11-495e-aea3-3947a5b5797c" />

# User Interface
<img width="1444" height="964" alt="Screenshot 2026-02-20 at 7 39 12 PM" src="https://github.com/user-attachments/assets/844cc58d-faa3-4b63-b5c2-a9e8b30bf0f1" />
