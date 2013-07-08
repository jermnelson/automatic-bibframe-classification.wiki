## Introduction
During the development of the Redis Library Services Platform, a new NoSQL
bibliographic datastore and HTML5 app environment, information harvested from 
Colorado College MARC21 records was used to populated a key-value store based 
upon the Library of Congress's LinkedData-based BIBFRAME model. The Redis Library
Services Platform uses BIBFRAME (Bibframe.org, 2013) model to assist in  
automatic classification of Creative Works in MARC21 records. The MARC21-to-BIBFRAME 
mapping is the most developed so far in the trial implementations of BIBFRAME systems 
but does not offer any automatic classification tools for assisting catalogers in 
ingesting and describing the increasing large volumes of born-digital artifacts, including
blog posts, tweets, and other non-traditional objects, in the modern library catalog.
This paper explores the use of a type of machine learning technique in the catalog 
tools in the Redis Library Services Platform.

Following a similar strategy as used by 
OCLC's (Hickey, O'Neill, Toves, 2002) in their experiments with classifying OCLC's
MARC collection into FRBR Work entities, MARC21 records were classified as 
either a new or an existing BIBFRAME Creative Work based on an author
from the MARC 100, 110, or 111 fields accompanied with the title extracted from the 
MARC 245's a and b subfields. In addition, using a MARC21-to-BIBFRAME mapping for
specific types of a BIBFRAME Creative Works, each MARC21 record was classified as
either a BIBFRAME MovingImage or Book. 

The first iteration of the Redis Library Services Platform used a simple algorithm, or
a sequence of simple executable statments, to distingish between different Creative 
Works from information extracted from different record sources, including MARC21 records,
MODS records, and RDF metadata. In the first step of the algorithm, 
the most common English stop-words were removed from a list comprised of terms from
the title and author words. The second step was search the existing author and title
terms and if those terms matched all of the author and title terms
from the MARC record, the Creative Work was assumed to be the same.  
This strategy had its problems,
particularly in edge cases like the example of Rudyard Kipling's poem *If*, and for 
MARC21 records with Anonymous as an author. Even with these problems, Creative Works
were only duplicated in less than .01 percent when ingested. 

This proportion seemed low. In the sample records Colorado College's collection,
an exploration of bibliographic Redis datastore
showed that the simple matching approach 
was somewhat unsatisfactory in that many of the BIBFRAME Instances were not being 
classified accurately with the correct Creative Work or that there were too many 
duplicated Creative Works.  

In computer science's machine learning field, there are classification 
algorithms that seem like good candidates for improving the accuracy
of the BIBFRAME Creative Work identification and proper classification.
One of these approaches, based on using conditional probability, is called
na&iuml;ve Bayes. In na&iuml;ve Bayes' probability, the occurrence of pre-existing
conditions impacts the probability of assigning a class or category 
to information from a data source like a MARC, MODS, or RDF record. 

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
version of na&iuml;ve Bayes Work Classifier based on code snippets from a machine learning
introductory text (Harrington, 2012), its results were then compared to an existing 
Bayes python module that used Redis in its back-end. Finally, adjustments were made in
both the original custom code as well as in the general strategy training to improve
the classification ability of the na&iuml;ve Bayes Work Classifier.  

[pymarc]: https://github.com/edsu/pymarc
