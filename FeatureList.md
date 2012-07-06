
FitGoodies features
==========
<table class="wiki">
  <tbody><tr><td> Namespace </td><td> Fixture </td><td> Task 
    </td></tr><tr><td> fitgoodies </td><td> <a class="wiki" href="/apps/trac/fitgoodies/wiki/RowFixture">RowFixture</a>, <a class="wiki" href="/apps/trac/fitgoodies/wiki/ActionFixture">ActionFixture</a>, <a class="wiki" href="/apps/trac/fitgoodies/wiki/ColumnFixture">ColumnFixture</a> </td><td> standard fixtures with improvements (see <a class="wiki" href="/apps/trac/fitgoodies/wiki/DifferencesToFit">DifferencesToFit</a>) 
    </td></tr><tr><td> fitgoodies.adapters </td><td> SetupFixture </td><td> register <a class="wiki" href="/apps/trac/fitgoodies/wiki/TypeAdapters">TypeAdapters</a> from HTML 
    </td></tr><tr><td> fitgoodies.alias </td><td> SetupFixture </td><td> define aliases for fixtures 
    </td></tr><tr><td> fitgoodies.date </td><td> SetupFixture </td><td> set custom formats and locales for reading dates and times 
    </td></tr><tr><td> fitgoodies.file </td><td> FileFixture </td><td> search files for later use 
    </td></tr><tr><td> fitgoodies.file </td><td> CSVFileRecordFixture, FixedLengthFileRecordFixture, DelimiterFileRecordFixture </td><td> inspect files content 
    </td></tr><tr><td> fitgoodies.file </td><td> XMLFileFixture </td><td> inspect xml files with XPath-Expressions 
    </td></tr><tr><td> fitgoodies.log4j </td><td> SetupFixture, LogFixture </td><td> check logging output of log4j (1) 
    </td></tr><tr><td> fitgoodies.mail </td><td> SetupFixture, MailFixture </td><td> receive a mail with javamail and check its content (2) 
    </td></tr><tr><td> fitgoodies.parsers </td><td> SetupFixture </td><td> register new <a class="wiki" href="/apps/trac/fitgoodies/wiki/Parsers">Parsers</a> at runtime 
    </td></tr><tr><td> fitgoodies.references </td><td> SetupFixture </td><td> register new <a class="wiki" href="/apps/trac/fitgoodies/wiki/CrossReferences">CrossReferenceProcessors</a> at runtime 
    </td></tr><tr><td> fitgoodies.runners </td><td> RunFixture </td><td> specify files and directory to build up a test-suite 
    </td></tr><tr><td> fitgoodies.selenium </td><td> SetupFixture </td><td> setup usage of com.thoughtworks.selenium.HttpCommandProcessor-Api  
    </td></tr><tr><td> fitgoodies.selenium </td><td> <a class="wiki" href="/apps/trac/fitgoodies/wiki/SeleniumFixture">SeleniumFixture</a> </td><td> usage of com.thoughtworks.selenium.HttpCommandProcessor-Api  
</td></tr></tbody></table>
<p>
  (1) to use this, you need log4j in your CLASSPATH <br>
  (2) to use this, you need javamail in your CLASSPATH
</p>
<h2 id="Importantclassesbynamespace">Important classes by namespace<a title="Link to this section" href="#Importantclassesbynamespace" class="anchor"> ¶</a></h2>
<table class="wiki">
  <tbody><tr><td> fitgoodies.util </td><td> FixtureTools </td><td> helper tools for new fixtures 
    </td></tr><tr><td> fitgoodies.adapters </td><td> <a class="wiki" href="/apps/trac/fitgoodies/wiki/TypeAdapters">AbstractTypeAdapter</a>, TypeAdapterHelper </td><td> build and register new TypeAdapters at runtime 
    </td></tr><tr><td> fitgoodies.date </td><td> SetupHelper </td><td> setup and parse dates 
    </td></tr><tr><td> fitgoodies.log4j </td><td> LogHelper </td><td> setup the log4j message capturing 
    </td></tr><tr><td> fitgoodies.parsers </td><td> Parser, ParserHelper </td><td> build and register new <a class="wiki" href="/apps/trac/fitgoodies/wiki/Parsers">Parsers</a> 
    </td></tr><tr><td> fitgoodies.references </td><td> CrossReferenceHelper </td><td> resolv <a class="wiki" href="/apps/trac/fitgoodies/wiki/CrossReferences">CrossReferences</a> or register new CrossReferenceProcessors 
    </td></tr><tr><td> fitgoodies.references.processors </td><td> AbstractCrossReferenceProcessor </td><td> build new <a class="wiki" href="/apps/trac/fitgoodies/wiki/CrossReferences">CrossReferences</a> cross reference processors 
    </td></tr><tr><td> fitgoodies.runners </td><td> AutoRunner, DirectoryRunner, FileRunner </td><td> run one or more test file 
</td></tr></tbody></table>
