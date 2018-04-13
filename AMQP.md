# Client side

https://qpid.apache.org/components/jms/index.html

## Documentation

https://qpid.apache.org/documentation.html

## Qpid JMS Client in pure Java

## Qpid JMS Client in WildFly

Links on internet
* https://access.redhat.com/documentation/en-us/red_hat_jboss_a-mq/6.1/html/client_connectivity_guide/amqp
* https://github.com/FuseByExample/activemq-amqp-example
* https://developer.jboss.org/thread/241940
* https://developer.jboss.org/thread/242001
* https://developer.jboss.org/thread/269424
* https://stackoverflow.com/questions/45950987/how-to-configure-wildfly-to-connect-to-rabbitmq

## Qpid JMS Client obtain & install

* Binaries
   * http://ftp-stud.hs-esslingen.de/pub/Mirrors/ftp.apache.org/dist/qpid/jms/0.31.0/apache-qpid-jms-0.31.0-bin.tar.gz
   * http://ftp-stud.hs-esslingen.de/pub/Mirrors/ftp.apache.org/dist/qpid/jms/0.30.0/apache-qpid-jms-0.30.0-bin.tar.gz
* Source Code
   * http://ftp-stud.hs-esslingen.de/pub/Mirrors/ftp.apache.org/dist/qpid/jms/0.31.0/apache-qpid-jms-0.31.0-src.tar.gz
   * http://ftp-stud.hs-esslingen.de/pub/Mirrors/ftp.apache.org/dist/qpid/jms/0.30.0/apache-qpid-jms-0.30.0-src.tar.gz

## Documentation

https://qpid.apache.org/documentation.html

# Server Side

https://qpid.apache.org/components/broker-j/index.html

## Documentation
https://qpid.apache.org/releases/qpid-broker-j-7.0.2/book/index.html

## Run Apache Qpid Broker-J
Example:
```
#!/bin/bash
/usr/local/qpid-broker/6.0.4/bin/qpid-server -icp /usr/local/init-config.json -prop "qpid.amqp_port=5672" -prop "qpid.a_amqp_port=5673" -prop "qpid.http_port=8080"
```

## Configure Apache Qpid Broker-J

## Obtain & Install Apache Qpid Broker-J
http://ftp-stud.hs-esslingen.de/pub/Mirrors/ftp.apache.org/dist/qpid/broker-j/7.0.2/binaries/apache-qpid-broker-j-7.0.2-bin.zip
http://ftp-stud.hs-esslingen.de/pub/Mirrors/ftp.apache.org/dist/qpid/broker-j/7.0.2/binaries/apache-qpid-broker-j-7.0.2-bin.tar.gz


## Docker
 sample (bad): https://github.com/omallassi/docker-qpid-java