Parsing dates
=============

Parsing Dates in Fit is not easy. Fit processing the string s using DateFormat.getDateInstance().parse(s). This has several drawbacks: first of all, the test file must be localized. That means that a English date would not necessarily work on German systems. Secondly, the format can not be specified. Third: Fit cannot handle times.

FitGoodies brings its own TypeAdapter for handling dates. This adapter can be set up using Fixtures, so the behavior is much more dynamic. Here is an example:

<table>
<tr><th>fitgoodies.date.SetupFixture</th><td></td></tr>
<tr><td>locale</td><td>de_DE</td></tr>
<tr><td>format</td><td>dd.MM.yyyy hh:mm:ss</td></tr>
</table>

Now, every time FitGoodies needs a Date, it gets it using the following Code: ```new SimpleDateFormat("MM.dd.yyyy hh:mm:ss", new Locale("de", "DE")).parse(string)```.

You can also change the behavior for individual columns (see Parameters for more information):

<table>
<tr><th>MyFixture</th><td></td></tr>
<tr><th>date1</th><th>date2[en_US, MM/dd/yyyy]</th></tr>
<tr><th>24.12.2009 22:00</td><td>12/24/2009</th></tr>
</table>