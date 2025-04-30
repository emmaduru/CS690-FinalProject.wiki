### Scenario
_A Day in the Life of Lisa_

Morning

Lisa starts her day with a cup of tea, scrolling through her phone. She remembers that she wants to stay hydrated, so she drinks a glass of water before heading out. It's a small start, but she’s trying to build healthier habits this year—drinking enough water, walking more, and sleeping earlier.
As she walks to work, she glances at her fitness tracker and sees she’s already clocked 1,200 steps. She wonders if she’ll hit her 10,000-step goal today but doesn’t think much about it.

Mid-Morning

At her desk, Lisa finds a sticky note that says:
* “Drink 8 glasses of water.”
* “Walk 10,000 steps.”
* “Sleep 7 hours.”
She laughs at herself. “I wrote this weeks ago and haven’t even been tracking it.” She takes a sip from her water bottle, thinking about how she’s doing so far. Maybe she should check her fitness app later to see her steps, but tracking all of this feels like a hassle.
A coworker passes by and mentions an article about healthy habits, which sparks a short conversation. Lisa shares that she’s trying to be consistent but finds it hard to remember everything.

Lunch

Lisa has lunch with her coworker Sarah, who talks about her workout routine. Sarah uses a habit-tracking app to record her gym sessions and sleep. “It’s not perfect, but it keeps me accountable,” Sarah says. Lisa nods, thinking about how she could use something like that for her water intake or step count. But she doesn’t want something complicated.
After lunch, Lisa heads back to work. On her way, she passes by a water fountain but forgets to refill her bottle. She makes a mental note to drink more in the afternoon.

Afternoon

Lisa has back-to-back meetings and barely drinks any water. She’s feeling tired, but she’s too focused on work to track anything. Around 4 PM, she glances at her fitness tracker again and realizes she’s still far from her step goal. “Another day off track,” she thinks.
One of her coworkers mentions a new productivity tool during a meeting. Lisa wonders if there’s a way to keep track of her habits in a more straightforward way—something that doesn’t distract her or require too much effort.

Evening

Lisa gets home late, feeling too tired to reflect on her day. She remembers drinking water in the morning and taking some steps at lunch, but she’s lost track of everything else. “I’ll figure it out tomorrow,” she mutters before heading to bed.

### Business Requirements
We create a software to help a user build and track healthy habits

### Use Cases
1.  **UC1**: Set healthy habit goals
    * Functional Requirements for UC1
      * [FR1: User shall choose use cases from a list of options](https://github.com/emmaduru/CS690-FinalProject/issues/1)
      * [UC1-FR2: The user shall enter information about her goals](https://github.com/emmaduru/CS690-FinalProject/issues/2)
      * [UC1-FR3: The system shall store goals in a persistent way](https://github.com/emmaduru/CS690-FinalProject/issues/3)
    * Non-Functional Requirements for UC1
      * [NFR1: The user interface shall show only the choices to set goals, input habit or get report of habits](https://github.com/emmaduru/CS690-FinalProject/issues/9)
      * [UC1-NFR2: The user shall only be able to set goals for the number of glasses of water, hours of sleep and number of steps](https://github.com/emmaduru/CS690-FinalProject/issues/10)
      * [UC1-NFR3: The user shall see a table showing the list of the goals after they are set](https://github.com/emmaduru/CS690-FinalProject/issues/11)
      * [UC1-NFR4: The user shall only be able to input numbers for the goals](https://github.com/emmaduru/CS690-FinalProject/issues/12)

2. **UC2**: Input healthy habits throughout the day
    * Functional Requirements for UC2
      * [FR1: User shall choose use cases from a list of options](https://github.com/emmaduru/CS690-FinalProject/issues/1)
      * [UC2-FR2: The user shall choose what habit she wants to update such as glasses of water, number of steps, or hours of sleep](https://github.com/emmaduru/CS690-FinalProject/issues/4)
      * [UC2-FR4: The system shall update information about the habits in a persistent way](https://github.com/emmaduru/CS690-FinalProject/issues/7)
    * Non-Functional Requirements for UC2
      * [NFR1: The user interface shall show only the choices to set goals, input habit or get report of habits](https://github.com/emmaduru/CS690-FinalProject/issues/9)
      * [UC2-NFR2: The user interface shall only show choices of glasses of water, hours of sleep and number of steps](https://github.com/emmaduru/CS690-FinalProject/issues/13)
      * [UC2-NFR3: The user shall only be able to add or subtract from the habits](https://github.com/emmaduru/CS690-FinalProject/issues/14)

3. **UC3**: Show list of completed and uncompleted healthy habits for the day
    * Functional Requirements for UC3
      * [FR1: User shall choose use cases from a list of options](https://github.com/emmaduru/CS690-FinalProject/issues/1)
      * [UC3-FR3: The system shall produce a table containing the habit, amount done and the completion status](https://github.com/emmaduru/CS690-FinalProject/issues/8)
    * Non-Functional Requirements for UC3
      * [NFR1: The user interface shall show only the choices to set goals, input habit or get report of habits](https://github.com/emmaduru/CS690-FinalProject/issues/9)
      * [UC3-NFR2: The table should clearly show each habit, amount done, and the completion status.](https://github.com/emmaduru/CS690-FinalProject/issues/15)
      * [UC3-NFR3: The text for the completed habits should be green and the text for the uncompleted habits should be red.](https://github.com/emmaduru/CS690-FinalProject/issues/16)

### Constraints
* The project should use .NET 8.0.
* The project should produce a console project as the user interface.


   



