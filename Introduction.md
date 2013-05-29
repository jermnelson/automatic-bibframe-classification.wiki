## Introduction
During the development of the Redis Library Services Platform, a new NoSQL
bibliographic datastore and HTML5 app environment, information harvested from 
Colorado College MARC21 records was used to populated a key-value store based 
upon the the Library of Congress's LinkedData-based BIBFRAME model.

Following a similar strategy as used by 
OCLC's (Hickey, O'Neill, Toves, 2002) in their experiments with classifying OCLC's
MARC collection into FRBR Work entities, MARC21 records were classified as 
either a new or an existing BIBFRAME Creative Work based on an author
from the MARC 100 field accompanying with the title from the MARC 245 and related
title fields. 

In the first iteration of the Redis Library Services Platform, a simple algorithm
was used that after removing the most common English stop-words from the
set of terms made-up of the title and author words, if these fields matched all of the
from the MARC record, the Creative Work was assumed to be the same and the MARC 
record's information was mapped to new BIBFRAME Instance. This strategy had its issues,
particularly in edge cases like the example of Rudolph Kipling's book It, and for 
MARC21 records with Anonymous as an author. Even with these problems, Creative Works
were only duplicated in less than .01 percent when ingested. 

This proportion seemed low; however, for Colorado College's collection, exploration of
the Redis datastore showed that for the most part, the simple decision tree approach 
was somewhat unsatisfactory in that many of the BIBFRAME Instances were not being 
classified accurately with the correct Creative Work and that existed with too many 
duplicated Creative Works.  

There exist other classification algorithms, primarily used in the machine learning 
field, that seem like good candidates for improving the accuracy of the BIBFRAME 
Creative Work identification and proper classification. One of these approaches is 
based on using conditional probability approach called na&iuml;ve Bayes. In na&iuml;ve 
Bayes's probability, the occurrence of pre-existing conditions impacts the probability of
assigning a class to something like a MARC record. 

The general experimental approach taken in the paper was to select two Works with 
multiple representations in different editions, translations, adaptations, and media
and create a small sample of MARC records that represent those different facets,
including Creative Works with no relation to the principle Creative Work. The Creative
Works selected were Jane Austen's "Pride and Prejudice", and Herman Melville's 
"Moby Dick". The "Pride and Prejudice" collection of MARC records numbered 19 MARC
records while the "Moby Dick" collection numbered 22 MARC records, both collections were
selected from Colorado College's MARC21 records. 

Using the open-source Python module developed by Ed Summers called [pymarc][pymarc] 
to parse each collection of MARC21 records,
a list of terms was initially created that included the title and
author. Each record was assigned either Truth value if it matched both the title and 
author, with all of the MARC records providing a training set to the Naive Bayes
Work Classifier. 

[pymarc]: https://github.com/edsu/pymarc
