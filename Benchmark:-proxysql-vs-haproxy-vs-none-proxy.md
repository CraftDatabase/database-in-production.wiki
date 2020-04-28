# Performance
It would like to be predictable to take degradation of throughput when the proxy has engaged in front of the database, especially, if it has L7 functionalities like proxysql. Even so, it should be acceptable in the production environment. The following test result just shows that there could be dropped 2~4% of TPS(Transaction per sec) in case of through proxysql instead of fetching directly to the database. This, of course, has never enabled any kind of L7 specific features on *proxysql*.

![](https://github.com/CraftDatabase/database-in-production/blob/master/doc/resources/sysbench_TPS_proxysql-vs-none_proxy.PNG)

Currently, in the last topology of my system, *haproxy* has been working to handle traffic to the database. So I have to figure out whether it would be possible to replace it to proxysql with no negative impact. The test result gives me the info which is there is no expected performance degradation on *proxysql*. Even it could be better.

![](https://github.com/CraftDatabase/database-in-production/blob/master/doc/resources/sysbench_TPS_proxysql-vs-haproxy.PNG)


![](https://github.com/CraftDatabase/database-in-production/blob/master/doc/resources/sysbench_result.PNG)
According to this benchmark, *proxysql* will be good enough to substitute for *haproxy*.