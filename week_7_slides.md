## 

IS52035A / IS53038A ALGORITHMS & MACHINE LEARNING

http://registermate.doc.gold.ac.uk/

![](http://www.muslimheritage.com/sites/default/files/contribution_of_al-khwarizmi_06.jpg)

## algorithms

who has seen a news story recently that refers to:

1. algorithms?
2. artificial intelligence?
3. deep learning?
4. machine learning?
5. neural networks?

## Can an Algorithm be Wrong?

http://limn.it/can-an-algorithm-be-wrong/

* censored? what does it mean to ask this question?
* understanding process
* tension in what it's designed for: choices (traffic or representing the public?)

## what is an algorithm?

* " a set of steps to accomplish a task..."
* " a series of instructions that leads to a predictable result..."
* " a well-defined procedure for solving a class of problem"

## algorithms in computing

![](https://upload.wikimedia.org/wikipedia/commons/6/6a/Sorting_quicksort_anim.gif)

![](http://blog.codinghorror.com/content/images/uploads/2007/09/6a0120a85dcdae970b0120a86da63e970b-pi.gif)

## but...

* the 'algorithms' that we are mostly concerned with are machine learning algorithms. 
* within machine learning, the most influential emerging algorithms are neural networks (aka deep learning, artifical intelligence)

## machine learning

mapping from feature space to target space

![](https://eli.thegreenplace.net/images/2016/regressionfit.gif)

##  

minimising a cost function: it's just number crunching (which is what computers are good at)

![](https://alykhantejani.github.io/images/gradient_descent_line_graph.gif)

there can be thousands of features

## Wonga

http://www.charisma-network.net/finance/leaky-data-how-wonga-makes-lending-decisions

* 8,000 different data points
* lending rates that currently stand at 4214% APR
* tendency not to pay by direct debit etc
* QuBit OpenTag ("technology purchases by visitors using Safari are around £30 more than any other browser")
* extended app permissions

## 

c.f. germany based rival kreditech:

"Kredito24.pl would like to access your public profile, friend list, email address, custom friends lists, messages, News Feed, birthday, chat status, work history, status updates, checkins, education history, groups, hometown, interests, current city, photos, website, personal description, likes and your friends’ birthdays, work histories, status updates, checkins, education histories, events, groups, hometowns, interests, current cities, photos, websites, personal descriptions and likes."

## neural networks

![](https://cs231n.github.io/assets/nn1/neural_net2.jpeg)

Each node in a layer is connected to all the
nodes in the next, and the parameters to be fitted are the weightings applied to
these connections. 

## 

They operate as parallel processing structures where the
parameters are fitted through back propagation; given a set of outputs at the
final layer, the difference between this and the correct result is applied
backwards to the previous layer, in a process which cascades right back to the
start. 

## 

Repeating this whole process produces an iterative fit to the input data.
Given enough training data and enough computing cycles, neural networks
develop a weave of weightings across their nodes that will fit the training data
and can be applied to fresh data. In other words, they develop their own model

## 

![](https://www2.warwick.ac.uk/fac/cross_fac/complexity/people/students/dtc/students2013/eyre/statsreadinggroup/dropnet.gif)

## 

* Labeled Faces in the Wild (LFW) - more than thirteen thousand images of faces collected from the web - like a giant tabloid newspaper in that it consists of multiple facial images of famous people
* the rates of human performance on the LFW data is between 97.53% and 99.20%, as we might expect.
* In a 2015 paper a team from Google presented their paper about system called FaceNet which achieves a record accuracy on LFW of 99.63%

## 


![](https://www.strong.io/blog-images/movie-posters/Slide6.png)

problems that are hard to parameterise

## Visualizing High-Dimensional Space

https://experiments.withgoogle.com/ai/visualizing-high-dimensional-space

## really understanding neural networks 

...and therefore deeplearning & so-called AI

* But what *is* a Neural Network? | Deep learning, chapter 1 https://www.youtube.com/watch?v=aircAruvnKk
* Gradient descent, how neural networks learn | Deep learning, chapter 2 https://www.youtube.com/watch?v=IHZwWFHWa-w
* What is backpropagation and what is it actually doing? | Deep learning, chapter 3 https://www.youtube.com/watch?v=Ilg3gGewQ5U




## applications of algorithms & ML

* sorting & ordering
* classifying
* targeting

## ML => predictive algorithms

* next supermarket purchase
* next building to catch fire
* next employee to leave

## Chicago 'heat list'

http://articles.chicagotribune.com/2013-08-21/news/ct-met-heat-list-20130821_1_chicago-police-commander-andrew-papachristos-heat-list

* chicago a partnership between police and academics developed an algorithm to generate a list of people deemed most likely to be involved in a future incident involving guns, known as the Strategic Subject List
* The predictions were followed by a preemptive warning visit by the local police commander (Gorner 2013). 

## 

k-means clustering

remember  Social Network Analysis

![](http://trendsofcode.net/kmeans/img/1944D261-04BF-43B4-AB5A-40256BBFA436.gif)


## 

"Among the factors are the extent of a person's rap sheet, his or her parole or warrant status, any weapons or drug arrests, his or her acquaintances and their arrest histories — and whether any of those associates have been shot in the past" 


The police defended themselves against accusations of stereotyping the black community by referring to the mathematical nature of the analysis. 

## predictive policing

* http://www.predpol.com/ - earthquake maths!
* http://www.dailykos.com/story/2015/07/10/1401050/-Predictive-Policing-like-Minority-Report-or-The-Avengers-comes-to-New-York-City-for-real
* predictive policing bibliography https://gist.github.com/lifewinning/25ae70a40043b881191f

##### students

* Utah Valley University early warning system called Stoplight: instructor sees red light, a green light, or a yellow light based on what a student’s risk level is for completing a class. 
* Arizona State checks your facebook to see if you're making friends on campus.  
* They also look at the data that comes from cards being swiped on campus facilities, and notice who else is swiping in at the same time as you are. Friendships can be inferred from this pattern.

## jobs

HireVue's AI recruiting software. facial analysis of emotions, eye contact, words, audio stress

![](https://embed-ssl.wistia.com/deliveries/b1bf495cc48f0ea8fa3bbbc7456f83e22131d13b.jpg?image_crop_resized=960x540)

## 

but...

* learns prejudices from data
* based on correlation not causation
* treated as objective & neutral
* when used as a mechanism of prediction, overrides due process
* neural networks: _insight through opacity_

## recidivism / racism

* https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing
* https://www.propublica.org/article/how-we-analyzed-the-compas-recidivism-algorithm
* https://github.com/propublica/compas-analysis

"Black defendants were twice as likely as white defendants to be misclassified as a higher risk of violent recidivism, and white recidivists were misclassified as low risk 63.2 percent more often than black defendants."

## race & gender

Even when race or gender are not themselves part of
the data set, the subtle correlations that machine learning can discover may
still lead to discrimination based on sensitive attributes. So research shows that
online adverts for high-income jobs are presented to men much more often
than to women (Datta, Tschantz, and Datta 2015), and that a simple Google
search for a first name which is predominantly associated with the black
community, such as DeShawn, Darnell or Jermaine, is 25% more likely to
produce an advert referring to an arrest record (Sweeney 2013).

## word2vec

remember the 'words' example in the video? 

* The amazing power of word vectors https://blog.acolyer.org/2016/04/21/the-amazing-power-of-word-vectors/
* Man is to Computer Programmer as Woman is to Homemaker? Debiasing Word Embeddings https://arxiv.org/abs/1607.06520
* How Vector Space Mathematics Reveals the Hidden Sexism in Language
_As neural networks tease apart the structure of language, they are finding a hidden gender bias that nobody knew was there_
https://www.technologyreview.com/s/602025/how-vector-space-mathematics-reveals-the-hidden-sexism-in-language/

## to err is human but...

![](https://cdn-images-1.medium.com/max/800/1*SSTK0SSdilOgQx1Vbxus5Q.png)

https://arxiv.org/pdf/1412.6572.pdf





## algorithmic journalism

http://revealproject.eu/send-in-the-robots-automated-journalism-and-its-potential-impact-on-media-pluralism/

https://onlinejournalismblog.com/2015/01/07/the-metajournalist-and-the-return-of-personalised-news-research-on-automated-reporting/


## The Robotic Reporter

Automated journalism and the redefinition of labor, compositional forms, and journalistic authority
http://www.tandfonline.com/doi/full/10.1080/21670811.2014.976412

    the competing knowledge logics of “editorial” and “algorithmic.” 

## 

"Wordsmith automatically generates narratives on a massive scale that sound like a person crafted each one."

https://automatedinsights.com/

## AI for local news

"Press Association wins Google grant to run news service written by computers"  
https://www.theguardian.com/technology/2017/jul/06/press-association-wins-google-grant-to-run-news-service-written-by-computers
V

"Journalists will find stories in national open databases from sources including government departments, local councils and NHS trusts, and make “detailed story templates” for topics such as crime, health and employment. Multiple versions of the story will be created with Natural Language Software and will “scale up the mass localisation of news content”."

## 

diversity of projects being funded by Google’s Digital News Initiative
* ‘News Immersified‘ to deliver journalism in interactive form via a messaging app; 
* ‘Watch Together‘, which combines live streaming the news with collaborative viewing and real-time discussion; 
* ‘DMINR‘ "a research and verification tool to help journalists work with big data and conduct investigations in the digital era"

## investigating algorithms

Journalism In An Era Of Big Data
http://www.tandfonline.com/doi/full/10.1080/21670811.2014.976399

* Nicholas Diakopoulos -  “algorithmic accountability reporting,” 

"In effect, he argues for flipping the computational journalism paradigm on its head...: instead of building another computational tool to enable news storytelling, technologists and journalists instead can use reverse engineering to investigate the algorithms that govern our digital world and unpack the crux of their power: autonomous decision-making."

## 

Algorithmic Accountability: Journalistic investigation of computational power structures
http://www.tandfonline.com/doi/10.1080/21670811.2014.976411

Understanding algorithmic power, in this sense, means analyzing “the atomic decisions that algorithms make, including prioritization, classification, association, and filtering” 
Furthermore, Diakopoulos uses five case studies to consider the opportunities and challenges associated with doing algorithm-focused accountability journalism.

## 

Investigating the algorithms that govern our lives
https://www.cjr.org/innovations/investigating_algorithms.php

## 

Algorithmic accountability reporting: On the investigation of black boxes: 
http://towcenter.org/wp-content/uploads/2014/02/78524_Tow-Center-Report-WEB-1.pdf
"The primer on reporting on algorithms, by Nick Diakopoulos, an assistant professor at the University of Maryland who has written extensively on the intersection of journalism and algorithmic accountability"

Certifying and removing disparate impact
https://arxiv.org/abs/1412.3756
"The computer scientist’s guide to locating and and fixing bias in algorithms computationally, by Suresh Venkatasubramanian and colleagues. Some math is involved, but you can skip it."

## Auditing Algorithms From the Outside

Background Readings
https://auditingalgorithms.wordpress.com/background-readings/

## NICAR17 algorithmic accountability panel

https://docs.google.com/document/d/1YO6Vn4dEtJYEy0f5jBtqv2NmNroeEN4UjgTpujisdvo/edit#heading=h.9xdw1f35vn72

## using an algorithm to catch an algorithm

Algorithmically Bypassing Censorship on Sina Weibo with Nondeterministic Homophone Substitutions
https://www.semanticscholar.org/paper/Algorithmically-Bypassing-Censorship-on-Sina-Weibo-Hiruncharoenvate-Lin/a8f753597b8ed848645e5e816e1872f4239faabe

esp. Fig.4


## machine learning & fake news

https://twitter.com/verge/status/913252952726421505/video/1

## Machine Learning and Misinformation

http://paulsoulos.com/editorial/2017/03/07/machine-learning-and-misinformation.htmle

## break

![](https://s-media-cache-ak0.pinimg.com/originals/28/fa/06/28fa0682a5f82bc61e39ddb721f8fc82.png)

## tensorflow playground

sccs: http://playground.tensorflow.org <http://playground.tensorflow.org>

## teachable machine

sccs: https://teachablemachine.withgoogle.com/ <https://teachablemachine.withgoogle.com/>

https://www.youtube.com/watch?v=3BhkeY974Rg




## peer assessment exercise

* work in pairs
* take it in turns to describe your ideas for the written assessment
* take it in turns to describe your ideas for the practical assessment
* discuss & make notes 


## prompts

| written | practice | 
|----|----|
| overall argument? | which methods will you try? |
| case studies / evidence? | expected insights w.r.t object of study? |
| plans for research? | expected insighs w.r.t. methods? | 

## assessments peer review

this is a learn.gold workshop activity

https://learn.gold.ac.uk/mod/workshop/view.php?id=500937

2 phases:
* submission phase: you submit your ideas BY MONDAY
* assessment phase: you review and comment on two other people's ideas BY NEXT CLASS
* i will also comment, and we will review again in week 9's class

**N.B this is a formative exercise. you can submit something different for the actual assessment in january!**

## submission instructions

* Post your ideas for written and practical assessments.
* Post one idea for written and one for practical.
* Keep each idea to one paragraph.

## assessment instructions

the instructions for assessment are in the exercise: they are

written assessment:

* Is there a clear topic ?
* Is there an argument?
* Can it fit in to 2000 words?
* Any other feedback?

##  

practical assessment:

* is there an idea for an investigation?
* will it involve two or more practical methods?
* what tools or skills will be required?
* Any other feedback?





##  

![](https://media.giphy.com/media/upg0i1m4DLe5q/giphy.gif)
