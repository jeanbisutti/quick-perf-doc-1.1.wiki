 The _ProfileConnection_ annotation profiles the database connection.
 
 The annotation profiles the calls to the _java.sql.Connection_ methods and the calls to the _javax.sql.DataSource.getConnection()_ method.

See also [@ExpectNoConnectionLeak](./@ExpectNoConnectionLeak).

### :wrench: Elements 
|Name      |Type| Meaning                    | Default value  |
| :--------: |:---:|:-------------------------|:--------------:|
| level    |Level|Allows defining the profiling level. The default value is <code>INFO</code>. With a <code>TRACE</code> level, the annotation profiles more _java.sql.Connection_ methods: Connection.createStatement(), Connection.createStatement(int, int), Connection.createStatement(int, int, int), Connection.prepareStatement(String), Connection.prepareStatement(String, int[]), Connection.prepareStatement(String, String[]), Connection.prepareStatement(String, int), Connection.prepareStatement(String, int, int), Connection.prepareStatement(String, int, int, int), Connection.prepareCall(String), Connection.prepareCall(String, int, int), Connection.prepareCall(String, int, int, int), Connection.createBlb(), Connection.createClob(), Connection.createNClob(), Connection.createSQLXML(), Connection.createArrayOf(String, Object[]), Connection.createStruct(String, Object[])
| Level.INFO     |
|displayStackTrace|boolean|Allows displaying the stack traces of the profiled _java.sql.Connection_ methods and the profiled _javax.sql.DataSource.getConnection()_ method. |false|
|filterStackTrace|boolean|If the stack trace display is enabled, the <code>filterStackTrace</code> element allows removing elements from the stack traces coming from <code>QuickPerf</code>, <code>JUnit 4</code>, <code>JUnit 5</code>, and <code>TestNG</code>.|true|
|stackDepth|short|If the stack trace display is enabled, the <code>stackDepth</code> element allows configuring the number of elements to display on the stack traces. With a <code>-1</code> value, the annotation does not limit the stack depth.|-1|
|beforeAndAfterTestMethodExecution|boolean |Allows profiling the _java.sql.Connection_ before and after the test method execution. The default behavior is not to profile the database connection before and after the test method execution.|false|
