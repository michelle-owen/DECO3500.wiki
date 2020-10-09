## Paper Prototyping
The paper prototyping design an justification is further explored [here](https://github.com/michelle-owen/DECO3500/wiki/Low-Fidelity-Prototype-(Design-Pivot)).

In short, I wanted to evaluate the core interaction flow of Drew and identify if the design could stand as an effective tool for coordinated concept ideation.

The core flow can be seen in the graphic below:
![Imgur](https://i.imgur.com/YjcrEog.jpg)

## Wireframes
Before I began developing the digital interface of Drew, I wanted to map out what features and functionality I wanted readily available to the user. Below is an initial sketch which I used to guide my front-end development
![Imgur](https://i.imgur.com/s5hbLK8.jpg)

## Digital Interface Development
The core features and interaction for Drew is, as the name suggests, the ability to draw/ write on a canvas in response to a given prompt. Hence, when I began developing, the first feature to be integrated was the ability to draw. I followed a tutorial (https://codepen.io/positivestudio/pen/pNGoXX) in order to have the drawing functionality working within a web setting. 

I decided that web technologies would be the optimal setting for this design as Drew would ideally be injected into the learning plan of IT undegraduates. Utilising web technology would subsequently ensure that all students would have access via laptops, tablets and smart phones. This minimises additional effort on teaching staff while also promoting effective initial concept ideation.

Below is the semi-functional front-end build of Drew. Currently, users can only interact with the drawing canvas and the pen tools (change colour and pen width). 

![Imgur](https://i.imgur.com/Ij9tWnk.png)

In future development, users will have the ability to see the previous (visual-based) prompt, have an inbuilt timer and 'submit' their own prompt. As networking to have instantaneous feedback relating to sending/ receiving prompts is currently out of scope, the users will have to switch devices at the end of each round. The semantics of this interaction will be prototyped when all necessary functionality is fully integrated within Drew

## Save Created Prompt
I thought it was also crucial to have some mechanism of saving the user's generated prompt. As such, I added an option to 'save' the drawing canvas:
![Imgur](https://i.imgur.com/ZbpCfyd.png)

## Text Entry
The next main point of functionality was text entry. Users need to possess the ability to generate a text prompt in response to a visual prompt. Hence, I began developing a very simple text-box based form which returns the input once the user has generated the prompt. There are also 'points to consider' when developing a text prompt which comprise: key stakeholders, problem space and solution approach - all fundamental aspects of pitching in STEM Design-centric courses
![Imgur](https://i.imgur.com/leioz6p.png)