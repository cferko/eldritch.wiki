# Assessment Philosophy

We wish to adhere to the principles of gamification in designing tasks and choosing how they are assessed, with the goal of [flow](https://en.wikipedia.org/wiki/Flow_(psychology)), "the mental state of operation in which a person performing an activity is fully immersed in a feeling of energized focus, full involvement, and enjoyment in the process of the activity." According to Csikszentmihályi, the originator of the term, three conditions must be met to achieve a flow state:

1. One must be involved in an activity with a clear set of goals and progress. This adds direction and structure to the task.
2. The task at hand must have clear and immediate feedback. This helps the person negotiate any changing demands and allows them to adjust their performance to maintain the flow state.
3. One must have a good balance between the perceived challenges of the task at hand and their own perceived skills. One must have confidence in one's ability to complete the task at hand.

We aim to meet criteria (1)-(3) using the principles of gamification, which leverage natural motivators such as socializing; learning mastery of new skills; competition, achievement, and status; and autonomy in deciding how a job is done. In particular, gamification advocates the use of rewards like points, achievement badges and levels, the filling of progress bars, virtual currency, etc., in providing feedback (2) and delineating progress (1).

## Categories of Tasks

During the course of the "live" segment of Eldritch, students should (hopefully!) transition fluidly between different kinds of states. Sometimes students will be passively acquiring information, and at other times they will be actively applying it to problems; sometimes they will be working individually on their computers, and at other times they will be collaborating face-to-face; at times they will be working on non-technical, story-related tasks, and at other times they will be thinking quantitatively.

We wish to structure each of these different "states" of game participation around a task which makes the goal of that state clear and gives appropriate feedback and progress. To this end, we have classified the tasks in Eldritch into several different, defined types.

* __Exercises.__ These are optional tasks embedded in students' notebooks which are not assessed; they are, in effect, suggested exercises to help improve students' understanding. The goal of exercises is to make information acquisition more active. (Note: due to the dull connotation of the word "exercise," this term is not used in student-facing material; both exercises and encounters are referred to as "challenges.")
* __Encounters.__ These are assessed programming tasks, in which the students complete an activity and receive in-game rewards based on their work. Whereas exercises often ask "what-if" and "thinking questions," all encounters involve the production of concrete output. Students' solutions to encounters are scored by computer and they receive in-game rewards based on the results.
* __Parleys.__ These are role-playing tasks in which students have an in-game conversation with a game master, acting as their characters. Some such encounters are technical (a game master asks House Cadon to justify their choice between competing designs, asking them which analysis results support their decision and contemplating the in-game consequences), some are diplomatic (House Larenthil and House Oraite argue about which of them will transport Eldershards from a mine to the capitol), and some are philosophical (a game masters asks students in House Kjaldar whether it is moral to watch all citizens of the city with their magical sensors, even though most are innocent).
* __Ultimatums.__ These are non-technical tasks in which the characters make a choice that affects the game world. For example, students in House Ghammara will choose whether to offer sanctuary in one of their enclaves to a despised criminal; doing so increases their in-game wealth and hence influence, but draws the ire of other houses.
* __Brainstorms.__ These are lateral thinking exercises that create short bursts of intense collaboration and idea generation. Typically, students are asked to list as many examples of something as possible within a short time frame. For example, House Micaeli is asked to list as many characteristics of sound as they can think of (pitch, volume, duration, rate of change of pitch, presence of multiple pitches, consonance or dissonance between these pitches...). These brainstorms usually inform a later programming encounter (in this case, writing code to extract those characteristics from sound data).

## Encounters

Although all encounters are assessed programming tasks, some are aimed at individual students and some at groups.

__Individual programming encounters.__ These are exercises which are embedded in students' personal Jupyter notebooks. Here is an example from the human tutorial:

> Challenge. In the cell below, define a function called translated_greeting which takes in a person as an input. If the person's race is "Kalashi", then the function should return "Adar kolesq.", which is a common greeting in the Kal language. If the person's race is not "Kalashi", the function should return "Hello."

Although students may collaborate and discuss these challenges, every student should submit a solution separately. The game system recognizes an attempted solution which the student defines a variable with a specific name -- in this case, it is the function `translated_greeting`. Feedback is provided when the student next executes the `%checkpoint` magic, at which point the notebook calls a scoring routine which checks that their function has the correct behavior. If so, the checkpoint outputs a success message and awards *influence*, in-game points measuring progress, to the student's house. If desired, the game masters can project a public leader board which displays a bar chart of each house's total influence in real time.

__Group programming encounters.__ We wish to avoid fragmenting groups by allowing students to work on individual encounters indefinitely without collaboration. To this end, group programming encounters allow only a single submission from each house. These are typically longer exercises with multiple parts, so that students can work individually on sections and then combine their results on a single machine.

To submit a group programming exercise, one student defines the variable with the name corresponding to the task and attempts to submit using `%checkpoint`. The notebook will remind the student that this is a group example and verify that he wishes to submit; afterwards, each of the other group members must run `%checkpoint`, at which point their notebooks will prompt them to approve the group submission. Only when all group members have approved a submission will it be scored and the results reported.

## Parleys

__Parleys.__ These tasks, though sometimes not directly programming related, reinforce the direction and structure of the other tasks as required by condition (1) for flow. These encounters involve a game master having an in-character discussion with one or more groups of students. For example, here are the game master instructions for one encounter between Houses 

> TODO

Some parleys involve more philosophical questions, which are meant to deepen students' connection with the game world. Here are the game master instructions for a discussion-focused encounter:

> Several minutes after House Sayrn reaches the notebook revealing that their sentiment analysis can be used to recreate intelligent forgelings, approach the group and introduce yourself as a member of House Phaelanmyr. "I was never here," you say, "and though you may not believe me, this secret of yours is safe with me. But I am curious. Do you really think it's right? To play god, and all that -- to bring more intelligent machines into the world, whether they want it or not? No forgeling chose to be created." Ask follow-up questions to prompt further if they take a stance.

The purpose of this encounter is to probe the students' thoughts on the ethics of artificial intelligence. In this game world, creation of intelligent constructs has been forbidden after the production of forgelings, which were conscripted to fight a war between nations, was deemed tantamount to slavery. After having this discussion with students, the game master will complete a short rubric which judges their engagement in the conversation along several axes (number of students who participated, knowledge of game world events, strength of argument, etc.).

## Quests and Multiplicity

Individual tasks of the types discussed above are grouped into related sequences, known as quests. A key mechanic of Eldritch is that more quests become available over time, and students must make increasingly difficult decisions about how to delegate work and which tasks are most urgent.

When the live segment of Eldritch begins, each house starts with a a single progression of tasks to focus on, their main quest. At some point within the first hour of the simulation, the house receives the option to pursue a secondary set of tasks, called a side quest. They may choose to divert their attention from the main quest to focus on this side quest, to divide their efforts so that some students work on each of the two quests, or to ignore the side quest entirely; each decision has plot consequences. 

Around the halfway point, the game masters trigger an event called the *conclave*, in which students pause their work to cast votes for an election in the game world. The winning candidate then makes a brief announcement, creating a short bonus quest that any and all houses can attempt. Influence will be awarded based on the number of houses that complete this new quest and on the quality of their submissions; as above, each group may choose to ignore this if they are saturated.

Finally, students will be periodically interrupted from their longer quests with short story-related tasks, such as ultimatums and decisions, that lie outside a structured quest. All in all, the students will need to divide their time between their main quest, side quest, bonus quest, and any role-playing tasks, with time management becoming more challenging as the game progresses.