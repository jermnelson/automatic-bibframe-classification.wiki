### Results using *Pride and Prejudice*  MARC21 Record Collection
From the 30 MARC21 records extracted from Colorado College's catalog of
MARC21 records, a generated list of title and author terms for each record
was created using pymarc's title and author methods as illustrated in table 1. 
Each term in the author and title strings were parsed with punctuation removed
and the term transformed into lowercase.

For both the *Pride and Prejudice* and *Moby Dick* Creative Work identification
testing, the initial results were encouraging when using either the redisbayes Python
library or with using the custom na&iuml;ve Bayes Python code. For closely related title-author
strings, "pride prejudice", or "pride prejudice jane austen" returned the correct 
classification. Other title-author strings from other works by the Jane Austen, like 
"jane austen emma" were classified correctly as not being an example of 
*Pride and Prejudice*. There were significant issues when even one term was common with 
work that not had been explicitly included in the initial training set. For example, the 
title-author string for Charlotte Bront&#235;'s *Jane Eyre*, resulted in a false match or 
classification of this *Jane Eyre* creative work 
as belonging to the *Pride and Prejudice* Creative Work.
This is likely due to the small size of negative sample in the training set. 

The results for the following list of title/author tokens were taken from the unit tests for 
each of the *Pride and Prejudice* and *Moby Dick* MARC21 record collections:

<table>
 <thead>
  <tr>
   <th>Title and Author Token List</th>
   <th>Result from <i>Pride and Prejudice</i> Work Classifiers</th>
   <th>Result from <i>Moby Dick</i> Work Classifiers</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>["pride" "prejudice" "jane" "austen"]</td>
   <td>True</td>
   <td>False</td>
  </tr>
  <tr>
   <td>["infinite" "jest" "david" "foster" "wallace"]</td>
   <td>False</td>
   <td>False</td>
  </tr>
  <tr>
   <td>["moby" "dick" "herman" "melville" "1841" "1891"]</td>
   <td>False</td>
   <td>True</td> 
  </tr>
  <tr>
   <td>["jane" "eyre" "emily" "bronte"]</td>
   <td>True</td>
   <td>False</td>
  </tr>
 </tbody>
</table>
