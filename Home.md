# Collaborative Filtering:    

           Collaborative Filtering is a technique used by Recommender Systems for making automatic predictions.
For example, In a Movie Recommendation System, we use collaborative filtering to recommend movies for a user by collecting ratings from many users. These recommendation systems predict what we could like in future based on our behavior patterns.

Here, we are going to discuss about different types of collaborative filtering methods.

## Types of collaborative filtering techniques:

              1. Memory-Based model
              2. Model-Based approach
              3. Hybrid approach

# 1. Memory-Based Model:
Memory-Based Collaborative Filtering approaches can be divided into two main sections:
User based filtering and Item based filtering.

## User-based vs Item-based:


A user based filtering takes a particular user, find users that are similar to particular user based on similarity of ratings, and recommend items that those similar users liked. 
In contrast, item based filtering will take an item, find users who liked that item, and find other items that those users or similar users also liked. It takes items and outputs other items as recommendations.

In more general sense, user based collaborative filtering predicts that users who are similar to particular user are liked/similar and item-based filtering predicts that users who liked one item are liked/similar.

## Traditional Similarity Calculation Methods:
At present, the well-known similarity calculation methods in collaborative filtering field mainly are cosine similarity calculation method and Pearson correlation similarity calculation method.

Assume User set U={u1,u2,…, um}, 
       Item set I={i1,i2,…,in}.

## Cosine Similarity Calculation Method:

The ratings of user A and user U can be regarded as the two vectors in the n-dimensional vector space, so similarity between the two users can be calculated by the cosine of the angle between the two n-dimensional vectors. 

The computing equation of cosine similarity is as follow:


 
![](https://cdn-images-1.medium.com/max/800/1*FjjcEChVVgb8fvUCVUL2mQ.png)



## Correlation Similarity Calculation Method:

That cosine similarity calculation method does not take account of user's rating scale. For example, the average rating of user A is 4, and the average rating of user B is 3, if both of them rate the same item C with 4, but it cannot tell that user a and user b like item C the same. 

So the adjusted similarity calculation method computes similarity by subtracting the user's average rating value based on cosine similarity calculation method. 

The calculation equation is as follow:



![](https://cdn-images-1.medium.com/max/800/1*qCdw27XS0Q9shX4-0pJ96w.png)






### Analysis of Traditional Similarity Calculation Methods:

Overall, the above two methods calculate the similarity between two users making use of users' rating information.
Cosine Similarity regards the two different user's ratings as two n-dimensional vectors, and then computes the cosine of the angle between two vectors, but it ignores the user's ratings scales affecting similarity calculation.

To overcome the shortage, Correlation Similarity subtracts the user's average rating to obviate the users' rating scale affecting similarity calculation. Besides, using users' ratings over common items makes evaluation of user similarity more reasonable.

But in practice common rating items between pairs of users are relatively rare, which makes the correlation similarity calculation method inaccurate. In addition, some literature suggest filling missing values to relieve the rating sparsity, but filling missing value artificially instead of mining user-rating information comprehensively to solve the data sparsity is also unwise.


# Disadvantage of Memory-based model:

As no training or optimization is involved, this is an easy to use approach. But its performance decreases when we have sparse data which hinders scalability of this approach for most of the real-world problems.

# Challenges in Collaborative Filtering:

As the wide applications of collaborative filtering algorithms, three major challenges gradually caught more and more attention: 

            1. cold start 
            2. sparsity of rating data 
            3. scalability of algorithm. 

Item-based collaborative filtering algorithm, which solved the user-based “cold start” problem and improved the scalability of the recommendation algorithm, but failed to solve the data sparsity problem.


## 1.Cold start Problem:


As collaborative filtering methods recommend items based on user's past preferences, new users will need to rate sufficient number of items to enable the system to capture their preferences accurately and thus provides reliable recommendations.

Similarly, new items also have the same problem. When new items are added to the system, they need to be rated by a substantial number of users before they could be recommended to users who have similar tastes to the ones who rated them.


## 2. Data sparsity:


In practice, many commercial recommender systems are based on large dataset. As a result, the user-item matrix used for collaborative filtering could be extremely large and sparse, which brings about the challenges in the performances of the recommendation.

## 3.Scalability:

As the numbers of users and items grow, traditional CF algorithms will suffer serious scalability problems.

For example, with tens of millions of customers O(M) and millions of items  O(N), a CF algorithm with the complexity of  n is already too large.

As well, many systems need to react immediately to online requirements and make recommendations for all users regardless of their purchases and ratings history, which demands a higher scalability of a CF system. Large web companies such as Twitter use clusters of machines to scale recommendations for their millions of users, with most computations happening in very large memory machines.

