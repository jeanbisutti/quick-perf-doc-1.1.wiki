_ExpectNoConnectionLeak_ annotation allows detecting database connection leaks.

This annotation verifies that each connection got from the data source is well closed during the test method execution.

We recommend attributing a [global scope](QuickPerf#annotation-scopes) to this annotation. You can look at the other suggested SQL global scope annotations [here](SQL-annotations#configure-global-annotations).