### Interaction Design Lifecycle
Team Gecko follows the Interaction Design Lifecyle[1] method as a guide throughout the project to complete the design of Class Buddy, with heavy emphasis testing:

<img src="https://user-images.githubusercontent.com/70739980/97540573-cad0c800-19fe-11eb-8fdc-6ef9ff3d21c5.png" width="500" height="200">

All the design work completed towards the application was carried out on a week to week basis from the beginning of September to mid October 2020. Essentially the team worked in fortnight sprints where the first sprint ran from 1st September - 15th September, second sprint: 16th September - 30th October and the last sprint was completed in one week from the 1st October to 8th October.
# **Design Process**
Our chosen design process, the Interaction Design Lifecycle was used as a guide in our ongoing documentation of work, given that we worked according to the iterations processes therein and is detailed below from Week 6 - 12. In addition to the design process, the heuristic used for managing meeting outcomes and work documentations can be summarised in two parts :**_(i) Task Identified_** and **_(ii) Action Identified_**. 
As per task allocations, the list of contributions according to each week is generated at the bottom of this document. Due to the very real challenges surrounding the cycle(semester) duration, although task allocation was carried out, the contributions could in reality have been made by different people to the allocations due to circumstances   and thus, the actual attribution of work done was carried out every fortnightly instead of weekly to ensure accuracy. 

## Week 6 [Concept Proposal & Establishing Requirements - Contextual Inquiry(Interviews)] _Internal Standup 1_
Team Gecko conducted out first internal Standup meeting at the **start** of Week 6, given the unique nature of the circumstances surrounding this semester, as well as the inherent restrictions in the type of requirements gathering methods at our disposal, the goal was thus to pick  a requirements gathering method(interviews) and conduct it as soon as possible. 
### **_Task Identified: Deciding of Inquiry Method_**
As part of the Establishing Requirements cycle, we chose interviews to be the primary method of contextual inquiry at this stage after some debate as we saw that it would be important to gather as much qualitative data starting as early on as possible, as it would be hard to source for participants, even more so that we wanted participants of a particular demographic(primary schools teachers and students(metropolitan and rural). 
### **_Action Identified: Conduct of Interviews_** 
The preliminary interviews conducted in the lead up to our concept proposal helped further define the scope of the project. Our primary users are identified specifically to be teachers instead of students. The target audience of our interviews included a majority of students along with some teachers that we were able find through mature peer and familial contacts. A few key points from the interviews were that the student responses were consistent in their desire of:
(i) Games(playing with peers); and
(ii) Interaction with peers(collaboration),
This is seen from excerpts from our conducted interviews. 
Example:
<img src="https://user-images.githubusercontent.com/70739980/97396169-7f94b780-1921-11eb-9cbb-3091aac4e6df.png" width="500" height="300">

*Identifying information were all anonymised as stated in the heading:
Full excerpts from the interview process can be viewed here: [Interview Excerpt](https://docs.google.com/document/d/1OKdsL4GV7sIb3YrWWKK4-1oArHN3DrLFfAMVbWSOx5k/edit?usp=sharing)

Students cited these as the classroom environment as the key motivation for attending classes. Having discussed the benefits of the applications of technology to the problem space in our concept proposal, including with responses from stakeholders(teachers), it later further agreed that a web application would be ideal given the current pandemic circumstances. 

### **_Action Identified: Early Determination of Platform(reasons)_**
In summary, we observed that the ubiquity of computers in schools, even in rural schools, meant that at minimum, classes would have access to one desktop accessible by a teacher, if not smartphones. Thus, the design of the application would be such that the teacher would be the primary user, with the core features being interactive with the students, taking into account that not all schools may have the benefit of access to a large number of computers for multiple classes at once. Hence, due to the tight time constraints acknowledged of the development cycle within the semester, it was deemed early on that a web application would be an extremely likely candidate in ANY case. 

Based on our early assessment of the technological stack, we set aside time for learning of a possible web application framework and to identify any non-convergence of our team knowledge and expertise. Seeing divergence of web development skillsets, it was initially agreed upon on a neutral web framework and time was set aside for learning.

Having explained the reasons for being able to decide on our application platform early on, we first committed and pushed a Django boilerplate to the Git at the end of week 5(Towards start of Week 6): 

<img src="https://user-images.githubusercontent.com/70739980/97250974-02dedc00-1842-11eb-8516-c8fa40c0493f.png" width="500" height="300"> 

**Commit logs of this push with all the Django files were LOST unfortunately, due to a merge conflict that happened and with some problems discovered in a subsequent push of code, one of the members fixed it with some troubleshooting but did not realise the fix would wipe the logs and overwrite all commit messages. **

## Week 7[Establishing Requirements - Contextual Inquiry, Analysis of Contextual Inquiry]
### Continuation of User Research from Week 6
### **_Task Identified: Choose an analytical framework to analyse interview data_**
Applying some heuristics of the Activity Theory[2] to our data(both interview responses and survey data), we were able to analyse the contextual inquiry guided by the classical "individual" model, studying the motives that elicit student attendance for behaviour from both the results of our interview and an additional survey conducted. This heuristic is aptly illustrated below : 

<img src="https://user-images.githubusercontent.com/70739980/97757456-bc39fc00-1b37-11eb-8a2c-f14df85b4acd.png" width="500" height="300">

### **_Task Identified: Analyse data according to chosen framework(Activity Theory)_**
Based on the analysis of our contextual inquiry, in that a large motivation for attending school for students included interaction with friends, we thus arrived at a simple axiom in that _"Attendance, just like absenteeism, is contagious"_. Thus, one key principle of our design considerations included letting the students have a stake in their peers' attendance which in turn, motivates their own attendance to school. This is relationship is better illustrated by the following diagram we conceptualised:

<img src="https://user-images.githubusercontent.com/70739980/97398223-c684ac00-1925-11eb-9469-b60f30004e88.png" width="500" height="300">

### **_Task Identified: Conduct of User Survey_**
Based on this analysis, and further supported by results from our survey and user personas: 

[Survey Round 1] Summary of results: [Summary](https://drive.google.com/drive/folders/1U8KfNxG54mnXXaKgBXoUf4UmtPSaBnUB)

The survey results in particular indicated an overwhelming preference for rewards that pertained to them getting more time to spend with each other, for instance, class excursions, end of term parties etc.:

<img src="https://user-images.githubusercontent.com/70739980/97760789-f2c74500-1b3e-11eb-8c28-d8f38ac0d348.png" width="500" height="300">

### **_Action Identified: Conduct of User Survey and Construct of User Personas_**

User personas were also created to help in defining a top-level narrative for our requirements, and also to support the analysis results of our data:

<img src="https://user-images.githubusercontent.com/70739980/97557439-bcda7180-1a15-11eb-86c7-6823a1baba94.png" width="400" height="500">

<img src="https://user-images.githubusercontent.com/70739980/97557456-c4017f80-1a15-11eb-940c-76d680ea2ca4.png" width="400" height="500">

Scenario's for these users were also created and can be viewed using this [Link](https://docs.google.com/document/d/1AekGh5AeQj0TWDkbc_ykZ8cb_NZPrrDXfVyGCMvOErg/edit?usp=sharing.) 

### **_Action Identified: Based on analysis, arrive at features_**
* *Roll Call Feature - Gamification elements are included such that teams of 4 students each are formed with points being awarded for member attendance. Teams will be depicted by some form of illustration with visual appeal to as are in line with principles[3] of game design.
* *Rewards System - The rewards system was outlined such that students would be able to, with the points earned from their respective teams, cash them in for rewards of their choice. At this stage from the survey, the responses again further confirmed our analysis. 
This pertains to the _Freedom of choice_ gamification principle[3], to an extent letting students have a wide pick of their desired scope of rewards. However, teachers may also add their own rewards based on student feedback if they so deemed fitting of their strategy. 
* Student Analytics - Teachers would be able to track their students overall attendance pursuant to the entire idea of improving class attendance through integrating their personal educational strategies with the application.
* Team manager - As required, for teachers to lock in the teams, subsidiary to the roll call feature. Teams of 4 were found to be the majority preference:

<img src="https://user-images.githubusercontent.com/70739980/97258588-ac7a9900-1853-11eb-8de5-1a082444927c.png" width="500" height="300">

The teachers would be able to edit teams with add/delete privileges with this feature.

## Week 8 - [Designing first medium fidelity prototype] 1st Official Standup meeting (2nd Standup meeting)
### **_Task Identified: Consolidate all inquiry results and design prototype_**
Based on the first round of research and requirements elicited, one version of a medium fidelity prototype was first created: 
[Proto_1](https://xd.adobe.com/view/ec46db1d-7b64-407e-b1a0-8417727c13cc-b915/)

Due to time constraints recommended by our advisor due to time constraints against being too comprehensive with testing, citing A/B testing as an alternative. Thus, we set out to develop 2 more prototypes comprising of the features as outlined in Week 7. 

At this point in time, we also make the decision to pivot from our old choice of framework[Django] to CodeIgniter as it was discovered that rather than have pick a neutral framework in which no team member has any experience, in light of the time constraints, it is better choose a technology that at least one member has familiarity with. 

## Week 9 - [Designing Alternatives]
### **_Task Identified: Designing alternatives - Plan for 3 medium fidelity prototypes for A/B testing_**
The plan was made for 3 medium fidelity prototypes. The prototypes would minimally have the core features such as 

### **_Action Identified: Design of 3 medium fidelity prototypes_**
3 Medium fidelity prototypes were designed. The "game" feature of the roll calls are as shown in the links below: 

InterNet Ball: [ Proto_1 InterNet ball](https://xd.adobe.com/view/ec46db1d-7b64-407e-b1a0-8417727c13cc-b915/)

<img src="https://user-images.githubusercontent.com/70739980/97257968-4b9e9100-1852-11eb-84c7-27073cd4ea3c.png" width="500" height="300">

Space X Marks The Spot: [ Proto_2 Space X](https://xd.adobe.com/view/fc2ef3e0-b60a-495c-aa09-afdd663f8142-a97d/)

<img src="https://user-images.githubusercontent.com/70739980/97257922-37f32a80-1852-11eb-93c4-c837e9b9abd7.png" width="500" height="300">

Tug O' War: [ Proto_3 Tug O' War ](https://xd.adobe.com/view/f314986a-96af-40f2-8313-f30e153809a7-a647/)

<img src="https://user-images.githubusercontent.com/70739980/97257987-5a854380-1852-11eb-8104-6c6119cd53b0.png" width="500" height="300">

Three medium fidelity prototypes were created for subsequent user evaluation in Week 10. 

## Week 10 - Evaluation(A/B Testing survey w/ open-ended questionnaire) 2nd Official Standup meeting, 3rd Standup

### **_Task Identified: Consolidate evaluation results_**
The responses were garnered from students of personal contacts and additionally, from teachers. For teachers, the surveys were posted on two facebook groups: **(i) Queensland Primary School teachers Facebook group and also of the general** and **(ii) QLD teachers Facebook group in order to garner responses within a short frame of time**:

<img src="https://user-images.githubusercontent.com/70739980/97648387-922cff00-1a8f-11eb-8ea6-8b07021bd44e.png " width="300" height="500">

Based on the second round of user research and the user responses from the survey, three medium fidelity prototypes were put to A/B testing with open-ended questionnaires asking each user their reasons for every preference they make. E.g For the roll call's game feature concept:
 
<img src="https://user-images.githubusercontent.com/70739980/97258869-64a84180-1854-11eb-8114-ee87558c89f9.png" width="500" height="300">

The changes made to the high fidelity prototype are as indicated by the majority of respondent preference. Full results may be viewed here: 

[Survey Results A/B Testing](https://docs.google.com/forms/d/1Znh02yztTfxCAy_EPxezmYLzThPVwGmzZBT_VNnZCFc/edit#responses)


### **_Action Identified: Design prototype based on evaluation results_**

Based on the above results in the cited evaluation of the 3 prototypes, summarised in a User Experience(UX) form: [ UX Feedback]( https://1drv.ms/x/s!Aog3k5tZJN2iiDUn4hEszcDycT4b?e=zT2Twa)  
One prototype was designed to be implemented as a high fidelity prototype in Week 11-12:
[Post_Eval_Prototype](https://xd.adobe.com/view/0b84874f-5a83-4657-9145-a01df781cac0-5ed7/?fullscreen)

## Week 11
### Implementation of high-fidelity prototype
This week focuses on the implementation of the prototype. As stated in Week 10, we allowed open-ended questionnaires to be incorporated in our A/B testing survey due to the having acknowledged the time constraints early on and seeing that we may not have the time to do a full evaluation in week 12. This modification proved to be a useful tool to get rapid feedback on guidelines to ancillary things like the user interface. Now having the full picture, we were able to devote the week to implementation. 
This included setting up the Dashboard, Class & Team Manager:

<img src="https://user-images.githubusercontent.com/70739980/97767366-9b34d380-1b56-11eb-86d3-7c60e7b6fe55.png" width="500" height="400">

<img src="https://user-images.githubusercontent.com/70739980/97767576-ef8c8300-1b57-11eb-86ab-f74d223a46eb.png" width="500" height="400">

<img src="https://user-images.githubusercontent.com/70739980/97767635-4c883900-1b58-11eb-9b0c-6adc804d5078.png" width="500" height="400">
 
## Week 12
### Implementation of high-fidelity prototype 
Implementation was carried out for the rest of the features that included the completion of backend functionality and a dynamic site features on the dashboard to reflect the roll-call's spaceship race concept, the attendance graph as well as the rewards system:

<img src="https://user-images.githubusercontent.com/70739980/97767702-cf10f880-1b58-11eb-919c-55c3e8d3d43b.png" width="500" height="400">

<img src="https://user-images.githubusercontent.com/70739980/97767710-e3ed8c00-1b58-11eb-8665-c7643b10a46f.png" width="500" height="400">

<img src="https://user-images.githubusercontent.com/70739980/97767715-eb149a00-1b58-11eb-99e8-b28569a9412d.png" width="500" height="400">

The backend functionality for our database was also fixed and implemented for the first demonstration. Barring the time constraints, future directions would have included one extra evaluation of this high-fidelity prototype testing it in a small classroom environment to see if attendance does improve, in line with our solution to the problem statement that we started off with. 

## List of Work Throughout Project
Lastly, as mentioned at the start of this document, the list generated(fortnightly) to conclude who did what in the project, for ease of work attribution due to reasons aforementioned:

- Interviews with both teachers and students: Sophia and Sam [Week 6,8]
- Secondary Research: Sophia, Sam and Branden [Weeks 6-10]
- User Personas: Sophia and Branden [Week 7, refined a little in Week 12 for presentation]
- Scenarios: Sophia [Week 7, 12]
- Defining ‘must have’ & ‘nice to have’ features: Sophia, Sam, Branden and Tina [Ongoing]
- User research: Sophia, Sam, Branden [Week 6-10]
- Design versions x3: Sophia (volleyball and teacher management x18 pages), Branden (space x7 pages), Tina (tug of war x2 pages) [Week 9]
- User(A/B) testing: Sam and Sophia [Week 9-10]
- Final design XD prototype: Sophia [Week 9]
- Proof of concept prototype: Sam and Branden
- Poster: Sam, Branden and Sophia [Week 11-12]
- Promotional Material - Website: Sophia [Week 11-12]
- Wiki Documentation: Sophia, Branden and Sam [Weeks 7-12]

References:
[1] - Interaction Design to Enhance UX of University Timetable Plotting System on Mobile Version - Scientific Figure on ResearchGate. https://www.researchgate.net/figure/Interaction-Design-Lifecycle-Model_fig1_327907730 
[2] - (2012) HCI Theory: Classical, Modern, and Contemporary, Yvonne Rogers
[3]- Marache-Francisco, Cathie & Brangier, Eric. (2013). Perception of Gamification: Between Graphical Design and Persuasive Design. 10.1007/978-3-642-39241-2_61. https://www.researchgate.net/publication/235408734_Perception_of_Gamification_Between_Graphical_Design_and_Persuasive_Design)