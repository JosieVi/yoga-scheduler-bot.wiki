# Plank Tracker: Data Visualisation & State Management Demo

https://github.com/user-attachments/assets/c8e3476b-849f-4829-920e-a9d662fbe3af

## 1. Interactive Result Adjustment

* **Description**: The bot features a dynamic adjustment interface for logging plank duration.

* **Functionality**: Users can fine-tune their results using incremental buttons (+5s, +10s, -5s, -10s) before final submission. This ensures high data accuracy and a seamless UX without manual typing.

* <img width="420" height="184" alt="Adjust your result" src="https://github.com/user-attachments/assets/47070376-39d7-477e-91bb-2bf516fcac7e" />

## 2. Workout Confirmation

* **Description**: A clear confirmation state after a successful entry.

* **Functionality**: Once the "Confirm" button is pressed, the bot provides immediate feedback, confirming the workout has been saved to the database. It often includes motivational prompts or "jokes" to encourage consistency.

* <img width="337" height="200" alt="Plank completed" src="https://github.com/user-attachments/assets/d46fa4c6-6961-4012-ba1e-8886a19c38e9" />

## 3. Performance Statistics Summary

* **Description**: A detailed overview of the user's personal achievements.

* **Functionality**: The /progress command generates a summary that includes:
> **Total Attempts**: Total count of workouts logged.
> **Personal Best**: The maximum duration achieved.
> **Total Time**: Cumulative time spent in the plank position.
> **Average Duration**: A key metric for assessing stamina growth.

* <img width="325" height="343" alt="Plank Statistics" src="https://github.com/user-attachments/assets/0c2c6b7b-b987-45a3-8644-3ab99eea6afd" />

## 4. Detailed Attempt History

* **Description**: A chronological log of recent activities.

* **Functionality**: This view allows users to track their consistency by listing individual sessions with specific dates, times, and durations. It is essential for QA to verify data persistence and chronological sorting.

* <img width="274" height="238" alt="Attempt History" src="https://github.com/user-attachments/assets/69fb9294-6b90-4986-b8c8-5a022878267a" />

## 5. Progress Visualisation (Analytics)

* **Description**: An automatically generated line graph using the Matplotlib library.

* **Functionality**: The /graph command visualises performance trends over time. This analytical tool helps users identify "plateaus" and monitor their progress toward long-term fitness goals.

* <img width="479" height="323" alt="Plank progress" src="https://github.com/user-attachments/assets/6e94a1f6-bcd3-43a8-920b-8112e692fb7c" />

---

# Yoga Scheduler: Time-Zone Engine & Group Dynamics Demo

https://github.com/user-attachments/assets/934cac18-c5b0-4ece-a3ad-78f46c71d301

## 1. Session Initiation

* **Description**: The entry point for organizing a group yoga session.

* **Functionality**: Users can trigger the scheduling flow, where the bot displays the current status of the upcoming session. This view shows who is currently signed up and the minimum requirements for the session to be officially confirmed.

* <img width="383" height="226" alt="Planning a session" src="https://github.com/user-attachments/assets/1ee97931-8886-4ccd-a544-3fd8b0911837" />

## 2. Time Slot Selection

* **Description**: A localized time selection interface.

* **Functionality**: The bot offers predefined time slots for yoga.

* **Technical Note**: All times are stored in UTC in the backend, but the bot automatically converts and displays them in the user's local time zone (as defined in users_yoga.json). This eliminates manual calculation errors for international participants.

* <img width="267" height="225" alt="Choose yoga time" src="https://github.com/user-attachments/assets/a9d16227-199e-4123-8efd-85e07899ab56" />

## 3. Dynamic Session Confirmation

* **Description**: The "Success" state of the scheduling logic.

* **Functionality**: When the number of participants reaches the required threshold (Minimum Participants), the bot automatically updates the session status to Confirmed. It generates a final summary including the time, the list of attendees, and a motivational message.

* <img width="475" height="404" alt="Session confirmed" src="https://github.com/user-attachments/assets/59f1ebc1-f824-4614-8e6c-b38f8796a316" />

## 4. Pending/Cancelled State

* **Description**: The "Wait-and-See" logic for group formation.

* **Functionality**: If the minimum number of participants is not met, the bot keeps the session in a "I'm in" or "Not Going" state. This visual feedback helps the community see how many more people are needed to make the session happen, encouraging others to join.

* <img width="368" height="330" alt="Session not confirmed" src="https://github.com/user-attachments/assets/c823d9d6-d09c-4309-a180-5d91fb4f7478" />