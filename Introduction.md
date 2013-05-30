## Introduction
During the development of the Redis Library Services Platform, a new NoSQL
bibliographic datastore and HTML5 app environment, information harvested from 
Colorado College MARC21 records was used to populated a key-value store based 
upon the the Library of Congress's LinkedData-based BIBFRAME model.

Following a similar strategy as used by 
OCLC's (Hickey, O'Neill, Toves, 2002) in their experiments with classifying OCLC's
MARC collection into FRBR Work entities, MARC21 records were classified as 
either a new or an existing BIBFRAME Creative Work based on an author
from the MARC 100, 110, or 111 fields accompanied with the title extracted from the 
MARC 245's a and b subfields. 

In the first iteration of the Redis Library Services Platform, a simple algorithm
was used that after removing the most common English stop-words from the
set of terms made-up of the title and author words, if these fields matched all of the
from the MARC record, the Creative Work was assumed to be the same and the MARC 
record's information was mapped to new BIBFRAME Instance. This strategy had its issues,
particularly in edge cases like the example of Rudyard Kipling's poem *If*, and for 
MARC21 records with Anonymous as an author. Even with these problems, Creative Works
were only duplicated in less than .01 percent when ingested. 

This proportion seemed low; however, for Colorado College's collection, exploration of
the Redis datastore showed that for the most part, the simple matching approach 
was somewhat unsatisfactory in that many of the BIBFRAME Instances were not being 
classified accurately with the correct Creative Work or that there were too many 
duplicated Creative Works.  

In computer science's machine learning field, there are other classification 
algorithms, that seem like good candidates for improving the accuracy
of the BIBFRAME Creative Work identification and proper classification.
One of these approaches, based on using conditional probability, is called
na&iuml;ve Bayes. In na&iuml;ve Bayes's probability, the occurrence of pre-existing
conditions impacts the probability of assigning a class or category to 
to information from a data source like a MARC record. 

The general experimental approach taken in the paper was to select two Works 
with multiple representations in different editions, translations, adaptations,
media, and then create a small sample of MARC records to represent those 
different facets along with Creative Works that do not have a direct association
to the principle Creative Work. The Creative Works selected were Jane Austen's 
*Pride and Prejudice*, and Herman Melville's  *Moby Dick*. The "Pride and 
Prejudice" collection of MARC records numbered 30 MARC21 records while the "Moby
Dick" collection contained 22 MARC21 records. Both collections were selected 
from Colorado College's catalog of MARC21 records. 

Using the open-source Python module developed by Ed Summers called [pymarc][pymarc], 
for each collection of MARC21 records a list of terms was generated for each MARC21 
record that included the title and author.
Each record was assigned a Boolean value based on if the record should be considered
a member of the principle Creative Work. While the BIBFRAME Creative Work does differ
from the FRBR Work as conceived in RDA, a record was assigned True if it matched both 
the authorized title and author and if the RDA Carrier type for the record was matched
to either a printed or electronic book. This list of Boolean True and False values 
was manually generated for the two MARC21 records collections that provided a training 
set to the n&iuml;ive Bayes Work Classifier. 

Testing the n&iuml;ive Bayes Work Classifier involved both unit tests for individual 
methods and functions in the code as well as higher level tests for seeing if the 
Work Classifier properly classified an arbitrary list of title/author terms as either
being a member of the principle Creative Work's class or not. After testing with a
version of na&iuml;ve Bayes Work Classifier using code snippets from a machine learning
introductory text (Harrington, 2012), its results were then compared to an existing 
Bayes python module that used Redis in its back-end. Finally, adjustments were made in
both the original custom code as well as in the general strategy training to improve
the classification ability of the na&iuml;ve Bayes Work Classifier.  

[pymarc]: https://github.com/edsu/pymarc
