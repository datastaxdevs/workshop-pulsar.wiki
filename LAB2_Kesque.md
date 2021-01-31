# 🎓 LAB2 - Apache Pulsar™ as a service with Kesaue.com

<img src="https://static.kafkaesque.io/wp-content/uploads/2020/06/kesque_logo.svg" width="250" />

---

#### ✅ STEP 1: Sign up to Kesque.com

[https://kesque.com](https://kesque.com/) is a Cloud Messaging service, fully managed and Powered by Apache Pulsar®. It provides a free tier that you can without any credit card.

Open [https://kesque.com](https://kesque.com/) and locate the `TRY FOR FREE` button on the top right hand corner.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-00-web.png?raw=true)

Register using existing account such as LinkedIn, Github, Twitter or create a new account with you address mail. As you have no tenant yet you will be redirected to the tenant creation page.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-01-login.png?raw=true)

#### ✅ STEP 2: Create a Tenant

kesque-astra-demo

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-02-createtenant1.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-03-createtenant2.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-04-createtenant3.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-05-createtenant4.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-06-createtenant5.png.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-07-dashboard.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-08-plan.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-09-cluster.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-10-namespace.png?raw=true)

## 3. Create a topic

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-11-topic1.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-12-topic2.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-13-topic3.png?raw=true)

## 4. Create a Producer

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-14-token.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-15-codesample.png?raw=true)

GITPODS 
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-16-producer.png?raw=true)

## 5. Create a consumer

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-17-consumer.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-18-both.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-19-subscription.png?raw=true)

```json
{
"type": "record",
"name": "MyBean",
"namespace": "com.datastax.pulsar.pulsar_demo.MyProducer",
"fields": [
{
"name": "id",
"type": [
"null",
"string"
],
"default": null
},
{
"name": "value",
"type": [
"null",
"string"
],
"default": null
}
]
}
```

## 6. Send messages from User interface


Move to LAB3
