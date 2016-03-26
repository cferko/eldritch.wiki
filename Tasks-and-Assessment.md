# Assessment Philosophy

We wish to adhere to the principles of gamification in designing tasks and choosing how they are assessed, with the goal of [flow](https://en.wikipedia.org/wiki/Flow_(psychology)), "the mental state of operation in which a person performing an activity is fully immersed in a feeling of energized focus, full involvement, and enjoyment in the process of the activity." According to Csikszentmihályi, the originator of the term, three conditions must be met to achieve a flow state:

1. One must be involved in an activity with a clear set of goals and progress. This adds direction and structure to the task.
2. The task at hand must have clear and immediate feedback. This helps the person negotiate any changing demands and allows them to adjust their performance to maintain the flow state.
3. One must have a good balance between the perceived challenges of the task at hand and their own perceived skills. One must have confidence in one's ability to complete the task at hand.

We aim to meet criteria (1)-(3) using the principles of gamification, which leverage natural motivators such as socializing; learning mastery of new skills; competition, achievement, and status; and autonomy in deciding how a job is done. In particular, gamification advocates the use of rewards like points, achievement badges and levels, the filling of progress bars, virtual currency, etc., in providing feedback (2) and delineating progress (1).

## Assessed and Non-Assessed Time

During the course of the "live" segment of Eldritch, students should (hopefully!) transition fluidly between several states:

* Passive attention. This is the state of reading exposition in one of the Jupyter notebooks or listening as the game masters make plot-related announcements.
* Individual problem-solving. In this state, the student is thinking individually about how to complete one of the formal tasks or writing code in his personal Jupyter notebook.
* Collaboration. This is the state of working with other students or game masters, either to combine their ideas and solve a larger problem, to discuss a decision point which has been posed to them, to negotiate in an inter-house conflict, or to explain or justify the results of one of their analyses.

In observance of criterion (2) for flow, we wish to provide clear feedback and sense of progress in each of these three phases.

## Encounters

Assessed tasks are referred to as "encounters" in the game text.

__Individual programming encounters.__ These are exercises which are embedded in students' individual Jupyter notebooks. Here is an example from the human tutorial:

> Challenge. In the cell below, define a function called translated_greeting which takes in a person as an input. If the person's race is "Kalashi", then the function should return "Adar kolesq.", which is a common greeting in the Kal language. If the person's race is not "Kalashi", the function should return "Hello."

> def translated_greeting(person):
>     # Your eldritch speech goes here.

Although students may collaborate and discuss their solutions to these challenges, every student should submit an attempt separately. The game system recognizes an attempted solution which the student defines a variable with a specific name -- in this case, it is the function `translated_greeting`. Feedback is provided when the student next executes the `%checkpoint` magic, at which point the notebook calls a scoring routine which checks that their function has the correct behavior. If so, the checkpoint outputs a success message and awards *influence*, in-game points measuring progress, to the student's house. If desired, the game masters can project a public leaderboard which displays a bar chart of each house's total influence in real time.

__Group programming encounters.__ We wish to avoid fragmenting groups by allowing students to work on individual encounters indefinitely without collaboration. To this end, some __group__ programming encounters allow only a single submission from each house. These are typically longer exercises with multiple subparts, so that students can work individually on sections and then combine their results on a single machine.

To submit a group programming exercise, one student defines the variable with the name corresponding to the task and attempts to submit using `%checkpoint`. The notebook will remind the student that this is a group example and verify that he wishes to submit; afterwards, each of the other group members must run `%checkpoint`, at which point their notebooks will prompt them to approve the group submission. Only when all group members have approved a submission will it be scored and the results reported.

__Role-playing encounters.__ 