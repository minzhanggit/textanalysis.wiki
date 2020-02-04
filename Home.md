I used LDA model for topic modeling of an open dataset from [the ManyLabs project](https://osf.io/ct89g/) ([data file for this analysis](https://mfr.osf.io/render?url=https%3A%2F%2Fosf.io%2F9cahb%2Fdownload)). This is data from an experimental study testing how experiencing power (or powerlessness) affects one's ability to take others' perspective . 

The original research question (Does feeling powerful or powerless change how much people take others' perspective?) is answered simply by comparing the two experimental groups (powerful vs. powerless) on the perspective-taking measure, with a t-test. This analysis generated a null result. 
 
In this analysis we are going to analyze the text data (essays wrote by participants about their experience of being powerful or powerless) to explore two additional questions: 

1. In what contexts did people experience power/powerlessness? Did they write about feeling powerful or powerless at the workplace? In school? With their families or friends? We will use topic modeling to extract the topics in people's essays for this purpose. 

2. Do power(or powerlessness) experienced in different contexts have different effects on perspective-taking? We will categorize participants based on what context (topic) they wrote about, and test whether the difference between the powerful vs. powerless groups changes between these categories using regression analysis. 

If you want to know more about the predictor and outcome variables, check out the "About the data" page.