#### ✅ STEP 1: Create a sink

1. Select **`Sinks > Add`** in the menu on the left side

2. In the `SINKS` box select `cassandra-enhanced`, you might notice than Pulsar already manage a lot of different technologies. Today we will use the SINK implemented by Datastax.

3. In field `cloud.secureConnectBundle` upload the secureBundle zip file **you downloaded on previous lab**.

4. In field `auth.username` provide the astra user name **`astraUser`**

5. In field `auth.password` provide the astra user name **`astraPassword1`**

This is what it looks like on the user interface:

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-01-addsink1.png?raw=true)

6. In field `topics` provide the topic name we created **`astra`**

7. Set field `verbose` to **`true`**, it is useful for the logs.

8. Click on the banner `click for extra settings` and create some keys

| Key  | Value
|---|---|
| topic.astra.pulsar.products.mapping | id=value.id,description=value.value |
| ignoreErrors | ALL |

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-03-addsink3.png?raw=true)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-04-addsink4.png?raw=true)

9. Disable Auto Ack

10. Provide Topic name

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-02-addsink2.png?raw=true)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-05-addsink5.png?raw=true)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-02-addsink2.png?raw=true)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-06-created1.png?raw=true)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-07-created2.png?raw=true)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-08-created3.png?raw=true)

#### ✅ STEP 2: Validate data is in the DB

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-09-astra.png?raw=true)


#### ✅ STEP 3: Check Datastax Studio


👏👏 Bravo ! 👏👏 This is it for `lab4. 

<p align="center">
<a href="https://github.com/DataStax-Academy/workshop-pulsar/wiki/LAB5_Resources">
 <img src="https://dabuttonfactory.com/button.png?t=Move+to+the+end+RESOURCES&f=Calibri-Bold&ts=20&tc=fff&hp=45&vp=20&c=11&bgt=unicolored&bgc=15d798" />
</a>
</p>