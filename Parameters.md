# Parameters

Tables can be parameterized with [[TableParameters]]. But FitGoodies also supports parameters in cells. These parameters are mostly used to configure [[Parsers]] and [[TypeAdapters]], but they can also be used for custom behaviors.

The best example is the [[ColumnFixture]]. Imagine, you have a column which holds times, and another one which holds dates. How to tell Fit the format of the columns? How about this?
<table>
<tr><th>MyFixture</th><td></th><td></td><td></td></tr>
<tr><th>d1[de_DE, dd.MM.yyyy]</th><th>d2[en_US hh:mm]</th><th>combined?[en_US, MM/dd/yyyy hh:mm:ss]</th></tr>
<tr><td>01.03.2009</td><td>20:15</td><td>03/01/2009 20:15:00</td></tr>
<tr><td>08.05.2005</td><td>00:07</td><td>08/05/2005 00:07:00</td></tr>
</table>

```java
import de.cologneintelligence.fitgoodies.ColumnFixture;
import de.cologneintelligence.fitgoodies.util.FixtureTools;

import java.util.Date;

public class MyFixture extends ColumnFixture {
        public Date d1;
        public Date d2;
                
        public Date combined() {
                MyDate myDate = new MyDate(d1);
                myDate.add(d2);
                return myDate.toDate();
        }
}
```

As you can see, most of the thinks happen in the background. If you inherit from ```de.cologneintelligence.fitgoodies.Fixture``` you have more control. It is also possible to parameterize a single cell. One example for this is the LogFixture; consider the following row:

<table>
<tr><td>rootLogger</td><td>stdout</td><td>contains[Thread = WorkerThread3, MinLevel = Info]</td><td>no error was detected</td></tr>
</table>

Each Fixture can decide how to handle this parameters. See [[CellParameters]] for an example.
