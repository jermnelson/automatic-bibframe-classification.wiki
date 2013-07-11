## Introduction
During the development of the Redis Library Services Platform, an open-source
NoSQL bibliographic datastore and HTML5 app environment, information harvested from 
Colorado College MARC21 records was used to populate a Redis key-value store organized  
with the Library of Congress's Linked Data-based BIBFRAME model. The Redis Library
Services Platform uses the BIBFRAME (BIBFRAME.org, 2013) model to assist in  
automatic classification of Creative Works extracted from MARC21 records. 
The MARC21-to-BIBFRAME mapping is the most developed so far in the trial 
implementations of BIBFRAME systems but does not
offer any automatic classification tools. A core design consideration of the Redis
Library Services Platform is assisting catalogers in 
ingesting and describing the semantics of the increasing large volumes of 
gray literature, datasets, blog posts, tweets, and other non-traditional objects as
either Creative Works or augmenting Annotations for   
born-digital artifacts the modern library catalog.
This paper explores the use of a type of machine learning technique in the catalog 
tools being actively in the Redis Library Services Platform.

Following a similar strategy as used by 
OCLC's (Hickey, O'Neill, Toves, 2002) in their experiments with classifying OCLC's
MARC collection into FRBR Work entities, MARC21 records were classified as 
either a new or an existing BIBFRAME Creative Work based on author terms
from the MARC 100, 110, or 111 fields accompanied with title terms extracted from the 
MARC 245 field's a and b subfields. In addition, using a MARC21-to-BIBFRAME mapping for
specific types of a BIBFRAME Creative Works, each MARC21 record was classified as
either a BIBFRAME MovingImage or Book subclass of Creative Work. 

The first iteration of the Redis Library Services Platform uses a simple algorithm, or
sequence of simple executable statements, to distinguish between different Creative 
Works with information extracted from different record sources, including MARC21 records,
MODS records, and RDF metadata. In the first step of the algorithm, 
the most common English words such as "a", "an", "the", also called stop-words, were removed 
from the list made-up of the title and author terms.
The second step was search the existing author and title
terms and if those terms matched all of the author and title terms
from the MARC record and the Creative Work subclasses were the same, the 
Creative Work was assumed to be identical.  
This strategy had its problems,
particularly in edge cases like the example of Rudyard Kipling's poem *If*, and for 
MARC21 records with Anonymous as an author. Even with these problems, Creative Works
were only duplicated in less than .01 percent when ingested. 

This proportion seemed low. In the sample records Colorado College's collection,
an exploration of bibliographic Redis datastore
showed that the simple matching approach 
was somewhat unsatisfactory in that many of the more well known BIBFRAME Creative 
Works were not being classified accurately with the correct Creative Work
or that there were too many duplicated Creative Works.  

In computer science's machine learning field, there are classification 
algorithms that seem like good candidates for improving the accuracy
of the BIBFRAME Creative Work identification and proper classification.
One of these approaches, based on using conditional probability, is called
na&iuml;ve Bayes. In na&iuml;ve Bayes' probability, the occurrence of pre-existing
conditions impacts the probability of assigning a class or category 
to information from a data source like a MARC, MODS, or RDF record. 

Using the open-source Python module pymarc(Summers, 2013), 
a list of title and author terms was generated for each MARC21 
record.
Each record was assigned a Boolean value based on if the record should be considered
a member of the principle Creative Work. While the BIBFRAME Creative Work does differ
from the FRBR Work as conceived in RDA, a record was assigned True if it matched both 
the authorized title and author and if its BIBFRAME class was a Book. 
This list of Boolean True and False values 
was manually generated for the two MARC21 records collections providing a training 
dataset for the na&iuml;ve Bayes Work Classifier. 

Unit tests for individual methods and functions in the na&iuml;ve Bayes Work Classifier
code asserted if the specific Work Classifier code classified correctly an arbitrary list of
title/author terms as being either the same Creative Work Book as the 
of Book being tested. These tests allowed for various na&iuml;ve Bayes
versions of na&iuml;ve Bayes Work Classifier including a version based on code snippets from a machine learning
introductory text (Harrington, 2012) and existing 
Bayes python module(Tunney, 2012) that uses Redis data-primitives for the computing the
conditional probability that an arbitrary MovingImage's or Book's author and title terms
match the principle Book. Further testing with more robust implementation of the 
na&iuml;ve Bayes is scikit-learn(scikit-learn.org, 2013) was put off until the next iteration of the Redis 
Library Services Platform. Finally, adjustments were made in
both the original custom code as well as in the general strategy of improving the training collection
in order to improve
the classification ability of the na&iuml;ve Bayes Work Classifier.  
