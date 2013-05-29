## Hypothesis and Experiment Design
To start development, a type of Agile software development, Test-Driven Development
(TDD), was used in programming functional unit test that primarily tested the 
programming logic of the na&#239;ve Bayes classifier. In TDD programming, the 
unit test is created first and then the developer adds implementation code until
the unit test passes all of the tests. This approach worked well in first developing 
the theory behind the na&#239;ve Bayes classifier and then creating the functional
code to implement this theory in the [Aristotle Library Apps](https://github.com/jermnelson/aristotle-library-apps/) 
project.

For the na&#239;ve Bayes classifier, the unit tests used two MARC21 record  
collections, the first being made up of MARC21 records *Pride and Prejudice* along 
with other creative works either related to Jane Austen, or other mediums (primarily
film and television shows) of *Pride and Prejudice* that had been exported
from Colorado College's legacy ILS. Each of these MARC21 record collections provide
a training set for the na&#239;ve Bayes classifier and as part of the design a truth 
value was assigned to each record, **true** if the MARC21 record should be considered 
an instance of Jane Austen's printed *Pride and Prejudice*, or false if the MARC21 record
should not be considered as an instance of *Pride and Prejudice*. The following table 
breaks down each of the Records in the *Pride and Prejudice* MARC21 record set:

<table>
 <thead>
  <tr>
   <th>Record ID</th>
   <th>Title</th>
   <th>Author</th>
   <th>Tokenized terms</th>
   <th>Is *Pride and Prejudice*?</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>b1629290</td>
   <td>Jane Austen's Pride and prejudice</td>
   <td>None</td>
   <td>["jane", "austen", "pride", "prejudice"]</td>
   <td>False, record is the DVD of the 2002 movie</td>
  </tr>
  <tr>
   <td>b2006265</td>
   <td>The matters at Mansfield, or, The Crawford affair /</td>
   <td>Bebris, Carrie.</td>
   <td>["matters", "mansfield", "crawford", "affair", "bebris", "carrier"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1276421</td>
   <td>Pride and prejudice /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "pride", "prejudice", "1775", "1817"]</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1313597</td> 
   <td>Pride and prejudice /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "pride", "prejudice", "1775", "1817"]</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1329008</td>
   <td>Pride and prejudice /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "pride", "prejudice", "1775", "1817"]</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1143215</td>
   <td>Pride and prejudice /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "pride", "prejudice", "1775", "1817"]</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1177629</td> 
   <td>Pride and prejudice /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "pride", "prejudice", "1775", "1817"]</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1224585</td>  
   <td>Pride and prejudice</td>
   <td>None</td>
   <td>["pride", "prejudice"]</td>
   <td>False, related creative work is the 19xx BBC version of the 
       Pride and Prejudice</td>
  </tr>
  <tr>
   <td>b1009861</td>
   <td>Pride and prejudice.</td>
   <td>Austen, Jane, 1775-1817.</td>  
   <td>["austen", "jane", "pride", "prejudice", "1775", "1817"]</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1605863</td>
   <td>Pride and prejudice /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "pride", "prejudice", "1775", "1817"]</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1685471</td>
   <td>Pride and prejudice /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "pride", "prejudice", "1775", "1817"]</td>
   <td>True</td>
  </tr>
  <tr>
   <td>b1724262</td>
   <td>Pride & prejudice</td>
   <td>None</td>
   <td>["pride", "prejudice"]</td>
   <td>False, related creative work of the 19xx film</td>
  </tr>
  <tr>
   <td>b1724269</td>
   <td>Pride and prejudice</td>
   <td>None</td>
   <td>["pride", "prejudice"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1285281</td>
   <td>Pride and prejudice :a sentimental comedy /</td>
   <td>Jerome, Helen, 1883-1958.</td>
   <td>["pride", "prejudice", "sentimental", "comedy", "jerome", "helen",
        "1883", "1958"]</td>
  </tr>
  <tr>
   <td>b1629141</td>
   <td>Pride and prejudiceor, First impressions /</td>
   <td>None</td>
   <td>["pride", "prejudiceor", "first", "impressions"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1636638</td>
   <td>Pride and prescience, or, A truth universally acknowledged :a Mr. & 
       Mrs. Darcy Mystery /</td>
   <td>Bebris, Carrie.</td>
   <td>["pride", "prescience", "truth", "universally", "acknowledged", 
        "darcy", "mystery"]</td>
  </tr> 
  <tr>
   <td>b1636639</td>
   <td>Suspense and sensibility, or, First impressions, revisited :a Mr. & 
      Mrs. Darcy mystery /</td>
   <td>Bebris, Carrie.</td>
   <td>["suspense", "sensibility", "first", "impressions", "revisited",
        "darcy", "mystery"]</td>
   <td>False<?td>
  </tr>
  <tr>
    <td>b1285281</td>
    <td>Pride and prejudice :a sentimental comedy /</td>
    <td>Jerome, Helen, 1883-1958.</td>
    <td>["pride", "prejudice", "sentimental", "comedy"]</td>
    <td>False</td>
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
   <td>b1724269</td>
   <td>Pride and prejudice</td>
   <td>None</td>
   <td>["pride", "prejudice"]
   <td>False</td>
  </tr>
  <tr>
   <td>b17242629</td>
   <td>Pride & prejudice</td>
   <td>None</td>
   <td>None</td>
   <td>["pride", "prejudice"]
   <td>False</td>
  </tr>
  <tr>
   <td>b16291414</td>
   <td>Pride and prejudiceor, First impressions /</td>
   <td>None</td>
   <td>["pride", "prejudiceor", "first", "impressions"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1238652</td>
   <td>Sense and sensibility /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["sense", "sensibility", "austen", "jane", "1775", "1817"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1433978</td>
   <td>Sense and sensibility /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["sense", "sensibility", "austen", "jane", "1775", "1817"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1628582</td>
   <td>Sense and sensibility /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["sense", "sensibility", "austen", "jane", "1775", "1817"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1022859</td>
   <td>Mansfield park,</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["mansfield", "park", "austen", "jane", "1775", "1817"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1773251</td>
   <td>Mansfield Park /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["mansfield", "park", "austen", "jane", "1775", "1817"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b2089950</td>
   <td>The annotated Emma /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "1775", "1817", "annotated", "emma"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1146944</td>
   <td>Emma /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "1775", "1817", "emma"]</td>
   <td>False</td>
  </tr>
  <tr>
   <td>b1675906</td>
   <td>Emma /</td>
   <td>Austen, Jane, 1775-1817.</td>
   <td>["austen", "jane", "1775", "1817", "emma"]</td>
   <td>False</td>
  </tr>
 </tbody>
</table> 

The second MARC21 record collection were
records of Herman Meville's *Moby Dick* along with other records of Creative Works,
either written by Herman Melville or MARC21 records of related works. A similar 
breakdown of these MARC21 records is provide in the table below for *Moby Dick*:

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
  <td>['gazer', 'novel', 'star', 'ahab', 'wife', 'naslund', 'sena', 'jeter']</td>
 </tr>
<tr>
  <td>b1069661</td>
  <td>The corporeal self :allegories of the body in Melville and Hawthorne /</td>
  <td>Cameron, Sharon.</td>
  <td>['body', 'allegories', 'self', 'hawthorne', 'corporeal', 'melville']</td>
 </tr>
<tr>
  <td>.b10098951</td>
  <td>Herman Melville's picture gallery :sources and types of the "pictorial" chapters of Moby-Dick /</td>
  <td>Frank, Stuart M.</td>
  <td>['picture', 'dick', 'chapters', 'gallery', 'sources', 'moby', 'melville', 'pictorial', 'herman', 'types']</td>
 </tr>
<tr>
  <td>.b10812301</td>
  <td>Moby-Dick, or, The Whale /</td>
  <td>Melville, Herman, 1819-1891.</td>
  <td>['dick', 'whale', 'moby']</td>
 </tr>
<tr>
  <td>.b13411792</td>
  <td>Moby Dick /</td>
  <td>Melville, Herman, 1819-1891.</td>
  <td>['dick', 'moby']</td>
 </tr>
<tr>
  <td>.b10726573</td>
  <td>Moby Dick</td>
  <td>None</td>
  <td>['dick', 'moby']</td>
 </tr>
<tr>
  <td>.b15917745</td>
  <td>Moby-Dick /</td>
  <td>Melville, Herman, 1819-1891.</td>
  <td>['dick', 'moby']</td>
 </tr>
<tr>
  <td>.b20219957</td>
  <td>Moby Dick</td>
  <td>None</td>
  <td>['dick', 'moby']</td>
 </tr>
<tr>
  <td>.b14697944</td>
  <td>Moby Dick, or, The whale /</td>
  <td>Melville, Herman, 1819-1891.</td>
  <td>['dick', 'whale', 'moby']</td>
 </tr>
<tr>
  <td>.b16413003</td>
  <td>Moby Dick (1930): shooting script</td>
  <td>Alexander, J. Grubb.</td>
  <td>['dick', 'moby', 'shooting', '1930', 'script']</td>
 </tr>
<tr>
  <td>.b11772906</td>
  <td>Moby-Dick:An authoritative text;</td>
  <td>Melville, Herman, 1819-1891.</td>
  <td>['authoritative', 'dick', 'moby', 'text']</td>
 </tr>
<tr>
  <td>.b11646755</td>
  <td>Moby Dick and Calvinism :a world dismantled /</td>
  <td>Herbert, T. Walter (Thomas Walter), 1938-</td>
  <td>['dick', 'moby', 'calvinism', 'dismantled', 'world']</td>
 </tr>
<tr>
  <td>.b15608207</td>
  <td>The Cambridge companion to Herman Melville /</td>
  <td>None</td>
  <td>['cambridge', 'herman', 'melville', 'companion']</td>
 </tr>
<tr>
  <td>.b12189492</td>
  <td>Moby-Dick :Ishmael's mighty book /</td>
  <td>McSweeney, Kerry, 1941-</td>
  <td>['dick', 'moby', 'mighty', 'book', 'ishmael']</td>
 </tr>
 <tr>
   <td>.b12119313</td>
   <td>Moby Dick :or, The Whale /</td>
   <td>Melville, Herman, 1819-1891.</td>
   <td>['dick', 'whale', 'moby']</td>
 </tr>
 <tr>
  <td>.b12681787</td>
  <td>Moby Dick, or, The Whale /</td>
  <td>Melville, Herman, 1819-1891.</td>
  <td>['dick', 'whale', 'moby']</td>
 </tr>
 <tr>
  <td>.b1134717x</td>
  <td>Moby Dick;or, The whale,</td>
  <td>Melville, Herman, 1819-1891.</td>
  <td>['dick', 'whale', 'moby']</td>
 </tr>
 <tr>
  <td>b1025218</td>
  <td>Moby-Dick, or, The whale /</td>
  <td>Melville, Herman, 1819-1891.</td>
  <td>['dick', 'whale', 'moby','melville', 'herman', '1819', '1891']</td>
  <td>True</td>
 </tr>
 <tr>
  <td>b1469794</td>
  <td>Moby Dick, or, The whale /</td>
  <td>Melville, Herman, 1819-1891.</td>
  <td>['dick', 'whale', 'moby', 'melville', 'herman', '1819', '1891']</td>
  <td>True</td>
 </tr>
 <tr>
  <td>b1182663</td>
  <td>Moby Dick: the myth and the symbol;a study in folklore and literature.</td>
  <td>Stanonik, Janez.</td>
  <td>['literature', 'myth', 'symbol', 'dick', 'moby', 'folklore', 'study', 'stanonik',
       'janez']</td>
  <td>False</td>
 </tr>
 </tbody>
</table>

