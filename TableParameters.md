Table Parameters
================

Fit has build-in support for table parameters. Table parameters are parameters, which are passed right after the fixture class name. FitGoodies parses them and provides functions to easy access them.

<table>
<tr><th>MyFixture</th><th>BeFast = 1</th><th>EnableSpecialTests = 0</th></tr>
<tr><td>x</td><td>y</td><td>result()</td></tr>
<tr><td>1</td><td>1</td><td>5</td></tr>
<tr><td>2</td><td>4</td><td>3</td></tr>
</table>

```java
import de.cologneintelligence.fitgoodies.ColumnFixture;
import de.cologneintelligence.fitgoodies.util.FixtureTools;

public class MyFixture extends ColumnFixture {
        public int x;
        public int y;
        
        private boolean beFast;
        private boolean specialTests;
        
        @Override
        public void setUp() throws Exception {
                super.setUp();
                
                beFast = getBoolParameter("BeFast", "true");            
                specialTests = getBoolParameter("EnableSpecialTests", "false");
        }

        private boolean getBoolParameter(String name, String defaultValue) {
                String param = getParam(name, defaultValue);
                return FixtureTools.convertToBoolean(param);
        }
        
        public int result() {
                Result resultGenerator = new ResultGenerator(x, y);
                resultGenerator.setDoSpecialTests(specialTests);
                resultGenerator.setFastProcessing(beFast);
                return resultGenerator.getResultingInt();
        }
}
```

A shorter way is to create variables with the same name and declaring them as public; do whatever you like more:

```java
public class MyFixture extends ColumnFixture {
        public int x;
        public int y;
        
        public boolean BeFast;
        public boolean EnableSpecialTests;
        
        public int result() {
                Result resultGenerator = new ResultGenerator(x, y);
                resultGenerator.setDoSpecialTests(specialTests);
                resultGenerator.setFastProcessing(beFast);
                return resultGenerator.getResultingInt();
        }
}
```
