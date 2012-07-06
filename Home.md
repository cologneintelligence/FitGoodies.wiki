# Welcome to the FitGoodies wiki! #

Fit (Framework for Integration Tests) [http://fit.c2.com/](http://fit.c2.com/) written by Ward Cunningham is a Java framework which enables you to write documents that can directly act as automated tests. Your expectations written in table form are checked against the outcome of your system under test. 

FitGoodies is an extension library for Fit. It extends Fit by many features such as checking database tables, e-mail content and file content. FitGoodies is actually more than that. 


		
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
