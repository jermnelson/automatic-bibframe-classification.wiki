## BIBFRAME and the Redis Library Services Platform 
The new BIBFRAME LinkedData model, along with the Schema.org, MARC21
Microdata, FRBR and more recently RDA, describe relationships between more 
general bibliographic groupings of information about resources into a "Work" or
"CreativeWork" along with more specific groupings related to a physical or 
electronic instance or items. This is separation between general and the specific
properties of resources is made explicit in a report on representing MARC 
data in the BIBFRAME model:

   "In a web-scale world, it is imperative to be able to cite library data in 
   a way that not only differentiates the conceptual work (a title and author)
   from the physical details about that work's manifestation (page numbers, 
   whether it has illustrations) but also clearly identifies entities involved
   in the creation of a resource (authors, publishers) and the concepts
   (subjects) associated with a resource." (Miller, et. al, 2012)
   
In LinkedData RDF graph models, at its most basic, assertions about
statements between objects are represented as subject-verb-object triples. 
In the Redis Library Services Platform, triples are decomposed into
a collection of keys that are associated by a key naming convention.
An individual entity key in the entity's key collection directly supports 
the triple statement either directly through its stored value, or through 
an associated key to another BIBFRAME entity. These keys can then
retrieve the textual properties of the entity or references to other either 
internal to the platform or external and existing on the network, as would 
be expected in a LinkedData platform. 

For example, Jane Austen's
Pride and Prejudice uses multiple Redis keys that are grouped together based
on the name and structure of the Redis key. If the base Pride and Prejudice 
key something like **bf:Work:456**, then other Redis keys that associated more
information to this Creative Work would follow this pattern for other Redis 
keys like:

**bf:Work:256:title**, **bf:Work:256:hasAnnotation**, and 
**bf:Work:256:Instances**.  
  
In the BIBFRAME model, fields in MARC21 are mapped to the Work, 
Instance, Annotation, and Authority classes properties. (BIBFRAME.org, 2013)
This mapping is used as the bases for classifying resources as either a new 
Creative Work or as already existing Creative Work. While there is disagreement 
about the ability for BIBFRAME's CreativeWork to accurate conceive and record
effectively all of the relationships between entities, 
for the Redis Library Services Platform, the design was to use the BIBFRAME
model as a guideline for establishing a Redis key naming structure.    
This Redis key-naming structure allows for easy integration with other 
semantic web standards and practices like RDF, while still storing and 
publishing a collection of keys that are mapped to simple data structures 
that store references  to other entities through de-referenced URIs as well
as other standard identifiers like ISBN, ISSN, LCCN, or OCLC ids. 

Redis also allows for storing simple string or textual data about the 
resource supporting the suggestions of the W3C Working draft on 
Representing RDF content model (W3C, 2011). Redis can support storing content
in any of three Content sub-classes which is data encoded in Base64 binary, Text 
(as Unicode), and as XML. All three Content  classes can be stored in Redis either 
natively or using Python modules for encoding/decoding and mark-up. For this
paper, only the Text content model is used, although using Base64 or XML may
be used in future classification, modeling, and bibliographic resource 
management.  

