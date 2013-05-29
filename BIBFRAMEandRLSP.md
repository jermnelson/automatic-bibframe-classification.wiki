## BIBFRAME and the Redis Library Services Platform 
The new BIBFRAME LinkedData model, along with the Schema.org, MARC21
Microdata, FRBR and more recently RDA, describe relationships between more 
general bibliographic groupings of information about resources into a "Work" or
"CreativeWork" along with more specific groupings related to a physical or 
electronic instance or items. This is separation between general and the specific
properties of resources is made explicit by Sally McClummn in her report on 
representing MARC data in what eventually became the BIBFRAME model:

   "In a web-scale world, it is imperative to be able to cite library data in 
   a way that not only differentiates the conceptual work (a title and author)
   from the physical details about that work's manifestation (page numbers, 
   whether it has illustrations) but also clearly identifies entities involved
   in the creation of a resource (authors, publishers) and the concepts
   (subjects) associated with a resource." (Miller, et. al, 2012)
   
In LinkedData RDF graph models, at its most basic, are assertions about
statements between objects represented as triples. In the Redis Library
Services Platform, triples are decomposed into a collection of keys that 
are associated by a key naming convention. An individual's entity key in 
the entity's key collection, directly supports the triple statement either
directly through its stored value, or through an associated key to another
BIBFRAME entity.
  
In the current BIBFRAME model, fields in MARC21 are mapped to the Work, 
Instance, Annotation, and Authority classes properties. (BIBFRAME.org, 2013)
This mapping is used as the bases for classifying resources as either a new 
Work or as already existing work. While there is disagreement about the 
applicability of BIBFRAME's CreativeWork to accurate conceive the relationships
between entities, for the Redis Library Services Platform we use the BIBFRAME
model as a guideline for establishing a Redis key naming structure. These key
that then can
retrieve the textual properties of the entity or references to other either 
internal to the platform or external and existing on the network, as would 
be expected in a LinkedData platform. 
   
This Redis key-naming structure allows for easy integration with other 
semantic web standards and practices like RDF, while still storing and 
publishing a collection of keys that are mapped to simple data structures 
that store references  to other entities through de-referenced URIs as well
as other standard identifiers like ISBN, ISSN, LCCN, or OCLC ids. 

Redis also allows for storing simple string or textual data about the 
resource supporting the suggestions of the W3C Working draft on 
Representing RDF content model (W3C, 2011). Redis can support storing content
in either of three Content sub-classes of data encoded in Base64 binary, Text (as
Unicode), and as XML. All three Content classes can be stored in Redis either 
natively or using Python modules for encoding/decoding and mark-up. For this
paper, only the Text content model is used, although using Base64 or XML may
be used in future classification, modeling, and bibliographic resource 
management.  

