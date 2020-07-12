# The Purpose for Every application.yml Property

## 1. Server Properties
* **port**: custom port for the Sync Service
## 2. Spring Configuration Properties 
* **[codec](https://docs.spring.io/spring-integration/reference/html/codec.html#:~:text=Customizing%20Kryo-,Codec,objects%20need%20not%20implement%20Serializable%20.)**:  
    * **max-in-memory-size**: One sets a maximum in-memory size so that one doesn't exceed the limit on max bytes to buffer when calling a JSON REST API (that has a large response size).
* **application**: 
    * **name**: The name of the application. This is set so that that one can register the application for Eureka registration.
* **[rabbitmq](https://www.rabbitmq.com/#getstarted)**:
    * **host**: the host URL for the RabbitMQ instance that was set up
    * **port**: the port that is set for the RabbitMQ instance when setting up RabbitMQ messaging queues 
    * **username**: the username for the RabbitMQ account
    * **password**: the password for the RabbitMQ account
* **datasource**:
    * **driverClassName**: the driver class name for the relational database being used
    * **url**: the URL for the database instance that is used to connect to the database. For AWS, this is now as the hostname or **endpoint**.
    * **username**: the username that was configured for the RDS database
    * **password**: the password that was configured for the RDS database
* **jpa**:
    * **properties**:
      * **hibernate**:
        * **dialect**: given the RDS database being used, one states the language (or dialect) being used for querying (such as MySQL or PostgreSQL).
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
* **rabbitMQ-config**:
  * **formResponseQueue**: name of the RabbitMQ messaging queue that sends form responses survey data to the Survey Service
  * **batchDataQueue**: name of the RabbitMQ messaging queue that sends Caliber batch data to the Training Service
  * **formResponseRoutingKey**: name of the routing key for the RabbitMQ messaging queue that sends form responses survey data to the Survey Service
  * **batchDataRoutingKey**: name of the routing key for the RabbitMQ messaging queue that sends Caliber batch data to the Training Service
  * **formResponseExchange**: name of the exchange for the RabbitMQ messaging queue that sends form responses survey data to the Survey Service 
  * **batchDataExchange**: name of the exchange for the RabbitMQ messaging queue that sends Caliber batch data to the Training Service 
* **sheets-service-config**:
  * **clientID**: the Google client ID used to make requests to the Google API
  * **scopes**: the URL that identifies the scope of access the Survey Service has when accessing Google Sheets data
  * **credentialsFilePrefix**: the file name of the .p12 Google Service account's credentials file
  * **credentialsFileSuffix**: the suffix of the .p12 Google Service account's credentials file
  * **spreadSheetID**: the ID of the Google Sheets spreadsheet that the Sync Service is accessing via the Google Sheets API
* **scheduler**:
  * **[fixedDelay](https://www.baeldung.com/spring-scheduled-tasks)**: used for configuring a sync to run after a fixed delay

spring:
  main:
    allow-bean-definition-overriding: true
    banner-mode: "off"

  application:
    name: ${application_name:SurveyService}

  rabbitmq:
    host: ${rabbitmq_host}
    port: ${rabbitmq_port}
    username: ${rabbitmq_username}
    password: ${rabbitmq_password}
    queue-listener: ${rabbitmq_queue_listener:FormResponse-Queue}

  data:
    mongodb:
      uri: ${mongodb_url}
      database: ${mongodb_database}
      
  mail:
    protocol: smtp
    host: ${mail_host}
    port: ${mail_port}
    username: ${mail_username}
    password: ${mail_password}
    properties:
      mail:
        smtp:
          auth: true
          starttls:
            enable: true

survey_service:
  scheduler_cron_pattern: ${scheduler_cron_pattern:0 0 10 * * MON}
  receiveEmailList_baseUrl: ${receiveEmailList_baseUrl:"http://localhost:8086"}
  receiveEmailList_endpoint: ${receiveEmailList_endpoint:"/associate/active-emails"}

  email_service:
    username: ${email_service_username}
    password: ${email_service_password}