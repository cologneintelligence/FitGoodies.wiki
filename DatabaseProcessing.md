# Processing database queries

Querying a database results in ```java.sql.ResultSets```. These ```ResultSet```s are complex iterators which can not be used in ```RowFixture```s. However, FitGoodies makes use of the [ByteCode Engineering Library](http://jakarta.apache.org/bcel/) to transform these ```ResultSet```s into an object array which can be handled by Fit.

The ```de.cologneintelligence.fitgoodies.database.ResultSetFixture``` has one method, which should be called from ```setUp()```: ```setResultSet```. You can use the fixture like any other ```RowFixture```.

If you only want to check the content of a database table, FitGoodies can request the data for you. As always, this happens using a ```SetupFixture```:

<table>
<tr><th>fitgoodies.database.SetupFixture</th><td></td></tr>
<tr><td>provider</td><td>org.apache.derby.jdbc.EmbeddedDriver</td></tr>
<tr><td>connectionString</td><td>jdbc:derby:data/db;create=true</td></tr>
</table>

(there are two more optional rows: user and password)

To check the content of the table STORE, we can simply type:

<table>
<tr><th>fitgoodies.database.TableFixture</th><th>table=STORE</th><td></td><td></td></tr>
<tr><td>ISBN</td><td>AUTHOR</td><td>TITLE</td><td>PRICE</td></tr>
<tr><td>1930110995</td><td>Vincent Massol, Ted Husted</td><td>JUnit in Action</td><td>26.37</td></tr>
<tr><td>193239480X</td><td>Steve Loughran, Erik Hatcher</td><td>Ant in Action</td><td>31.49</td></tr>
</table>

This is great for regression tests: You can simply copy the table content into your HTML file and format it as a HTML table.
