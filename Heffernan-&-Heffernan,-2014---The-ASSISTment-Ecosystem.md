# The ASSISTments Ecosystem: Building a Platform that Brings Scientists and Teachers Together for Minimally Invasive Research on Human Learning and Teaching

[Paper ](https://www.researchgate.net/publication/266378101_The_ASSISTments_Ecosystem_Building_a_Platform_that_Brings_Scientists_and_Teachers_Together_for_Minimally_Invasive_Research_on_Human_Learning_and_Teaching)

# Overview
**Description of Program:** ASSISTments

**Mission Statement** for ASSISTments is “To improve education through scientific research while not compromising student learning time.”

* "The word “ASSISTments” blends tutoring “assistance” with “assessment” reporting to teachers and students."
* mostly used for Math, but has other content
* allows teachers to host their own content or utilize content within the program

**Purpose of Paper:** Review lessons from the development of assessments:

# ASSITSments & AI
ASSISTments is based on (but not limited to) the model-tracing paradigm: 
> 1) “selecting a problem-solving interface,” 
> 2) “constructing a curriculum under the guidance of domain expert,” 
> 3) “designing a cognitive model for solving the problems,” and 
> 4) finally “building instruction around the cognitive model” in the form of hints and feedback messages for incorrect steps.
ASSISTments does not have a strong user model, nor does it function like an "intelligent tutor"

# History of ASSITments 
* Based on principles learned while videotaping human tutor/student interactions: that tutors generally ask a series of questions that help the student build understanding - eg ***scaffolding questions***
Originally built using  models similar (although distinct from) CTAT (Cognitive Tutor Authoring Tools), a derivative of TDK (Tutor Development Kit)
### TDK
> The TDK allows an author to write rules (in a language similar to Anderson’s ACT-R rules; Anderson 1993) that would model trace student actions (i.e., the model could generate problem-solving steps in the way a student solved problems).
TDK was too costly in terms of work hours to develop
### CTAT
>The main idea of CTAT was that by writing examples of problem solutions, the author could model a system that was behaviorally equivalent to a model-tracing tutor. CTAT was first conceived as a tool to make it easier to write rule-based tutors by first asking authors to provide examples of the problem-solving behavior that the tutor should help students learn. CTAT then supported the next step of writing rule-based programs.

Basically, CTAT helped cut down on the work hours to create content by automating the rules-based system behind the items (?)

## early ASSISTments -> test prep program
* initially used CTAT but abandoned the model's rule-writing step because it did not allow for scaffolding questions
* utilized teacher and college student involvement to create scaffolding questions and responses 
* produced reports predicting MCAST scores using ASSITment Performance: 
> PhD students Feng and Pardos designed and carried out many experiments around predicting these scores (Feng and Heffernan 2010; Pardos and Heffernan 2012). We think these reports were not, in fact, all that useful to teachers as they already knew which students were doing well overall, though the existence of the report may have been useful for “selling” the project to school leaders.

_Really interesting and begs the question of what reporting the teachers found valuable and whether one could/should/did produce different reports for teachers vs admins. For example, you could have a report that is more granular and skills-oriented for teachers that allows them to make specific instructional decisions based on student performance and then more global reports that allow admins to understand who is likely to pass the state tests so that they can allocate resources appropriately._

## Next phase of ASSITMENTS --> Mastery Learning 
> Mastery learning is a method to make sure that students master a topic or skill before going on to the next topic, by assigning problems on a given topic until a mastery criterion is reached.
Need to learn (or display learning of) one concept before learning the next. Incremental learning.

>The author of the question would create a template with variables instead of real numbers. We would then randomize the numbers in the questions and hints, as well as randomized simple cover story elements (e.g., {Name1} had {x} marbles, {Name2} had {y} cookies) to create a large number of similar problems. Other systems like the aforementioned TDK and CTAT did/do have similar features. We could then make ASSISTments more adaptive since we had so much more content. The adaptive feature we built was called Skill Builders. The idea was to keep giving the student questions until some proficiency threshold was reached (by default it was “three correct in a row” but could be manipulated by the teacher).

Essentially they piped random numbers through question templates to produce more content that allowed students to display mastery of the underlining content by getting multiple problems correct. Students who get questions wrong get skill builders.

_If a student is labeled as achieving "mastery" after completing a long string of problems, are we sure they have actually mastered the skill? After seeing a certain number of problems, did they just run up the probability on getting 3 in a row right or on getting 3 easier questions or three questions with the same question type?_

>... we created the Automatic Reassessment and Relearning System (ARRS) to do just that (Li et al. 2013). Students are reassessed on a schedule of 7, 14, 28 and 60 days after initial mastery. By spacing out this practice we are looking to see if we can increase student learning. If they failed their reassessment they would be assigned a relearning activity and their spacing schedule would restart.

_This is so cool! Is there a correlation between the number of attempts and performance on reassessment? I am interested in this because I have read some reports (more in popular press than in academic research) that students who struggle to learn the concept retain and are able to explain concepts better than those who don't struggle. I wonder whether this relationship is nonlinear. Students who master quickly may have greater retention than students who only struggle a little, but students who struggle a lot and do master the concepts retain for longer._

## Use of ASSISTment and Increases in Student Learning

Love this definition of the efficacy of the program:
>Note that we do not suggest that ASSISTments itself leads to better learning, as results depend entirely upon the content used within the platform. ASSISTments is merely a platform with a strict set of functions but that content created in it, and the order in which it is delivered to students, is what determines how much students learn.

# Lessons Learned 

## Lesson 1: Build a flexible platform on which you can conduct experiments.
>There are many reasons to build a platform to support this work, but the most important reason is that unless we have a flexible easy to use platform it is hard to use it for science.
ASSITments allow for experimentation both feature development and in content development. Content development experimentation is actaullay avalaible to anayone. 

### Lesson 2: Put Teachers in charge
If teachers are creating or selecting the content they don't have to change their curriculum and the data they get back is much more meaningful --> they are actually familiar with the items!

Limits of personalization:
>The idea that different students can proceed on their own pace has great appeal to school leaders and makes sense to parents. What is sometimes not appreciated is how that design decision sometimes has unintended consequences. Continuing with Cognitive Tutor as an example, schools are told that it’s easy to use as student can automatically move on to the next topic. (Inside ASSISTments, they cannot do so). If you visit one of these computer labs, you will notice that some students are on Chapter 23 while others are still on Chapter 5, while back in the classroom the students are on Chapter 10. This has the potential to create a disconnect in what is being done on the computer and what is being done in the classroom. 

Teachers should be involved in the process of developing and assigning content. They should be able to drive the system, as opposed to some user model or embedded logic. Allowing teachers to be involved with the decision-making process does not mean that the program is no longer adaptive, but just that the educator can choose how adaptive the program is.

_Are there indicators that some educators are better at interacting with the adaptive system than others? I wonder what identifiable features may exist that could allow us to distinguish between different types of users of ASSISments._


 Question for forum: _The paper highlights the limitation of having personalized programs that are disconnected from the teacher's classroom instruction. Do you think that personalized programs have value in K-12 education? If not, why do you think that so many educational technologies claim (and often boast) that they are personalized?_

_In relation to the Automatic Reassessment and Relearning System (ARRS): Is there a correlation between the number of attempts on the original items and performance on reassessment? I am aware of some research that suggests students who struggle to learn the concept retain and are able to explain concepts better than those who don't struggle. I wonder whether that would make this relationship nonlinear. Students who master quickly may have greater retention than students who only struggle a little, but students who struggle a lot and do master the concepts may retain for longer._
