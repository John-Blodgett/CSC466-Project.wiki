## Sprint 3 Scrum Meeting - 05/24/21

List of Attendees - John Blodgett, Harshit Mittal, Shubham Sengar

Scrum Master - Shubham Sengar

Agenda: Sprint 3 standup meeting
* In this meeting we plan on verifying our progress over the past 2 sprints and focusing on how to finish the project
* We will be discussing model training and what we need to do in order to perform model training


Notes:
* With processing, exploratory analysis, and single model creation/tuning done, we want to be able to branch into more models
* Discussed which models to incorporate and assigned them to various people (including KNN, MLP, DecisionTrees, RandomForests, GradientBoosting, and another wild card)
* Discussed how to incorporate file data in models
* * 256 bytes, too many columns if expanded; decided to perform dimensionality reduction
* * Decided upon PCA
* Would finally like to choose a model and work further upon that
* * All really busy coming weeks, but whoever’s free can start working on it

Tasks: PCA, train different types of classifiers, finally model training

<br>

## Sprint 3 Scrum Meeting - 06/01/21

List of Attendees - John Blodgett, Harshit Mittal, Shubham Sengar

Scrum Master - Shubham Sengar

Agenda: Sprint 3 status meeting
* In this meeting we will be going over how much we have accomplished since the standup meeting, and what tasks are lagging behind and which have been done
* We will discuss how to finalize a model, as well as what is required on the report

Notes:
* Everyone had their respective models done
* PCA was completed, and some features were scaled - resulting in huge accuracy increases in KNN and MLP
* All models seemed to approach the same accuracy, decided to ultimately pick KNN
* Needed to perform a little more hyperparameter tuning with finalized model, and finally trim features to exclude non significant ones
* After model is done, should provide some insights into how well our model is doing and what it tells us about the nature and security of hash algorithms
* Also needed to write report- everyone contributes as they see fit

Tasks: Collate all our results into Colab, finalize the model and provide insights/knowledge gained, write report

<br>

## Sprint 3 Scrum Meeting - 06/04/21

List of Attendees - John Blodgett, Harshit Mittal, Shubham Sengar

Scrum Master - Shubham Sengar

Agenda: Sprint 3/Project final reflection meeting
* In this meeting we will be presenting our project and results
* Perform a final reflection on project as well as discuss future work

Notes:
* Reflection: a bit dismayed at the lack of consequential, complex results, but we thought we did a decent job overall
* Future work - more data, investigate the columns our final model says are significant, nlp methods?, can our model be used to judge whether an algorithm is good enough?


