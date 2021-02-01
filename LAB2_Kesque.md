# 🎓 LAB2 - Apache Pulsar™ as a service with Kesque.com

<img src="https://static.kafkaesque.io/wp-content/uploads/2020/06/kesque_logo.svg" width="250" />

---

#### ✅ STEP 1: Sign up to Kesque.com

[https://kesque.com](https://kesque.com/) is a Cloud Messaging service, fully managed and Powered by Apache Pulsar®. It provides a free tier that you can use without providing any credit card.

Open [https://kesque.com](https://kesque.com/) and locate the `TRY FOR FREE` button on the top right hand corner.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-00-web.png?raw=true)

Register using existing account such as LinkedIn, Github, Twitter or create a new account with you address mail.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-01-login.png?raw=true)

#### ✅ STEP 2: Create a Tenant

As you have no tenant yet you will be redirected to the tenant creation page. 

- For the tenant name you can pick what you like, i chose `kesque-astra-demo`, then **click `NEXT`**

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-02-createtenant1.png?raw=true)

- For the datacenter name **YOU MUST PICK `uswest2.aws`**, **click `NEXT`**

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-03-createtenant2.png?raw=true)

- Next screen will ask you to accept the general conditions by `checking the checkbox`. **click `NEXT`**

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-04-createtenant3.png?raw=true)

- You got a summary screen, if you are ok with the values **click `Confirm`**

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-05-createtenant4.png?raw=true)

- Once ready. your get the following page, **click `Let's GO`**

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-06-createtenant5.png?raw=true)

#### ✅ STEP 3: Discover your cluster

Let's open the different items in menu on the left to list which objects have been created for us. (*SPOILER ALERT:it might be the same as we use for the **LAB1**)*

- Click the item `Dashboard` in the left menu. The dashboard shows you that we picked the datacenter `uswest2-AWS` and reminds the name of your tenant (for me `kesque-astra-demo`)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-07-dashboard.png?raw=true)

-  Click the item `Plans` in the left menu. It shows that we are using the free tier

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-08-plan.png?raw=true)

-  Click the item `Clusters` in the left menu. It shows that the only object in the cluster as of now is a namespace

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-09-cluster.png?raw=true)

-  Click the item `Namespaces` in the left menu. It shows the empty namespace `local-uswest2-aws` which is the concatenation of `local` and the name of your datacenter. `uswest2-aws`

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-10-namespace.png?raw=true)

#### ✅ STEP 4: Create a topic

- Click the item `Topics` in the left menu. Click the `+ Topic` button to open the creation popup.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-11-topic1.png?raw=true)

- Provide topic name. We recommend to use **`astra`** it will be easier for mapping definition later. There is no need to check the *Partitioned* checkbox as in the free tier we are working on a single datacenter/namespace. **Click OK**. 

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-12-topic2.png?raw=true)

- The topic is now created and you can note that it has no producer, nor consumer. **Let's change that.**

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-13-topic3.png?raw=true)

*Above, sample output no actions required*

#### ✅ STEP 5: Create a Producer

To connect to **Kesque** service you need 3 things:

- A **Service URL** based on the datacenter name `pulsar+ssl://uswest2.aws.kafkaesque.io:6651`. 

```
ℹ️ We are using the pulsar binary protocol but HTTP(https://uswest2.aws.kafkaesque.io:8085)
and websockets (wss://uswest2.aws.kafkaesque.io:8001) are also available 
(cf dashboard screen).
```

- The **topic URL** that will will build with the following pattern:

```
persistent://<tenant_name>/<datacenter_name>/<topic_name>
```

- An **Authentication token**. 

To retrieve this one click the item `Credentials` in the left menu. Then click the banner `Click to show connect token`. You can copy the value of the token in your clipboard using the ellipsis on the right. **For me** the authentication token looks like:

```
eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJrZXNxdWUtYXN0cmEtZGVtby1jbGllbnQtNjAxNWRmODViODU5OCJ9.
m_FIe8kDrxUVPafsEyosLlnqllu5x7arDYeI7h9ag3GxCRrTELI_x9eTbfZ3TPdlI_i9m7Beu0VXsHLIt7u2Ji
hqvOXNUPqduKxs7y4_P3k0VfYOy3r8d9NRKParbNbVJqES_BsfF6DFOZIu1tdRAoitVQxbfLN42LgwqM3R8IBn
xpjJyGRjJA6VzPeh5QfZPtNLccqL_7Pt97tbL2YC9mYTFagSV68zsDEWbmRApkfzbMV5tgQuJZH4QBh_jHa9xs
TdWy5Adxkfv-ch_gAzhqnAOdnsY6SiimYJ2nlsiDfSL6-3jIJasJ2QAplk8TBumpRJN6SP4cAry6WWQSYvQ
```

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-14-token.png?raw=true)

- Click the item `Codes Samples` in the left menu. There you find instructions to create producer and consumer in multiple languages. I pick JAVA because this is where I am the more at ease but you can try with another language (we won't provide code for those)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-15-codesample.png?raw=true)

- To work with Java we will use [Gitpod](https://www.gitpod.io/). It is an IDE 100% online based on Eclipse Theia. To initialize your environment simply click on the button below *(CTRL + Click to open in new tab)* You will be asked for you github account.

[![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/DataStax-academy/workshop-pulsar)

- One the project and locate the file `application.properties` in the folder `src/main/resources`

```ini
# ---------------------------------------
# Configuration of your Kesque tenant
# ---------------------------------------
kesque.service_url=pulsar+ssl://uswest2.aws.kafkaesque.io:6651
kesque.tenant_name=kesque-astra-demo
kesque.namespace=local-uswest2-aws
kesque.topic_name=astra
kesque.authentication_token=<Your token>
```

Open the class `com.datastax.pulsar.SimplePulsarProducer` and check that the code match the sample codes provided in the user interface. You might notice multiple differences:

- We loaded the properties in an object called `DemoKesqueConfiguration`. It can be reuse in multiple code we will execute.

- We send a structured Object (named `DemoBean`) and not a basic String or a JSON string. The producer is clever enough to marchall and unmarshall beans based on a schema.

- We used as less third party dependencies as possible to keep the code focused on Pulsar only,

```java
```

- Execute the following class to run the producer:

```bash
mvn exec:java -Dexec.mainClass=com.datastax.pulsar.SimplePulsarProducer 
```

Expected output in the console
```
```

Expected output in the user interface
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-16-producer.png?raw=true)

#### ✅ STEP 6: Create a consumer

```bash
mvn exec:java -Dexec.mainClass=com.datastax.pulsar.SimplePulsarConsumer
```

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-17-consumer.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-18-both.png?raw=true)
![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/kesque-19-subscription.png?raw=true)

```json
{
  "type": "record",
  "name": "MyBean",
  "namespace": "com.datastax.pulsar.pulsar_demo.MyProducer",
  "fields": [
    { "name": "id", "type": ["null","string"],"default": null},
    { "name": "value", "type": ["null", "string"], "default": null}
  ]
}
```

#### ✅ STEP 7: Producer and consumer 

<p align="center">
<a href="https://github.com/DataStax-Academy/workshop-pulsar/wiki/LAB3_Astra">
 <img src="https://dabuttonfactory.com/button.png?t=Move+to+lab3&f=Calibri-Bold&ts=20&tc=fff&hp=45&vp=20&c=11&bgt=unicolored&bgc=15d798" />
</a>
</p>
