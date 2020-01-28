# Operators

<table class="wikitable" style="text-align:center; width:80%;">
<caption><b>minifold operators</b>
</caption>
<tbody><tr>
  <th scope="col">File</th>
  <th scope="col">Connector</th>
  <th scope="col">Function</th>
  <th scope="col">SQL equivalent</th>
  <th scope="col"> Overview</th>
</tr><tr>
  <td><code>unique.py</code></td>
  <td><code>UniqueConnector</code></td>
  <td><code>unique</code></td>
  <td><code>DISTINCT</code></td>
  <td>Remove duplicated entries according to a subset of their attributes.</td>
</tr><tr>
  <td><code>group_by.py</code></td>
  <td><code>GroupByConnector</code></td>
  <td><code>group_by</code></td>
  <td><code>GROUP BY</code></td>
  <td>Group entries according to a subset of attributes in a dict.</td>
</tr><tr>
  <td><code>join_if.py</code></td>
  <td><code>JoinIfConnector</code></td>
  <td><code>join_if</code></td>
  <td><code>{LEFT,RIGHT} OUTER JOIN</code></td>
  <td>Merge list of dictionnaries based on matching (key,value) attributes. Implements <a rel="nofollow" class="external text" href="http://4.bp.blogspot.com/-_HsHikmChBI/VmQGJjLKgyI/AAAAAAAAEPw/JaLnV0bsbEo/s1600/sql%2Bjoins%2Bguide%2Band%2Bsyntax.jpg">standard SQL joins</a>.</td>
</tr><tr>
  <td><code>lambdas.py</code></td>
  <td><code>LambdasConnector</code></td>
  <td><code>lambdas</code></td>
  <td><code>VIEW</code></td>
  <td>Generate additional (key,value) in each entry, based on its content.</td>
</tr><tr>
  <td><code>natural_join.py</code></td>
  <td><code>NaturalJoinConnector</code></td>
  <td><code>natural_join</code></td>
  <td><code>NATURAL JOIN</code></td>
  <td>Merge list of dictionnaries based on matching (key,value) attributes.</td>
</tr><tr>
  <td><code>rename.py</code></td>
  <td><code>RenameConnector</code></td>
  <td><code>rename</code></td>
  <td><code>AS</code></td>
  <td>Rename queries and entries to make the bridge between two ontologies.</td>
</tr><tr>
  <td><code>select.py</code></td>
  <td><code>SelectConnector</code></td>
  <td><code>select</code></td>
  <td><code>SELECT</code></td>
  <td>Keep only a subset of the entries' attributes.</td>
</tr><tr>
  <td><code>sort_by.py</code></td>
  <td><code>SortByConnector</code></td>
  <td><code>sort_by</code></td>
  <td><code>SORT BY</code></td>
  <td>Sort entries based on a tuple of attributes. Entries are sorted according to lexicographical order.
</td>
</tr><tr>
  <td><code>unnest.py</code></td>
  <td><code>UnnestConnector</code></td>
  <td><code>unnest</code></td>
  <td><code>unnest</code></td>
  <td>Translate an entry containing a list into a list of entries (one entry per list entry)</td>
</tr><tr>
  <td><code>where.py</code></td>
  <td><code>WhereConnector</code></td>
  <td><code>where</code></td>
  <td><code>WHERE</code></td>
  <td>Filters entries according to a given lambda function.</td>
</tr></tbody></table>

# Connectors

<table class="wikitable" style="text-align:center; width:80%;">
<caption><b>minifold connectors and functions</b>
</caption>
<tbody><tr>
  <th scope="col">File</th>
  <th scope="col">Connector</th>
  <th scope="col">Function</th>
  <th scope="col">Overview</th>
</tr><tr>
  <td><code>csv.py</code></td>
  <td><code>CsvConnector</code></td>
  <td>N/A</td>
  <td>Wrap a CSV file.</td>
</tr><tr>
  <td><code>dblp.py</code></td>
  <td><code>DblpConnector</code></td>
  <td>N/A</td>
  <td>Wrap a <a href="https://dblp.uni-trier.de">DBLP server</a>.</td>
</tr><tr>
  <td><code>download.py</code></td>
  <td><code>DownloadConnector</code></td>
  <td><code>download</code></td>
  <td>Download a web page.</td>
</tr><tr>
 <td><code>entries_connector.py</code></td>
 <td><code>EntriesConnector</code></td>
 <td>N/A</td>
 <td>Wrap a list of homogeneous python dicts.</td>
</tr><tr>
  <td><code>google_scholar.py</code></td>
  <td><code>GoogleScholarConnector</code></td>
  <td>N/A</td>
  <td>Wrap <a href="https://scholar.google.com/">Google Scholar</a>.</td>
</tr><tr>
  <td><code>hal.py</code></td>
  <td><code>HalConnector</code></td>
  <td>N/A</td>
  <td>Wrap a <a href="https://hal.archives-ouvertes.fr/">HAL server</a>.</td>
</tr><tr>
  <td><code>html_table.py</code></td>
  <td><code>HtmlTableConnector</code></td>
  <td><code>html_table</code></td>
  <td>Wrap an table stored in an HTML file (e.g. LibreOffice Calc export) according to a list of column names.
</td>
</tr><tr>
  <td><code>ldap.py</code></td>
  <td><code>LdapConnector</code></td>
  <td>N/A</td>
  <td>Wrap a <a href="https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol">LDAP server</a>. The <code>DN</code> is resolved according to the <code>FROM</code> clause of the Query.</td>
</tr><tr>
  <td><code>mongo.py</code></td>
  <td><code>MongoConnector</code></td>
  <td>N/A</td>
  <td>Wrap a <a href="https://www.mongodb.com">Mongo database</a>.</td>
</tr><tr>
  <td><code>twitter.py</code></td>
  <td><code>TwitterConnector</code></td>
  <td>N/A</td>
  <td>Wrap <a href="https://twitter.com">Twitter</a>.</td>
</tr>
</tbody>
</table>