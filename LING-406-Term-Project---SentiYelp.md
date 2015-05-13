___
###Abstract  
Online reviews have been an important source for users to select products or service providers. Yelp is one of the most popular websites for customers to review, including both text of opinion and stars rating. The 2015 Yelp Dataset Challenge provided 1.6M reviews and 500K tips by 366K users for 61K businesses, 481K business attributes, e.g., hours, parking availability, ambience and etc. This project aims to predict the rating from the review text and extract opinion from the text, using different machine learning method including naive bayes, logistic regression and Hierarchical softmax. Hierarchical softmax using Google Word2Vec shows great power in sentiment analysis.   

___
###Data  
SentiYelp collects 1.6M reviews with ratings. The business attributes of the reviews are also collected from the business attributes dataset. Reviews are in pure text format and ratings range from 1 to 5. 
##### Pre-processing  
SentiYelp set 1-3 as 0, indicating negative sentiment, while 4-5 as 1, indication positive sentiment. For each review, all the stop words will be removed. Each sentence will be represented by a sequence of words [w_1, w_2, w_3 ... w_n]  
##### Training and Testing  
There are totally 1569264 yelp reviews in our database, of which 523138 are negative reviews and 1046126 positive reviews. We split the data into two sets with a cutoff of 3/4. Training set consists of 1176947 reviews, and testing set consists of 392317 reviews. 392353 of the training reviews are negative reviews and the remaining are positive reviews. 130785 of the testing reviews are negative reviews and the remaining are positive review. So that the ratios of positive/negative reviews are the same in both training and testing.  

___
### Naive Bayes
##### Method  
###### Bag of all words
We use Bag of Words Method to represent a review as a vector of word frequencies.  
The result of simply using bag of all words is of accuracy 0.54498  

The frequentest word in positive review are  
    
    (u'good', 630410), (u'place', 594577), (u'food', 582533), (u'great', 480209), (u'like', 468439), (u'one', 418360), (u'get', 412902), (u'time', 373649), (u'service', 364439), (u'go', 345009)  
The frequentest word in negative review are  

    (u'good', 317379), (u'food', 296661), (u'place', 295586), (u'great', 239369), (u'like', 235237), (u'one', 210150), (u'get', 208836), (u'time', 188772), (u'service', 180765), (u'go', 173233)  

###### Pipelining (Tfidf + Kselect + MultinomialNB)  
Tf–idf, short for term frequency–inverse document frequency, is a numerical statistic that is intended to reflect how important a word is to a document in a collection or corpus [1]. A high weight in tf–idf is reached by a high term frequency (in the given document) and a low document frequency of the term in the whole collection of documents; the weights hence tend to filter out common terms. Since the ratio inside the idf's log function is always greater than or equal to 1, the value of idf (and tf-idf) is greater than or equal to 0. As a term appears in more documents, the ratio inside the logarithm approaches 1, bringing the idf and tf-idf closer to 0 [wiki]. Using Td-idf, we can represent the sentence using so-called key words, instead of bag of all possible words.  

Then the model selects features by computing chi-squared stats between each non-negative feature and class. This score can be used to select the n_features features with the highest values for the test chi-squared statistic from X, which must contain only non-negative features such as booleans or frequencies (e.g., term counts in document classification), relative to the classes.  

Accuracy of pipelining (Tfidf + Kselect + MultinomialNB) is as follows: 

|          | 100 | 500 | 1000 | 1500 | 2000 | 2500 | 3000 |
|----------|-----|-----|------|------|------|------|------|
| Accuracy |  0.7109   |  0.7794   |   0.8083   |   0.8181   |   0.8231   |   0.8262   |   0.8284   |

##### Analysis  

###### Most informative words in Naive Bayes model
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
[1] Rajaraman, A.; Ullman, J. D. (2011). "Data Mining". Mining of Massive Datasets (PDF). pp. 1–17. doi:10.1017/CBO9781139058452.002. ISBN 9781139058452.  