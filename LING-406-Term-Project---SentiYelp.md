___
###Abstract  
Online reviews have been an important source for users to select products or service providers. Yelp is one of the most popular websites for customers to review, including both text of opinion and stars rating. The 2015 Yelp Dataset Challenge provided 1.6M reviews and 500K tips by 366K users for 61K businesses, 481K business attributes, e.g., hours, parking availability, ambience and etc. This project aims to predict the rating from the review text and extract opinion from the text, using different machine learning method including naive bayes, logistic regression and Hierarchical softmax. Hierarchical softmax using Google Word2Vec shows great power in sentiment analysis.   

___
###Data  
SentiYelp collects 1.6M reviews with ratings. The business attributes of the reviews are also collected from the business attributes dataset. Reviews are in pure text format and ratings range from 1 to 5. SentiYelp set 1-3 as 0, indicating negative sentiment, while 4-5 as 1, indication positive sentiment.  

___
### Naive Bayes
##### Method

##### Analysis  
![](https://raw.githubusercontent.com/sidewallme/YelpChallenge2015/master/images/wordCloud.png)
___
### Hierarchical softmax (skip-gram)  
Word2vec, published by Google in 2013, is a neural network implementation that learns distributed representations for words. It produces word vectors with intriguing characteristics. Words with similar meanings appear in clusters, and clusters are spaced such that some word relationships, such as analogies, can be reproduced using vector math. distributed word vectors.  

___
### Result  

___
### Analysis  

___
### Future Work  

___
### Reference  