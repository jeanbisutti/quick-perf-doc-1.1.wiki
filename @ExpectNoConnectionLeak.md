_ExpectNoConnectionLeak_ annotation allows detecting database connection leaks.

The test method will fail if the code gets a connection from {@link javax.sql.DataSource} but does not close it.n.

We recommend attributing a [global scope](QuickPerf#annotation-scopes) to this annotation. You can look at the other suggested SQL global scope annotations [here](SQL-annotations#configure-global-annotations).

See also [@ProfileConnection](./@ProfileConnection).