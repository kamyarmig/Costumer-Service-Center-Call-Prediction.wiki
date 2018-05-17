We thought turning the problem into a classification problem would allow for a better interpretation of how well the model is performing. We turn number of Calls to four different classes: low (1,5), medium (5,10), high (10,25) and extraordinary (25,250). Basically we can find optimum operators to help over the phone by outcome of classification.
You can see the histogram in the following:
<a href="https://ibb.co/kht4iy"><img src="https://preview.ibb.co/eA6eGJ/pic9.jpg" alt="pic9" border="0"></a>
Then, we implemented Random Forest, Adaboost and SVM for this classification problem and hyper-tuned these models. You may look at the code for detailed explanation and results of hyper-tuning as well as classification reports, in the following you can see confusion matrix for each of these methods:
<a href="https://imgbb.com/"><img src="https://image.ibb.co/grsQqd/pic10.jpg" alt="pic10" border="0"></a>

<a href="https://imgbb.com/"><img src="https://image.ibb.co/gLks3y/pic11.jpg" alt="pic11" border="0"></a>

<a href="https://imgbb.com/"><img src="https://image.ibb.co/c0xN3y/pic12.jpg" alt="pic12" border="0"></a>
It can be seen that Random Forest outperforms two other methods here in terms of accuracy, recall and precision.