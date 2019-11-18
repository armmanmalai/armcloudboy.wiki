### Maven Project see in this link below
[https://github.com/armmanmalai/armcloudboy/tree/master/SpringActiveMqBroker](https://github.com/armmanmalai/armcloudboy/tree/master/SpringActiveMqBroker)

### ActvieMQ Broker Service
to enable service see: 
com.arm.cloudboy.services.SpringActiveMqBroker.config.ActiveMQBrokerServiceConfig

the config will be refer: resources/static/activemq-persit-off.xml

ActiveMQ Config can refer: https://activemq.apache.org/xml-configuration


***

### JMS Client Test
Configure JMS Client:  com.arm.cloudboy.services.SpringActiveMqBroker.client.config.JMSClientConfigure

Produceer Example: com.arm.cloudboy.services.SpringActiveMqBroker.service.SenderThread

Consumer Example: com.arm.cloudboy.services.SpringActiveMqBroker.service.TestJmsReceiver


### Monitoring in QUE
com.arm.cloudboy.services.SpringActiveMqBroker.controller.QueMonitoringController

monitoring ref: https://activemq.apache.org/jmx