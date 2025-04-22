[Tracker](https://github.com/d4thomas/CS690-FinalProject) is a simple console-based application designed to help you create a workout plan and track your progress throughout the week.

## Features
- Create a Custom Workout Plan

Select your preferred workout days, times of day, types of workouts, and fitness goals. Tracker will generate a plan based on your preferences.
- View Your Workout Schedule

Easily review your weekly workout schedule, including brief workout how-to's.
- Track Your Progress

Mark each workout session as `Complete` or `Missed` and enter session duration for completed workouts. Monitor your consistency and progress over the week.
- Automatic Saving

Your preferences, workout plan, and workout log are saved to local files so your data persists between sessions.
- User-Friendly Console Interface

Clear, menu-driven navigation designed for simplicity and ease of use in the terminal.

## Running Tracker
Follow the steps outlined in the [Deployment Documentation](https://github.com/d4thomas/CS690-FinalProject/wiki/Deployment-Documentation) to run the application.

## Usage
Upon running, the application will present you with several menu options:

<img width="198" alt="Main Menu" src="https://github.com/user-attachments/assets/631cfa8f-ad9d-493a-9d31-75682d9ef47d" />

### 1. Create Workout Plan
If this is the first time running the application, you will need to create a workout plan. You will be prompted to enter:

- The days you are available to work out. Pressing enter will input all available input options. Enter one option at a time and press enter after each (e.g., `Mon` enter `Tue` enter `done` enter).
<img width="395" alt="Days Available" src="https://github.com/user-attachments/assets/b4df9850-3e91-4858-a1c0-d5df8d96bf3b" />

>  **Input Options:** Mon, Tue, Weds, Thur, Fri, Sat, Sun

- The time of day you are available to workout. Pressing enter will input all available input options.
<img width="419" alt="Times Available" src="https://github.com/user-attachments/assets/6c482b6a-5c30-450a-a4b8-3e52446a0bd1" />

>  **Input Options:** Morning, Evening

- The workout types you would like to be included in the workout plan. Pressing enter will input all available input options.
<img width="402" alt="Workout Types" src="https://github.com/user-attachments/assets/735139d0-bccd-422a-ba14-1179f94f339a" />

>  **Input Options:** Strength, Cardio, Flexibility, Recovery

- Your workout goal. Pressing enter will input the default value (General).
<img width="321" alt="Workout Goal" src="https://github.com/user-attachments/assets/f869f3ff-8026-4f60-8419-0b8879e0f1ef" />

>  **Input Options:** General, Strength, Weightloss

    * General provides a random selection of workouts across all workout types you selected
    * Strength provides a random selection of weightlifting workouts
    * Weightloss provides a random selection of cardio workouts

>  **Note:** You must have to correct workout types from the previous selection in order to create a workout plan.

After you have entered your workout preferences, the application will display the saved user preferences and create a workout plan.

<img width="395" alt="Saved Preferences" src="https://github.com/user-attachments/assets/f320818e-7252-4b2e-a693-f4be2ca4327e" />

### 2. View Workout Schedule
After a workout plan has been created, the schedule can be viewed here.

<img width="566" alt="Workout Schedule" src="https://github.com/user-attachments/assets/a0be95b2-bf07-409f-9126-ad8b9f3474a4" />

### 3. Track Workouts
Workout sessions can be marked as completed or missed under this menu option. After pressing 3, the application will show current progress.

<img width="328" alt="Progress" src="https://github.com/user-attachments/assets/9d9e8ce2-ecd6-47b8-a2ea-7789aeca8839" />

After pressing return, the application will display the list of workouts for the week along with overall progress.

<img width="648" alt="Update?" src="https://github.com/user-attachments/assets/ba4f854e-acf2-4ac1-937b-589313b89635" />

- Press `y` to update the status of a workout
- Press `n` or enter to go back to the main menu

If you choose to update a workout, you will be prompted to enter the Session ID:

<img width="329" alt="Choose Session ID" src="https://github.com/user-attachments/assets/b414000d-5889-4765-b2e8-9f6eb5ba1de0" />

Enter the Session ID and type `Complete` to mark the workout as complete or `Missed` to mark the workout as missed. If the session is marked Complete, you will be prompted to input the duration of the workout session.

<img width="622" alt="Enter Duration" src="https://github.com/user-attachments/assets/feb0a1af-4f16-4d07-bb6f-625685d634e4" />

Enter the duration of the workout (in minutes) and press enter. The application will then update the workout session, show you the current progress, and ask if you would like to update another session.

<img width="798" alt="Update?" src="https://github.com/user-attachments/assets/22ca85e2-1a5b-45ae-9d2d-1360629b5a9a" />

Press `n` or enter to return to the main menu.

### 4. Delete Workout Plan
This menu option will delete the workout plan file that was exported when creating a workout plan.

<img width="256" alt="Delete Workout Plan" src="https://github.com/user-attachments/assets/1c1cfce4-66c7-4db9-8104-8ac3209a28b0" />

### 5. Delete Workout Log
This menu option will delete the workout log file that was exported when creating a workout plan.

<img width="241" alt="Delete Workout Log" src="https://github.com/user-attachments/assets/c95be0d8-cebe-4980-9007-b9fb07d78eec" />

### 6. Exit
This menu option will exit the application.