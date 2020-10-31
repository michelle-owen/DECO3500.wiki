# Prototype
In response to the significant issues revealed by a user's interaction with the medium-fidelity prototype, the next iteration was created using Unity was well as a website (on which each player has their own page). This website was a close representation of what the final product would look like; however, it only displays the questions and answers - the remaining functionality was implemented using Unity to avoid the need to implement networking between devices (as I have no experience with this) while still maintaining approximately the same experience. This allowed the experience to more closely resemble interactions with the final product and thus would allow the findings from a group testing session to be more focussed on specific issues with the interaction rather than on issues with the process of using the prototype.

## Unity Program
|![start](https://github.com/michelle-owen/DECO3500/blob/master/Resources/Lorraine/hf/hf%20start.png)|![question](https://github.com/michelle-owen/DECO3500/blob/master/Resources/Lorraine/hf/hf%20question.png)|![answer](https://github.com/michelle-owen/DECO3500/blob/master/Resources/Lorraine/hf/hf%20answer.png)|
|---|---|---|
|Start Screen|Question Screen|Answer Screen|
|![correct](https://github.com/michelle-owen/DECO3500/blob/master/Resources/Lorraine/hf/hf%20correct.png)|![incorrect](https://github.com/michelle-owen/DECO3500/blob/master/Resources/Lorraine/hf/hf%20timesup.png)|![end](https://github.com/michelle-owen/DECO3500/blob/master/Resources/Lorraine/hf/hf%20finished.png)|
|Screen when answer is correct|Screen when 30 seconds have elapsed and team has not answered correctly|End Screen|

## Website (hosted on GitHub Pages)
|![home](https://github.com/michelle-owen/DECO3500/blob/master/Resources/Lorraine/hf/hf%20site%201.png)|![site question](https://github.com/michelle-owen/DECO3500/blob/master/Resources/Lorraine/hf/hf%20site%2021.png)|![site answer](https://github.com/michelle-owen/DECO3500/blob/master/Resources/Lorraine/hf/hf%20site%2031.png)|
|---|---|---|
|Home Screen (player select)|Question|Answer|

## Core Interaction
1. Users open the [website](https://lor-rani.github.io/)
2. Users choose which player to be
3. Users press 'START' on the Unity application and the button on the site that corresponds to their chosen player number
4. Users communicate what they are able to see and work collaboratively to construct the question
5. Then, all users press the 'Next' button on the site to view the answers
6. Each user must choose one of their two options - when this has been done, users press the letter on the keyboard (of the computer on which the Unity aspect of the prototype is running) that matches their choice.
7. If the answer is incorrect, they must continue discussing and try again (i.e. repeat step 6)
8. When the solution is correct (as indicated on the Unity screen, users then press the 'Next Question' button on the website
9. Steps 4 - 8 are repeated until all questions have been answered, at which point the 'end' screen will be visible.

# Evaluations
Two testing sessions were conducted using the prototype - one in-person and one in which participants were distributed. The core interaction flows and experiences of the testing sessions were compared.

# Testing Session 1: Collocated
This testing session was impromptu and was therefore conducted without the use of the Unity aspect of the prototype. However, since the aim was to test the design's effectiveness at facilitating communication and collaboration among users (and thus the focus was on the discussions rather than how the prototype worked), the functionality provided by this aspect could be simulated (Wizard of Oz) without affecting the evaluation.

Participants of this evaluation were four STEM students (two IT undergraduates, two engineering students). These students were not in an academic/university setting.

## Testing Objectives
- Test the core interaction flow of the application and determine if requiring users to construct the question (as well as the answer, as in previous prototypes) is effective at facilitating collaboration and communication between users.
- The non-academic setting was one of the main motivators for the testing session - when students are instructed to do a task in a group during a university class, they are often conscious of the purposes of the task, which may influence the way in which they interact. Due to this, I aimed to determine whether the outcomes of the application (developing skills in communication and collaboration) were achieved even when the students were not paying attention to the purpose of the activity.

## Evaluation Method
Participants were given a brief introduction of how the application worked. Then, they were each allocated player numbers, asked to open the website and then select their number. Following this, participants endeavored to complete the quiz; as the main functionality was not accessible to the evaluation participants, I simulated the experience of submitting an answer by having each user individually show me their phone screen and 'tap' on their choice. Then, after each user had 'submitted' their choice, I told them whether or not they had correctly answered the question.

## Findings
- Participants found the application very enjoyable to use and liked the challenge of constructing the questions and answers
- One participant, having not known that the Unity aspect of the application existed, stated that it make it more fun if it had to be done in a certain time
    - While such a timer element had already been implemented, this confirmed the fact that requiring tasks to be done in a certain time frame within the context of a game increases the player's enjoyment of the application.
- The discussions conducted were similar to those conducted by participants of the low-fidelity prototype, where participants were aware of how the goal was to develop communication and collaboration skills. Thus, it is evident that the application's success at facilitating effective is not dependent on an academic context.

# Testing Session 2: Distributed
This evaluation was conducted remotely with a different group of four STEM students (three IT, one science).

## Testing Objectives
There were two main testing objectives for the testing of the high-fidelity prototype:
1. Identify to what extent/how the experience of using the prototype changes when the application is used remotely (all users on Zoom)
2. Identify any key problems and/or adjustments to be made to the key interaction flow of the application

## Evaluation Method
Only one participant of the testing session tested the prototype in-person; the remaining three participants did so by joining a Zoom meeting. All participants were asked to open the website on a device, and the Unity program was made visible to all participants via the screen-sharing functionality of the video conferencing application. Participants were then asked to complete the quiz, privately messaging me the letter that corresponded to their answer through Facebook messenger (rather than pressing the key on the laptop running the Unity program, they pressed the key on their own device).
![zoom evaluation](https://github.com/michelle-owen/DECO3500/blob/master/Resources/Lorraine/hf%20testing.jpg)

## Findings
- All users had difficulty understanding what the function of the 'See Options' button was; the users suggested that this be changed to 'Next' or simply an arrow pointing to the right side of the screen
    - Users thought that the 'See Options' button would show them more parts of the question
- Having the words 'Press X' above each possible answer was slightly confusing for users
    - This, however, is a prototype-specific issue -- since the final product would allow users to tap/click directly on their chosen answer, these labels would not be required.
- Having the countdown from 30 was found to be too short a time frame for users to construct a question/answer; the method that I had used to address this issue in this prototype was to have a notification on the central screen that indicated to users that the 30 seconds had run out, and that they should try again (the timer then reset to 30 seconds). However, this was not effective - the repeated resetting of the time diminished the competitive feeling that it elicited in users.
    - It was suggested by a participant that a stopwatch should be used instead, so that users can see how long they took to complete the quiz in total and thus retain the competitive aspect between teams of users. As a result of this feedback, the next (and final proof-of-concept) proposal implemented a stopwatch.
- Participants of this evaluation mentioned the way that they are not able to write down/record the question while they are constructing it
    - They indicated that this caused the game to be more difficult, but that they enjoyed this challenge.
    - After the purpose of the application (the goal of developing soft skills) was revealed, they also acknowledged the fact that this aspect of the core interaction plays a major role in facilitating a greater degree of communication, as users can't simply write down each part of the question and construct it individually.
- When one user was more knowledgeable than their teammates on the subject of one of the questions, that user took on more of a leadership role, but still did not dominate the discussion as they did not have all of the information
    - This demonstrates how the system requires users to contribute relatively equally

### Remote vs. In-Person
- The participants' experiences of using the application remotely were not dissimilar from those of the collocated participants
    - This demonstrates the mobile nature of the application
- Participants initially were unsure about how to submit their answers (through Facebook Messenger), but once they understood what was required, they no longer had any issues
    - Several participants stated that they had initially attempted to tap/click on their chosen answer on their device. This indicates that the interaction method intended for the final product aligns with users' idea of how the application should work.

# General Comments (voiced by participants of both testing sessions)
- Participants of both sessions attempted to tap/click on their chosen answer on the web page - while this functionality was not implemented in the prototype, this demonstrates that the intended functionality aligns with users' mental models
- Participants found the quiz extremely enjoyable, with many stating that it would work well as a game for when students are stressed and need a break from studying
    - One participant noted that if C.L.U.E was to be used in this manner, students would still benefit from it due to the reiteration of course content
- Participants also agreed that it would be suited for use in tutorial classes, both as a way to aid students in their initial learning of content and as a method of revision.
- Participants also mentioned that they liked the overall design of the website; some stated that they liked having only one button on the screen because it made it clear what they needed to do next.