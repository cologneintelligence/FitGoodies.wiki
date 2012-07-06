# Welcome to the FitGoodies wiki! #

Fit (Framework for Integration Tests) [http://fit.c2.com/](http://fit.c2.com/) written by Ward Cunningham is a Java framework which enables you to write documents that can directly act as automated tests. Your expectations written in table form are checked against the outcome of your system under test. 

FitGoodies is an extension library for Fit. It extends Fit by many features such as checking database tables, e-mail content and file content. FitGoodies is actually more than that. 

Look at this example:
		
<table>
	<tr>
		<td>de.cologneintelligence.fitgoodies.database.SetupFixture</td>
	</tr>
	<tr>
		<td>user</td>
		<td>${System.getProperty(jdbc.user)}</td>
	</tr>
	<tr>
		<td>password</td>
		<td>${System.getProperty(jdbc.password)}</td>
	</tr>
	<tr>
		<td>provider</td>
		<td>com.mysql.jdbc.Driver</td>
	</tr>
	<tr>
		<td>connectionString</td>
		<td>${System.getProperty(jdbc.url)}</td>
	</tr>
</table>


With ```${System.getProperty(jdbc.url)}``` you have access to the system parameter ```jdbc.url``` . 

Now you can write your expectations on table ```STORE``` 

<table>
	<tr>
		<td>TableFixture</td>
		<td>table=STORE</td>
	</tr>
	<tr>
		<td>ISBN</td>
		<td>AUTHOR</td>
		<td>TITLE</td>
		<td>PRICE</td>
	</tr>
	<tr>
		<td>1930110995</td>
		<td>Vincent Massol, Ted Husted</td>
		<td>JUnit in Action</td>
		<td>26.37</td>
	</tr>
	<tr>
		<td>193239480X</td>
		<td>Steve Loughran, Erik Hatcher</td>
		<td>Ant in Action</td>
		<td>31.49</td>
	</tr>
</table>

run FitGoodies, which is possible in several different ways, and this is the output:

<table>
	<tr>
		<td>TableFixture</td>
		<td>table=STORE</td>
	</tr>
	<tr>
		<td>ISBN</td>
		<td>AUTHOR</td>
		<td>TITLE</td>
		<td>PRICE</td>
	</tr>
	<tr>
		<td bgcolor="#cfffcf">1930110995</td>
		<td bgcolor="#cfffcf">Vincent Massol, Ted Husted</td>
		<td bgcolor="#cfffcf">JUnit in Action</td>
		<td bgcolor="#cfffcf">26.37</td>
	</tr>
	<tr>
		<td bgcolor="#cfffcf">193239480X</td>
		<td bgcolor="#cfffcf">Steve Loughran, Erik Hatcher</td>
		<td bgcolor="#cfffcf">Ant in Action</td>
		<td bgcolor="#cfffcf">31.49</td>
	</tr>
</table>


