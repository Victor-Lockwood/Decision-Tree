# Decision Trees

## Implementation Details
This implementation loads the training, dev and test discretized datasets into three separate pandas dataframes.  I used the dev dataset while I was building up the 
implementation since it's small and easy to manage and can provide smaller outputs through the notebook to show each piece works, but actual training took place using the training dataset.  
I first built up the functions leading up to the generation of a decision tree, starting with calculations for information gain for the whole dataset and for each feature, calculations of 
Gini for the whole dataset and each feature, and feature selection based on these values.  I then define node classes, Node, InternalNode and LeafNode, the latter two extending Node.  Then, 
I have the decision tree construction method, which follows the ID3 algorithm described in the slides.  If I were to do this again, I would find a better way to keep track of the original dataset, 
as right now you have to pass the training set in twice (once as the partition of the current node and again as a reference to the full set), which is awkward for anyone using it.  I then have a 
visualization builder that makes use of treelib which I didn't use much, but was handy for debugging.  Then, I have methods that make a decision based on the current node and dataset row and 
another to classify a given set based on a specified tree (making use of the $make_decision$ method), which returns a dataframe with columns 'Actual Label' and 'Classified Label'.  That result 
is fed into another method that calculates confusion matrix statistics and returns them as a dictionary of statistic-name and statistic value pairs.  I have a final method that classifies a dataset by 
labeling every row as the majority in order to compare a tree from a baseline it should always perform better than.

## Tuning
In the final decision tree generator that uses tuning, the user specifies whether they want to use recall,
precision, specificity or false alarm to determine the tree to be used. Two trees are generated using the
training set - one that used feature selection using Gini and another that uses information gain. The trees
are used to classify the dev set, and confusion matrix statistics are calculated for each. The root of the
tree with the better statistic is returned. If the selected statistic is equal for both, the next statistic is
checked. If all are equal, a coin flip is performed to return one of the two randomly.
Classification had better metrics across the board
when using information gain, even though Gini performed better on the dev set.

## Scikit
The best performing informativeness metric in the scikit notebook was recall at 0.97. My best recall
was from the information gain tree at 0.88.  The scikit notebook makes use of non-categorical values - it likely categorizes them on its own, which
I did not do. It looks like it may be using pure entropy values instead of
information gain as selection criteria as well (it could be using information gain
behind the scenes). Its tuning takes max depth into account, so it has a few more options to test on when
determining the best metric to use, and it determined that a max depth of 24 while using entropy was the
best way to go.

My guess is that scikit does some normalization on its own in order to categorize the data, and likely
used a similar technique described by the assignment description, which used z-scores. If this is the case,
then feeding the normalized data ends up with the same z-score values as the normalized set does, and I
would argue then that the raw data should be used instead of the normalized data since it means threshold
labels on the visualization will be more informative to the end user.
