# The Purpose for Every application.yml Property

## 1. Server Properties
* **port**: custom port for the Sync Service
## 2. Spring Configuration Properties 
* **[main](https://docs.spring.io/spring-boot/docs/current/reference/html/appendix-application-properties.html)**:  
    * **allow-bean-definition-overriding**: true - bean overriding is a default behavior that happens when we define a bean within an ApplicationContext which has the same name as another bean. It works by simply replacing the former bean in case of a name conflict.
    * **banner**: "off" - Mode used to display the banner when the application runs. If "off", the banner is not displayed.
* **application**: 
    * **name**: The name of the application. This is set so that that one can register the application for Eureka registration.
* **[rabbitmq](https://www.rabbitmq.com/#getstarted)**:
    * **host**: the host URL for the RabbitMQ instance that was set up
    * **port**: the port that is set for the RabbitMQ instance when setting up RabbitMQ messaging queues 
    * **username**: the username for the RabbitMQ account
    * **password**: the password for the RabbitMQ account
    * **queue-listener**: the name of the messaging queue that the Survey Service is consuming form response survey data from
* **data**:
    * **mongodb**: the driver class name for the relational database being used
      * **uri**: the Mongo database URI. When set, host and port are ignored.
      * **database**: the Mongo database name.
* **mail** (used for sending out emails using mailtrap.io): Note that this method was not used at all for sending out email notifications
    * **protocol**: smtp
    * **host**: ${mail_host}
    * **port**: ${mail_port}
    * **username**: ${mail_username}
    * **password**: ${mail_password}
    * **properties**:
      * **mail**:
        * **smtp**:
          * **auth**: true
          * **starttls**:
            * **enable**: true
## 3. Eureka Properties 
* **client**:
  * **registerWithEureka**: true - Indicates whether or not this instance should register its information with eureka server for discovery by others. In some cases, you do not want your instances to be discovered whereas you just want do discover other instances.
  * **fetchRegistry**: true - Eureka clients fetch the service registry from the Eureka server so it can discover other services and communicate with them. 
  * **service-url**:
    * **defaultZone**: string fallback value that provides the service URL for any client that does not express a preference
* **instance**:
    * **hostname**: ${HOSTNAME:${spring.application.name}}
    * **preferIpAddress**: false
    * **[instanceId](https://user-images.githubusercontent.com/56474640/87254867-fdf14a80-c453-11ea-8ede-2c7d75657334.png)**: ${spring.application.name}:${vcap.application.instance_id:${spring.application.instance_id:${random.value}}}:${server.port}
## 4. Survey Service Configuration properties or Environment variables used WITHIN the Code  
* **[scheduler_cron_pattern](https://www.baeldung.com/spring-scheduled-tasks)**: used for configuring the task of sending out email notifications to run at a particular time every week
* **receiveEmailList_baseUrl**: the base URL used to receive the list of emails of active training associates when calling the GET method found in a controller in the Training Service 
* **receiveEmailList_endpoint**: the endpoint of the GET method that is called to recieve the list of emaisl of active training associates
* **email_service**: 
  * **username**: the username (email address) of the email account that is used to send out email notifications to associates.
  * **password**: the password of the email account that is used to send out email notifications to associates. 