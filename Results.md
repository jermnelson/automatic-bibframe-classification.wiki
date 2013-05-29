## Results
While the unit test
helped in describing and coding the steps to run a classification workflow on 
the BIBFRAME Creative Work, scaling to use a full Redis Datastore involved using
Redis to store the BIBFRAME entities as well as the using Redis bit operations for
to store the a generated features list, vectors, and training matrix that are all
needed by the Na&#239;ve Bayes approach for classification as explained and code
samples adopted from Peter Harrington's *Machine Learning in Action* book. 
(Harrington, 2012)  His approach was acceptable for small collection of MARC21 and
RDF records in the test collection but needs to modified to classify an entire
collection of MARC21 and RDF records as BIBFRAME Creative Work entities.

### Results using *Pride and Prejudice*  MARC21 Record Collection
From the 1x MARC21 records extracted from Colorado College's catalog of
MARC21 records, a generated list of title and author terms for each record
was created using pymarc's title and author methods. Each term in the author  
and title strings were parsed with punctuation removed and turned into lower
case. 

For both the *Pride and Prejudice* and *Moby Dick* Creative Work identification
testing, the initial results were encouraging when using either the redisbayes Python
library or with using the custom Naive Bayes Python code. For closely related title-author
strings, "pride prejudice", or "pride prejudice jane austen" returned the correct 
classification. Other title-author strings from other works by the Jane Austen, like 
"jane austen emma" were classified correctly as not being an example of 
**Pride and Prejudice**. There were significant issues when even one term was common with 
work that not had been explicitly included in the initial training set. For example, the 
title-author string for Emily Brote's **Jane Eyre**, resulted in a false match or classification
of this **Jane Eyre** work as belonging to the **Pride and Prejudice** Creative Work.
This is likely due to the small size of negative sample in the training set.  
