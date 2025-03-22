Welcome to the CS690-FinalProject wiki!

# Scenario

## A Day in the Life of Jake

### Morning
Jake wakes up feeling motivated. He’s been meaning to get back into a workout routine but hasn’t been consistent. Today’s the day to restart!

After breakfast, he grabs a pen and paper to sketch out a weekly plan. “Maybe cardio on Mondays, strength training on Wednesdays, and yoga on Fridays?” he mutters, scribbling down ideas. But the paper quickly becomes cluttered, and he leaves it on the counter, half-finished.

### Late Morning
At work, Jake’s coworker Chris talks about their new gym plan. “I stick to a schedule, but I always mix up the exercises,” Chris explains. “It keeps me from getting bored.”

Jake nods, wondering how he could do the same. He thinks about looking up workout ideas online but doesn’t have time.

### Lunch
Over lunch, Jake scrolls through a fitness blog and jots down a few ideas for new exercises. His notes include things like “push-ups, squats, planks,” but there’s no structure.

He feels overwhelmed by the number of workouts to choose from and quickly loses interest. “I just need something simple to follow,” he thinks.

### Afternoon
Jake heads to the gym after work, determined to try his new plan. When he gets there, he realizes he didn’t bring the notes he wrote this morning. “What was I going to do today?” he mutters, frustrated.

He ends up doing the same old exercises he always does, feeling like he’s making no progress.

### Evening
Back home, Jake sits on the couch, scrolling through social media. He sees a post from a friend who’s tracking their fitness journey. “They make it look so easy,” he sighs.

He glances at his half-finished workout plan on the counter. “If only there were a way to organize this without all the guesswork,” he thinks. But the thought drifts away as he gets up to make dinner.

# Business Requirements

Create software that helps increase workout consistency using a generated workout plan.

# Use Cases
- UC1: Create workout plans
    - [**FR1:** The user shall enter availability](https://github.com/d4thomas/CS690-FinalProject/issues/1)
    - [**FR2:** The user shall choose workout goals](https://github.com/d4thomas/CS690-FinalProject/issues/2)
    - [**FR3:** The user shall select workout types](https://github.com/d4thomas/CS690-FinalProject/issues/3)
    - [**FR4:** The system shall generate a weekly workout plan](https://github.com/d4thomas/CS690-FinalProject/issues/4)
    - [**FR5:** The user can edit the workout plan](https://github.com/d4thomas/CS690-FinalProject/issues/5)
    - [**NFR1:** The system shall be easy to use and guide the user step-by-step](https://github.com/d4thomas/CS690-FinalProject/issues/6)
    - [**NFR2:** Users should be able to generate a workout plan within 5 minutes of first use](https://github.com/d4thomas/CS690-FinalProject/issues/7)

- UC2: Provide workout schedules
    - [**FR1:** The system shall display the scheduled workouts](https://github.com/d4thomas/CS690-FinalProject/issues/8)
    - [**FR2:** The system shall send detailed reminders before scheduled workouts](https://github.com/d4thomas/CS690-FinalProject/issues/9)
    - [**FR3:** The user shall mark workouts as completed or missed/rescheduled](https://github.com/d4thomas/CS690-FinalProject/issues/10)
    - [**FR4:** The system shall update the workout plan if a workout is missed/rescheduled](https://github.com/d4thomas/CS690-FinalProject/issues/11)
    - [**NFR1:** The system shall require minimal user interaction to keep the schedule up to date](https://github.com/d4thomas/CS690-FinalProject/issues/12)
    - [**NFR2:** The reminders shall be clear and detailed](https://github.com/d4thomas/CS690-FinalProject/issues/13)
    - [**NFR3:** The workout schedules shall be easily exported/saved](https://github.com/d4thomas/CS690-FinalProject/issues/14)

- UC3: Provide workout library
    - [**FR1:** The user can browse exercises by category](https://github.com/d4thomas/CS690-FinalProject/issues/15)
    - [**FR2:** The user can view how-to guides](https://github.com/d4thomas/CS690-FinalProject/issues/16)
    - [**FR3:** The system shall suggest alternatives to avoid repetition/boredom](https://github.com/d4thomas/CS690-FinalProject/issues/17)
    - [**FR4:** The user can add exercises from workout library to workout plan](https://github.com/d4thomas/CS690-FinalProject/issues/18)
    - [**NFR1:** The exercise library shall be searchable and organized in a beginner-friendly way](https://github.com/d4thomas/CS690-FinalProject/issues/19)
    - [**NFR2:** The guides shall be simple and quick to follow](https://github.com/d4thomas/CS690-FinalProject/issues/20)

- UC4: Track workouts
    - [**FR1:** The system shall log completed workouts](https://github.com/d4thomas/CS690-FinalProject/issues/21)
    - [**FR2:** The user can input performance data](https://github.com/d4thomas/CS690-FinalProject/issues/22)
    - [**FR3:** The system shall display progress](https://github.com/d4thomas/CS690-FinalProject/issues/23)
    - [**FR4:** The system shall provide feedback based on consistency](https://github.com/d4thomas/CS690-FinalProject/issues/24)
    - [**NFR1:** The system shall allow quick logging with minimal data entry](https://github.com/d4thomas/CS690-FinalProject/issues/25)
    - [**NFR2:** The system shall visually show progress in a clear way](https://github.com/d4thomas/CS690-FinalProject/issues/26)
    - [**NFR3:** The system shall store workout data in a secure way](https://github.com/d4thomas/CS690-FinalProject/issues/27)
    - [**NFR4:** The system shall be designed to support future expansion for data tracking](https://github.com/d4thomas/CS690-FinalProject/issues/28)

# Constraints

Console Project using .NET version 8