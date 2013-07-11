## Hypothesis and Experiment Design
The general hypothesis of this bibliographic classification experiment is that
using a na&#239;ve Bayes algorithm would improve the classification of 
BIBFRAME Creative Works that originate from MARC21 records over the simple matching
method used in the first iteration of the Redis Library Services Platform.

The experiments themselves are based on a type of Agile software development
called Test-Driven Development or TDD. In TDD development, functional unit 
tests are created that primarily test the programming logic of the
na&#239;ve Bayes classifier. In this type of programming, the unit test 
is created first and then the developer incrementally adds implementation code until
the unit test passes all of the tests. This approach worked well in first developing 
the theory behind the na&#239;ve Bayes classifier and then creating the functional
code to implement this theory in the 
[Aristotle Library Apps](Nelson, 2013) 

Each of the two MARC21 record collection provide a training set for the
na&#239;ve Bayes classifier, and as part of the design, a truth 
value was assigned to each record based on if it was the primary Creative Work. 

The following table breaks some of the Records in the 
*Pride and Prejudice* MARC21 record set:

<table>
 <thead>
  <tr>
   <th>Record ID</th>
   <th>Title</th>
   <th>Author</th>
   <th>Tokenized terms</th>
   <th>Is primary *Pride and Prejudice* Book?</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>b1629290</td>
   <td>Jane Austen's Pride and prejudice</td>
   <td>None</td>
   <td>["jane", "austen", "pride", "prejudice", "movingimage"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b2006265</td>
   <td>The matters at Mansfield, or, The Crawford affair /</td>
   <td>Bebris, Carrie.</td>
   <td>["matters", "mansfield", "crawford", "affair", "bebris", "carrier", "book"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1276421</td>
   <td>Pride and prejudice /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "pride", "prejudice", "1775", "1817", "book"]</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1313597</td> 
   <td>Pride and prejudice /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "pride", "prejudice", "1775", "1817", "book"]</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1224585</td>  
   <td>Pride and prejudice</td>
   <td>None</td>
   <td>["pride", "prejudice", "movingimage"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1009861</td>
   <td>Pride and prejudice.</td>
   <td>Austen, Jane, 1775-1817.</td>  
   <td>["austen", "jane", "pride", "prejudice", "1775", "1817", "book"]</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1605863</td>
   <td>Pride and prejudice /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "pride", "prejudice", "1775", "1817", "book"]</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1285281</td>
   <td>Pride and prejudice :a sentimental comedy /</td>
   <td>Jerome, Helen, 1883-1958.</td>
   <td>["pride", "prejudice", "sentimental", "comedy", "jerome", "helen",
        "1883", "1958", "book"]</td>
  </tr>
  <tr>
   <td>b1636638</td>
   <td>Pride and prescience, or, A truth universally acknowledged :a Mr. & 
       Mrs. Darcy Mystery /</td>
   <td>Bebris, Carrie.</td>
   <td>["pride", "prescience", "truth", "universally", "acknowledged", 
        "darcy", "mystery", "book"]</td>
  </tr> 
 <tr>
   <td>b2033293</td>
   <td>Pride and prejudice :an annotated edition /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["pride", "prejudice", "annotated", "edition", "austen", "jane", "1775",
       "1817"]</td>
   <td>True</td>
  </tr>
  <tr>
  <tr>
   <td>b1238652</td>
   <td>Sense and sensibility /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["sense", "sensibility", "austen", "jane", "1775", "1817", "book"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1022859</td>
   <td>Mansfield park,</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["mansfield", "park", "austen", "jane", "1775", "1817", "book"]</td>
   <td>False</td>
  </tr>
 <tr>
   <td>b2089950</td>
   <td>The annotated Emma /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "1775", "1817", "annotated", "emma", "book"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1146944</td>
   <td>Emma /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "1775", "1817", "emma", "book"]</td>
   <td>False</td>
  </tr>
 </tbody>
</table> 

The second MARC21 record collection were
records of Herman Meville's *Moby Dick* along with other records of Creative Works,
either written by Herman Melville or MARC21 records of related works. A similar 
breakdown of these MARC21 records is provided in the table below for *Moby Dick*:

<table>
 <thead>
  <tr>
   <th>Record ID</th>
   <th>Title</th>
   <th>Author</th>
   <th>Tokenized terms</th>
   <th>Is *Moby Dick*?</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>b1373254</td>
   <td>Ahab's wife, or, The star-gazer :a novel /</td>
   <td>Naslund, Sena Jeter.</td>
   <td>['ahab', 'gazer', 'jeter', 'naslund', 'novel', 'sena', 'star', 'wife', 'book']</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1069661</td>
   <td>The corporeal self :allegories of the body in Melville and Hawthorne /</td>
   <td>Cameron, Sharon.</td>
   <td>['allegories', 'body', 'cameron', 'corporeal', 'hawthorne', 'melville', 'self', 'sharon', 'book']</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1009895</td>
   <td>Herman Melville's picture gallery :sources and types of the "pictorial" chapters of Moby-Dick /</td>
   <td>Frank, Stuart M.</td>
   <td>['chapters', 'dick', 'frank', 'gallery', 'herman', 'm', 'melville', 'moby', 'book', 'pictorial', 'picture', 'sources', 'stuart', 'types']</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1081230</td>
   <td>Moby-Dick, or, The Whale /</td>
   <td>Melville, Herman, 1819-1891.</td>
   <td>['1819', '1891', 'dick', 'herman', 'melville', 'moby', 'whale', 'book']</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1341179</td>
   <td>Moby Dick /</td>
   <td>Melville, Herman, 1819-1891.</td>
   <td>['1819', '1891', 'dick', 'herman', 'melville', 'moby', 'book']</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1072657</td>
   <td>Moby Dick</td>
   <td/>
   <td>['dick', 'moby', 'movingimage']</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1591774</td>
   <td>Moby-Dick /</td>
   <td>Melville, Herman, 1819-1891.</td>
   <td>['1819', '1891', 'dick', 'herman', 'melville', 'moby', 'book']</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b2021995</td>
   <td>Moby Dick</td>
   <td/>
   <td>['dick', 'moby', 'movingimage']</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1177290</td>
   <td>Moby-Dick:An authoritative text;</td>
   <td>Melville, Herman, 1819-1891.</td>
   <td>['1819', '1891', 'authoritative', 'dick', 'herman', 'melville', 'moby', 'text', 'book']</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1164675</td>
   <td>Moby Dick and Calvinism :a world dismantled /</td>
   <td>Herbert, T. Walter (Thomas Walter), 1938-</td>
   <td>['1938', 'calvinism', 'dick', 'dismantled', 'herbert', 'moby', 'thomas', 'walter', 'world', 'book']</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1134717</td>
   <td>Moby Dick;or, The whale,</td>
   <td>Melville, Herman, 1819-1891.</td>
   <td>['1819', '1891', 'dick', 'herman', 'melville', 'moby', 'whale', 'book']</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1182663</td>
   <td>Moby Dick: the myth and the symbol;a study in folklore and literature.</td>
   <td>Stanonik, Janez.</td>
   <td>['dick', 'folklore', 'janez', 'literature', 'moby', 'myth', 'stanonik', 'study', 'symbol', 'book']</td>
   <td>False</td>
  </tr>
 </tbody>
</table>

