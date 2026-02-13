Welcome to the CS690-MoodTrackerProject wiki!

### Assigned Scenario
**A Day in the Life of Zoe**

_**Morning**_

Zoe wakes up feeling a bit off. She can’t quite pinpoint why, but the gloomy weather outside doesn’t help. As she gets ready for work, she wonders, “Have I been feeling this way a lot lately, or is it just today?”
She makes a mental note to reflect on it later but quickly forgets as she rushes out the door.

_**Late Morning**_

At work, Zoe finds herself snapping at a colleague over a minor issue. She immediately regrets it, realizing she’s been more irritable lately. “Maybe I’m just stressed,” she thinks. But how can she be sure? She wishes she had a way to keep track of her mood patterns over time.

_**Lunch**_

Over lunch, Zoe scrolls through social media and stumbles upon a post about mental health. The post mentions the benefits of journaling to track emotions and identify triggers. Zoe likes the idea but doesn’t feel like carrying around a notebook.
She jots down a quick note on her phone: “Track moods?” but quickly gets distracted by another notification.

_**Afternoon**_

While walking home, Zoe remembers a conversation with a friend who uses an app to log their daily emotions. “It helps me spot patterns,” the friend had said. Zoe thinks about downloading an app but feels overwhelmed by the endless options. “I just need something simple,” she mutters.

_**Evening**_

At home, Zoe reflects on her day. She wonders if her irritability earlier was due to poor sleep or if it’s been building up over time. She starts to write it down in her notebook but gets stuck on what to say. “How do I even begin tracking this?” she wonders.
She closes the notebook, thinking, “There has to be a better way to track how I feel without overcomplicating things.”

### Business Requirement
We create a software that helps detect patterns in a person's mood based on real data of the person.

### Use Cases
* UC1: Collect mood data
    * [FR1: A person shall log-in](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/1)
    * [FR2: A person shall enter their mood each day](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/2)
    * [FR3: System shall store mood data in a persistent way](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/3)
    * [FR4: A person shall log out](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/4)

* UC2: Report on mood person data
    * [FR9: System will report number of days per mood](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/9)
    * [FR10: System will display mood trend data](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/10)
    * [FR11: System will count up number of days per mood](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/11)

* UC3: Collect possible trigger data
    * [FR5: A person shall enter weather data](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/5)
    * [FR6: A person shall enter their sleep data](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/6)
    * [FR7: A person shall enter their stress level for the day](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/7)
    * [FR8: A person shall enter daily interaction data for the day](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/8)
    * [FR17: System to store person's trigger data in a persistent way](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/17)

* UC4: Report on trigger person data
    * [FR13: System will add up trigger data per mood](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/13)
    * [FR14: System will report out trigger data](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/14)

* UC5: Notify for mood, trigger, and suggested action
    * [FR15: System to notify person if mood not excellent and report possible trigger](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/15)
    * [FR16: System to notify person on possible action to take to improve mood](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/16)

* Non-Functional Requirement
    * [NFR: Usability - Simple to use](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/18)  - System should be easy to use, so person will not be overwhelmed and can easily enter data quickly. Will have selection boxes, so enter data is less cumbersome. The data will be logically listed and simple jargon/no confusing or overly complicated wording.

### Constraints
* The UI will be console-based.
* Dotnet latest version used (10).

### Prototype
* [Prototype](https://github.com/s-godbo/CS690-MoodTrackerProject/wiki/Prototype)

### Prioritization

**High Priorities:** These items are considered **high priority** because they are needed to show mood trend data associated with a person, which is the main business requirement.
* UC1: Collect mood data
* [FR1: A person shall log-in](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/1)
* [FR2: A person shall enter their mood each day](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/2)
* [FR3: System shall store mood data in a persistent way](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/3)
* UC2: Report on mood person data
* [FR10: System will display mood trend data](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/10)
* [FR11: System will count up number of days per mood](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/11)
* [NFR: Usability - Simple to use](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/18)

**Medium Priorities:** These items are considered **medium priority** because they are needed to show trigger data associated with a person, which may help in identifying the person's mood. Also, reporting the number of days per mood and logging out are nice to have, but shouldn't have a large effect on the overall business requirement.
* [FR4: A person shall log out](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/4)
* [FR9: System will report number of days per mood](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/9)
* UC3: Collect possible trigger data
* [FR5: A person shall enter weather data](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/5)
* [FR6: A person shall enter their sleep data](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/6)
* [FR7: A person shall enter their stress level for the day](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/7)
* [FR8: A person shall enter daily interaction data for the day](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/8)
* [FR17: System to store person's trigger data in a persistent way](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/17)
* UC4: Report on trigger person data
* [FR13: System will add up trigger data per mood](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/13)
* [FR14: System will report out trigger data](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/14)

**Low Priorities:** These items are considered **low priority** because they are not specifically noted in the business requirement, but they help to clearly identify and wrap the mood and trigger patterns together.
* UC5: Notify for mood, trigger, and suggested action
* [FR15: System to notify person if mood not excellent and report possible trigger](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/15)
* [FR16: System to notify person on possible action to take to improve mood](https://github.com/s-godbo/CS690-MoodTrackerProject/issues/16)
