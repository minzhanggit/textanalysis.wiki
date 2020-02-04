I used LDA model for topic modeling of an open dataset from [the ManyLabs project](https://osf.io/ct89g/) ([data file for this analysis](https://mfr.osf.io/render?url=https%3A%2F%2Fosf.io%2F9cahb%2Fdownload)). This is data from an experimental study testing how experiencing power (or powerlessness) affects one's ability to take others' perspective . 

The original research question (Does feeling powerful or powerless change how much people take others' perspective?) is answered simply by comparing the two experimental groups (powerful vs. powerless) on the perspective-taking measure, with a t-test. This analysis generated a null result. 
 
In this analysis we are going to analyze the text data (essays wrote by participants about their experience of being powerful or powerless) to explore two additional questions: 

1. In what contexts did people experience power/powerlessness? Did they write about feeling powerful or powerless at the workplace? In school? With their families or friends? We will use topic modeling to extract the topics in people's essays for this purpose. 

2. Do power(or powerlessness) experienced in different contexts have different effects on perspective-taking? We will categorize participants based on what context (topic) they wrote about, and test whether the difference between the powerful vs. powerless groups changes between these categories using regression analysis. 

If you want to know more about the predictor and outcome variables: 
	• In this study, participants were first randomly assigned to write about a time when they were powerful or powerless, to induce feelings of high or low power. 
	• To measure perspective-taking, participants read about a message one friend sent to another. They learned about the message sender's true feeling, which should indicate the message was sarcastic. Participants also knew the message recipient did not have the same information they have about the message sender's true feeling. 
	• Participants rated “How do you think the recipient will take the message?” on a 6-point Likert-scale ranging from 1 = very sarcastic to 6 = very sincere. If they took the receipt's perspective, they should say the recipient would perceive the message as sincere. If they did not take the recipient's perspective but instead project their own perspective, they would think that the recipient would see it as sarcastic.  
