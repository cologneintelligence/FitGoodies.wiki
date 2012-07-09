The ColumnFixture
=================

The ColumnFixture behaves like the ```fit.ColumnFixture```. However, there are a few differences:

- Support for question marks
  If a column title ends with ```()```, it is handled as a method. Otherwise, it is a public field. FitGoodies supports one more suffix: the question mark. Question marks are an alias for ```()``` and improve the reading:

  <table>
  <tr><th>fitgoodies.ColumnFixture</th><td></td><td></td></tr>
  <tr><th>x</th><th>y</th><th>sum?</th></tr>
  <tr><td>2</td><td>4</td><td>6</td></tr>
  <tr><td>1</td><td>6</td><td>7</td></tr>
  </table>

- Support for [[TypeAdapters]], [[Parsers]] etc.