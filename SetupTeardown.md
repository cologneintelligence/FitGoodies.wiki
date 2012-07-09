setUp and tearDown
==================

Every fixture can override the method ```setUp()``` and/or ```tearDown()```. Like in JUnit, ```setUp()``` is called before the fixture is executed, ```tearDown()``` is called after the execution. If ```setUp()``` fails, the fixture is not executed. If the fixture exists with an exception, ```tearDown()``` is still called.

Most FitGoodies fixtures use ```setUp()``` and ```tearDown()``` to open/close files, extract [[TableParameters]] and so on...

See also: [[SetUpTearDownFiles]]
