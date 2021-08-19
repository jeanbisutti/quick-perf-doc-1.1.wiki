 The _ProfileConnection_ annotation profiles the database connection.
 
 The annotation profiles the calls to the _java.sql.Connection_ methods and to the _javax.sql.DataSource.getConnection()_ method.

See also [@ExpectNoConnectionLeak](./@ExpectNoConnectionLeak).

### :wrench: Elements 
|Name      |Type| Meaning                    | Default value  |
| -------- |:---:|:-------------------------|:--------------:|
| level    |Level|Allows defining the profiling level. The default value is <code>INFO</code>. With a <code>TRACE</code> level, the annotation profiles more _java.sql.Connection_ methods.| Level.INFO     |
|beforeAndAfterTestMethodExecution|boolean |Allows profiling the _java.sql.Connection_ before and after the test method execution. The default behavior is not to profile the database connection before and after the test method execution.|false|