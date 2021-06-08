# Create an instance of RabbitMQ

📌 Sign in on [cloudamqp.com](https://www.cloudamqp.com)

📌 Log in, click on CloudAMQP to go to the instances page, then click on "+ Create New Instance"

   ![create new instance](https://i.imgur.com/L5tpVbt.png)

📌 Name the instance, select the free plan and click on "Select Region"

   ![instance plan](https://i.imgur.com/GMapMOn.png)

📌 Select a region and click on "Review". In the next page click on "Create Instance"

   |  ![instance region](https://i.imgur.com/1Kq7Xl1.png) | ![create instance](https://i.imgur.com/pp64Hwo.png) |
   |------------------------------------------------------|-----------------------------------------------------|

Now you've created an instance click on it and go to the instance details.

There you will find all the RabbitMQ keys you are gonna need to set the Clancy up (save for later). They are the following:

| application.properties variables|RabbitMQ Instance Details Values|
|-|-|
|RABBIT_HOSTNAME|Host|
|RABBIT_USERNAME|User & Vhost|
|RABBIT_PASSWORD|Password|
|RABBIT_VIRTUALHOST|User & Vhost|
|RABBIT_CONNECTION_TIMEOUT|30000|
|RABBIT_REQUEST_HEARTBEAT|30|
|RABBIT_QUEUE_TTL|86400000|