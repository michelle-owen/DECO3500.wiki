## Back to Empathy

The second time of defining the problem is still too broad，because I fell into a misunderstanding that I have to provide what they told me they needed. The local activity could provide a common context for language learning but not motivate them enough to do it socially.
Back to the communication skill's definition, it is the ability that makes one convey and share their ideas and feels effectively. What they concern most are the outcomes instead of the reasons why. 

So back to the language learning process, I found many of us pay more attention to the numbers they get through other than how often and easily they use it.

![How many words you know](https://i.imgur.com/0MV5oco.png)

Remembering words are often an individual learning process. And many students learn the words without referring to its English definition and examples. And it is not easy to keep on as it may cause frustration when they found they remembered the word but unable to use them properly. When they feel unconfident, they will be less alike to motivate themselves. So inspired by the problems found in the vocabulary learning process, there should be a more effective way to facilitate SLL to use them more other than hard memorizing.

Game-based learning has been seen in many existing apps like Baicizhan, Duolingo. They make it a competitive game or divide into small challenges with rewarding of upgrading. They cause anxiety and frustration to finish the task or defeat others. But they are based on remembering the meaning of a word not using it contextually. 

And a large number of SLL use English to Chinese Dictionary to look up word's definition and seldom to check the examples. The problem is many English words with slightly differences are often sharing the same characters in Chinese. Like Comsmopolitic and international could be all translated into '国际的'.

![ee](https://i.imgur.com/QeluRPU.png)

Above is a popular dictionary in China. The examples are often placed at the bottom and need scrolling to access which are seldom acted among a large number of Chinese Students.

And some previous study shows that Mafia game could be used in English Class to reduce the anxiety of low proficient English learners. Still, they only mentioned it as being the original game it is and not applicable in daily life as players in this game with the purpose to chill. They would be likely to turn to their mother tongue instead of using English, thus lose the opportunity of improving it at any time.

## Problem Statement

The system motivates international students to use the words in contexts and learn the nuances between words more easily, thus to build their ability to convey ideas and feels more accurately.

## How the system will work

The system proved that allows multiplayer to learn a pair of synonyms together by game playing. The game includes several turns and rounds. In a typical game of 4 players, there should be 3 rounds; each round has 4 turns. At first, each player should use a player slot and soon they will get a card of the word. One of them will get a word different from others. Each player should take turns to use the word in their card to make a sentence with the word replaced by a 'beep'. After 4 turns already, the game goes to the first round of voting. The game will end if the spy is voted out or it finishes the third round.

## System requirements

* locating each player to detect whether they are in the same place
* thesaurus that contains a large number of synonyms
* allows at least four players to be at one game
* allows players to use the microphone to make sentence by using the word they have
* allows saving the word and gaming for reviewing

## Sketch

![sketch](https://i.imgur.com/waNBbFx.png)

## A/B Testing

Test which rule will be most motivative.
A- the game ends when the spy gets the highest votes
B- the game ends when everyone made the right vote for the spy

1- prepare 6 pairs of words covering adj, v. N.
2- get four students together at one table and play the games for 3 times under Rule A
3- another 3 times under Rule B
4- observe the player's emotional status
4- ask the following questions to get feedback on the concept
 * Which rule do you prefer? Why?
 * How does it feel to play the game?
 * Do you mind to play it with people you don't know?
 * Will you accept playing it online?
 * Will it help you to improve your English communication?


## Key findings

1- The four players are more excited than expected during the game, especially when they discovered something in the speaker's sentence.

2- One of four found it full of fun and felt addicted to playing it as she would always be surprised by the sentence of her roommates.

3- Because the interview happened in one place, they all agreed that the game makes the vocabulary learning an exciting process.

4- Three of them think Rule A is better as they wanted to finish the game soon if they get the answer. One of the students thinks it is good to consider everyone's obtaining in Rule B but might make the others very tired to continue.

5- They think it is good to have the definition beside the word, but some times they still need to google it when they come across words which are not used often.

6- They also argued that the timer should be more flexible as everyone has its pace to make a sentence, but 30 seconds are good default settings for them, either too long or too short.

7- They prefer to play it face to face but do not reject to play it with someone they don't know. But they don't like it to be like an online werewolf game because no one talks when the time is set for discussion actually.

8- The four players used 'beep' to replace the word, which decided by themselves.


## Analyse & reflection

The test shows that the game and task motivates users to use the words thus to practice together. The game built an exciting atmosphere and helped in making them closer to each other. A hilarious thing happened during the test. A voted-out spy in one game got the word 'terrible' and making the sentence of 'my cooking is --'. But others guessed her word was horrible, which is correct. She then realized that her cooking is horrible instead of terrible, which caused a burst of laughter. She is not irritated at all because it is somewhat true.

Another example was when they got the pair of words 'cute' and 'adorable'. One of the players made the sentence of 'I am --' which cause another burst of laughter. But at that time, everyone should know why others are laughing and why they are or not. So the reactions during the game are quite essential to make it playable and stays as an important reason for their tendency to play it face to face.

So to improve the experience of the game, followings are updated.
* added reaction buttons for players to suspect the current player
* added images to support understanding the word
* make it optional for players to set the timer for each turn and whether other players have to be muted


## Prototype

https://moonerr.github.io/SPYA/

## User Evaluation

### purpose & approach

As the previous test was to give support for the design decision on playability, this evaluation will get more feedback on the other four aspects of user experience from different types of users. 

Six participants took part in the testing. They are three international students who spent working holidays in Australia(SOVH), two science students (SS)(speaks mandarine), and one engineer student(ES). They went through the design and played at least two rounds of SPYA.

As below, participants filled their answers in the table. The 11 questions covered usability, findability, accessibility, utility, credibility and desirability.
 
![Testing approach](https://i.imgur.com/mEIyq1Y.png)
 
### Data

After got the raw data, I revered the answers of question 1,3,6,7 as they are asked from the negative aspect.

![analised data](https://i.imgur.com/dWkB2IK.png)

![diagram](https://i.imgur.com/nUWG4Ht.png)

From the diagram, Findability, utility and desirability 2 got the highest rates among others. Most of the participants find the functions of the game are easy to find as there are not too many. And they found SPYA was able to help improve their English. They also feel it is great to play it when you wanted to do some ice-breaking in the first group/ team meeting. The three SOVHs admitted that as being a game, its purpose is to learn which are not actually covering their current needs. But SPYA might help when they wanted to relax but do not want to waste their time on some pointless casual games; they might turn to SPYA if they are hitting some English exams at the time. Or it is still causing some pressures on them as they admitted that they are 'very bad' at English. When they meet some high-levelled players, they might feel anxious about making meaningful sentences or catching the meaning from others. But they feel happy to recommend to their sisters and brothers who are Learning English.

Opposite, two SSs found it is fun and meaningful to play SPYA as they really wanted to improve, but there's little chance to make it. SPYA will make them listen more carefully of what other people are saying as they wanted to figure out who is the SPY.

Another interesting but vital finding is that most of the participants feel acceptable to open their microphone or even webcam. When asked about the risks they are taking, they looked unaware of what kind of risks would be. That might because SPYA is only a demo and its designer is right at the spot which looks creditable. It could not be seen until we did it remotely to simulate an authentic user scenario.

### Justification & Reflection

From the observation of the game, the level of English affected how they enjoy the game. The players have a high level of proficiency will make a sentence with impressive narratives. They often made gaming as an approach to make jokes, tell a story or share their lives. For players of medium level, they are leaning towards the focus on how to win the game as winning is standing for the improvement. Players with low proficiency would look a bit nervous than the other two types, but they admit that it's much less than speaking in real life.

No matter how proficient the players are, there are always one of them forget to use 'beep' to replace the secret word. That could be an opportunity in online games with voice recognition technology that beep the word manually or automatically.