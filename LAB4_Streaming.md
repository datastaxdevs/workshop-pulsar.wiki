#### ✅ STEP 1: Create a sink

1. Select **`Sinks > Add`** in the menu on the left side

2. In the `SINKS` box select **`cassandra-enhanced`**, you might notice than Pulsar already manage a lot of different technologies. Today we will use the SINK implemented by Datastax.

3. In field **`cloud.secureConnectBundle`** upload the secureBundle zip file **you downloaded on previous lab**.

4. In field **`auth.username`** provide the astra user name **`astraUser`**

5. In field **`auth.password`** provide the astra user name **`astraPassword1`**

This is what the user interface looks like for those first fields. 

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-01-addsink1.png?raw=true)

Now scroll to the bottom of the page to keep entering the following settings:

6. In field **`topics`** provides the topic name we created in LAB2 **`astra`**

7. Set field **`verbose`** to **`true`**, it is useful to show the log on the user interface.

8. Click on the banner **`click for extra settings`** (yes this is a button) we will form inside the create keys.

9. Create key **`topic.astra.pulsar.products.mapping`** with the value `id=value.id,description=value.value` and then click **`ADD KEY`**. 

```
ℹ️ Information
---------------
This key describes the mapping between Cassandra Table and pulsar Topic. 
- Key NAME follows pattern `<topic>.<topic_name>.<cassandra_keyspace_name>.<cassandra_table_name>.mapping`. 
- Key VALUE follows pattern `<colum_name>=value.<json_field_path>, ...`
```

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-03-addsink3.png?raw=true)

10. Create key **`ignoreErrors`** with the value `ALL` and then click **`ADD KEY`**. If a message does not match with the expecting schema/mapping the subscription Pulsar => Cassandra will loop on this message by default *(idea is to not loose messages)*. Here in dev we can afford raising errors.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-04-addsink4.png?raw=true)

11. Below the custom keys table locate the check box **`Auto Ack`** ans disable it.

12. In the **Input Topics (at least one) section change default **Topic** value from *cassandra-enhancedSink-input* to **`astra`**. You do not need to change the namespace, simply click **`ADD TOPIC`**.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-05-addsink5.png?raw=true)

This is a lot of steps ! This is what look like the form when you completed steps from **`6`** to **`12`**

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-02-addsink2.png?raw=true)


#### ✅ STEP 2: Check that the sink in working in **Kesque**

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-06-created1.png?raw=true)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-07-created2.png?raw=true)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-08-created3.png?raw=true)


#### ✅ STEP 2: Check that the sink in working in **Astra**

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/streaming-09-astra.png?raw=true)


#### ✅ STEP 3: Check Datastax Studio


👏👏 Bravo ! 👏👏 This is it for `lab4. 

<p align="center">
<a href="https://github.com/DataStax-Academy/workshop-pulsar/wiki/LAB5_Resources">
 <img src="https://dabuttonfactory.com/button.png?t=Move+to+the+end+RESOURCES&f=Calibri-Bold&ts=20&tc=fff&hp=45&vp=20&c=11&bgt=unicolored&bgc=15d798" />
</a>
</p>