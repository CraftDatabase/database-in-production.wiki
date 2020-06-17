## Desired Behaviour of DB Connections
- Certain number of available connections will be maintained.
- To deal with abnormal spike of requests, more DB connection can be made.
- When the traffic backs to normal, DB connections will be released to configured number.
- Under usual circumstances, no forcibly closed connection expected.

## Example of Connection Pool Properties
### HikariCP
```properties
spring.datasource.type=com.zaxxer.hikari.HikariDataSource
spring.datasource.hikari.minimumIdle=2
spring.datasource.hikari.maximumPoolSize=10
spring.datasource.hikari.idleTimeout=3600000
spring.datasource.hikari.maxLifetime=21600000
```
- type: Specifying Datasource Class
- minimumIdle: Number of connections which persistently be maintained.
- maximumPoolSize: Allowable number of connections dynamically.
- idleTimeout: A connection which has been exceeding this milliseconds in Idle state is going to be terminated. *This value should be lower than 'wait_timeout' in DB side.*
- maxLifetime: If the time since a connection created reaching this millisecond out, that will be replaced to new one, *This value should be lower than 'wait_timeout' in DB side.*

### Tomcat jdbc-pool
```properties
spring.datasource.type=org.apache.tomcat.jdbc.pool.DataSource
spring.datasource.tomcat.initialSize=2
spring.datasource.tomcat.maxIdle=2
spring.datasource.tomcat.minIdle=2
spring.datasource.tomcat.maxActive=10
spring.datasource.tomcat.testWhileIdle=true
spring.datasource.tomcat.timeBetweenEvictionRunsMillis=3600000
spring.datasource.tomcat.minEvictableIdleTimeMillis=3600000
spring.datasource.tomcat.maxAge=21600000
```
- testWhileIdle: Enabling health-check for the Idle connections.
- timeBetweenEvictionRunsMillis: A period of time to hit the health-check.
- minEvictableIdleTimeMillis: It same as idleTimeout on HikariCP.
- maxAge: *It's defined on tomcat-jdbc-pool, there is no one in same on dbcp.* Functionally, it same as maxLifetime on HikariCP.


> [Reason why there is no way to health-check on HikariCP](https://pkgonan.github.io/2018/04/HikariCP-test-while-idle)

> [how-to-debug-log-tomcat-jdbc-connection-pools-connections](https://stackoverflow.com/questions/36587023/how-to-debug-log-tomcat-jdbc-connection-pools-connections)

## Taking enchaned implementation of JDBC(4)
- The version 8.0 of Connector/J is required JRE higher than 8, and it implements JDBC4.2.
- There is the way to health-check using 'ping' instead of empty query execution, it could avoid negative impact on performance in the heavy load.
- Here is the method which has implemented on [`com.mysql.cj.NativeSession`](https://github.com/mysql/mysql-connector-j/blob/afc0a13cd3c5a0bf57eaa809ee0ee6df1fd5ac9b/src/main/core-impl/java/com/mysql/cj/NativeSession.java#L1135)
```properties
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.jdbc4-connection-test=true
spring.datasource.url=jdbc:mysql://${MYSQL_HOST:db1}:3306,${MYSQL_HOST:db2}:3306/db_example?autoReconnect=true&loadBalanceBlacklistTimeout=300000
spring.datasource.username=username
spring.datasource.password=password
```
> [Connector/J Versions, and the MySQL and Java Versions They Require](https://dev.mysql.com/doc/connector-j/8.0/en/connector-j-versions.html)



## Inspecting the state of connection pool in a production environment
- Following is the sample code to make it visible using log
```java
package com.example.accessingdatamysql;

import com.zaxxer.hikari.HikariDataSource;
import com.zaxxer.hikari.pool.HikariPool;

import org.apache.tomcat.jdbc.pool.ConnectionPool;
import org.apache.tomcat.jdbc.pool.DataSource;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Component
public class DSAspectLogger {

    protected final Logger logger = LoggerFactory.getLogger(this.getClass());

    @Autowired
    private javax.sql.DataSource ds;

    @Scheduled(fixedRate=1000)
    public void reportPoolStatus(){

        if(ds instanceof HikariDataSource){
            HikariDataSource hikari = (HikariDataSource)ds;
            HikariPool pool = (HikariPool)hikari.getHikariPoolMXBean();
            logger.info("stats (total={}, active={}, idle={}, waiting={})",                      
            pool.getTotalConnections(), pool.getActiveConnections(), pool.getIdleConnections(), pool.getThreadsAwaitingConnection());

        } else if(ds instanceof DataSource){
            DataSource tomcat_jdbc = (DataSource)ds;
            ConnectionPool pool = tomcat_jdbc.getPool();
            logger.info("stats (total={}, active={}, idle={}, wait={})",                      
            pool.getSize(), pool.getActive(), pool.getIdle(), pool.getWaitCount());

        }
    }

}
```