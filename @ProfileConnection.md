 The <code>ProfileConnection</code> annotation profiles the database connection.
 
 The annotation profiles the calls to the {@link java.sql.Connection} methods and to the {@link javax.sql.DataSource} <code>getConnection()</code> method.

See also [@ExpectNoConnectionLeak](./@ExpectNoConnectionLeak).

### :wrench: Elements 
|Name      |Type| Meaning                    | Default value  |
| -------- |:---:|:-------------------------:|:--------------:|
| value    | int |Number of delete statements|        1       |