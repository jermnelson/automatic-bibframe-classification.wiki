## Bayes' Theorem with MARC21 
To understand the classification algorithm used in this experiment, a brief 
introduction to probability theory and Bayes' theorem will be useful.
Bayesian probability is a type of conditional probability that
allows for pre-existing conditions and logic to impact the calculation of the probability
that a unknown instance or observation belongs to one class or another. This approach is contrasted 
with frequency or classical probability where any pre-existing conditions are ignored
and all calculations and conclusions are restricted to the data itself. Bayes' theorem,
also called Bayes' rule or Bayes' law, was first proposed by an 18th century English
cleric named Thomas Bayes. The general equation for calculating these conditional probabilities
about an unknown event using Bayes' theorem is generally written as:

![Bayes' Theorem](bayes-theorem.jpg)

where p(c|x,y) is the probability of an unknown instance given an observation of a point x,y
and where p(x,y|c)p(c)/p(x,y) is the probability of observation
x,y given the unknown instance multiplied by the probability of the unknown
instance divided by the probability of the observation x,y. 

For this paper, Bayes' theorem was used to calculate the probabilities that an unknown
Creative Work Book is either an existing Book (in testing Jane Austen's *Pride and Prejudice*
and Herman Melville's *Moby Dick* were used) or a new Creative Work. This can be formalized
as the probability that a new Book or MovingImage is an existing Creative Work given a title
and author string from the MARC21 record. We would expect that most of the Creative Works in any
particular collection of MARC21 bibliographic records would not match this probability for the
creative work in question. So, for example, the Bayes' theorem equation for 
*Pride and Prejudice* would be as follows:

**p(c|x,y)** is the probability that a Creative Work is *Pride and Prejudice* given a title of
"Pride and Prejudice" and the author is Jane Austen.

**p(x,y|c)p(c)/p(x,y)** is the probability that title is "Pride and Prejudice" and author is 
"Jane Austen" given that the Book is *Pride and Prejudice*  multiplied by
the probability of a Creative Work all divided by the probability title is 
*Pride and Prejudice*. To simplify the calculations of these probabilities, the assumption of 
feature independence is a given. Under the feature independence assumption, each term in the 
title and author are statistically independent from each other.
While this na&iuml;ve assumption is most likely not true (i.e. the likelihood that 
the term **Pride** is likely higher in the presence of **Prejudice** in the creative work's title
than by chance alone), in practice this assumption works well for classification tasks. 
