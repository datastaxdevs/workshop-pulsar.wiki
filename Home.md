# Workshop Apache Cassandra™ and Apache Pulsar™

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/splash.png?raw=true)

## 📘 Prerequisites

- During this session we will run different labs **without need for you to install anything** by using multiple free Software as a Service (Saas) cloud platforms.

- To use those solutions you will need to signup with a **GITHUB Account.**

- Take a minute to look the menu here on the right, those are all the LABS and steps we will cover, use it to jump to the proper section or come back.

## 🎓 LAB1 - Getting started with Apache Pulsar™

<img src="https://pulsar.apache.org/img/pulsar.svg" width="250" />

As described in the [official website](https://pulsar.apache.org), **Apache Pulsar™** is a cloud-native, distributed messaging and streaming platform originally created at Yahoo! and now a top-level Apache Software Foundation project. To know more you can browse the [reference documentation](https://pulsar.apache.org/docs/en/standalone).

<img src="https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/logo-katacoda-2.png?raw=true" width="300"/>

During this first **lab** you will install the Apache Pulsar from the tarball, create some infrastructures components, then a topic to store messages, then you will read and write messages from it. You don't have to install anything because we leverage on [**Katacoda**](https://www.katacoda.com/) is a platform providing interactive Learning and training for Software Engineers. 

```
ℹ️ Before Starting:
------------------

- 🚨 WARNING : Katacoda may not work on Brave browsers due to cookies being blocked.
You can either use another browser like Chrome of Firefox or disable your ad-blockers.

- 👍 Let us know when you are done
Please give us a 👍 in the youtube chat when you are done.
```

✅ **LAB1-ACTION1**: Open [pulsar scenarios page](https://www.katacoda.com/datastax/courses/pulsar) created by Datastax teams and select the first scenario. *Getting Started with Apache Pulsar™* by clicking `Start Scenario` button.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-1.png?raw=true)

*Click `Start Scenario` as shown with the arrow above*

✅ **LAB1-ACTION2**: Once the scenario page opened you can start the steps by click again to the orange `Start Scenario` button on the left.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-2.png?raw=true)

*Click `START SCENARIO` as shown with the arrow above*

✅ **LAB1-ACTION3**: *(=katacoda step1)* You don't need to copy paste commands. Click a command area on the left panel and it will be pasted it in the terminal on the right panel (Magic !). After executing each commands and **read instructions** you can navigate to the next steps with `CONTNUE`. Proceed with the steps from 1 to 8.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-3.png?raw=true)

*Click commands on the left will copy them on the right. Screenshot above shows you step 1 over 8.*

✅ **LAB1-ACTION4**: Follow instructions of Katacoda scenario step2

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-4.png?raw=true)

*Click commands on the left will copy them on the right. Screenshot above shows you step 2 over 8.*

✅ **LAB1-ACTION5**: Follow instructions of Katacoda scenario step3. Please wait for Pulsar to fully start before clicking continue. You are allowed to make fun on people that do not read instructions in the youtube chat.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-5.png?raw=true)

*Click commands on the left will copy them on the right. Screenshot above shows you step 3 over 8.*

✅ **LAB1-ACTION6**: Follow instructions of Katacoda scenario step4. You will get some warning `Warning: Nashorn engine is planned to be removed from a future JDK release`, this is expected and not harmful. Narshorn is a javascript engine that have been introduced in JDK9 but it will be deprecated. We did some investigations and reason is it is too hard too maintain as the ECMA script evolves fast and the GraalVM'JS implementation is fast enough. [source](https://jaxenter.com/nashorn-javascript-engine-deprecated-145320.html)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-6.png?raw=true)

*Click commands on the left will copy them on the right. Screenshot above shows you step 4 over 8.*


✅ **LAB1-ACTION7**: *(=katacoda step5)* 

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-7.png?raw=true)

*Click commands on the left will copy them on the right. Screenshot above shows you step 5 over 8.*


✅ **LAB1-ACTION8**: *(=katacoda step6)* 

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-8.png?raw=true)

*Click commands on the left will copy them on the right. Screenshot above shows you step 6 over 8.*


✅ **LAB1-ACTION9**: *(=katacoda step7)* 

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-9.png?raw=true)

*Click commands on the left will copy them on the right. Screenshot above shows you step 7 over 8.*


✅ **LAB1-ACTION10**: *(=katacoda step8)* 

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-10.png?raw=true)

*Click commands on the left will copy them on the right. Screenshot above shows you step 8 over 8.*



🚀🚀 **Great !** 🚀🚀 This is it for this first lab and the use of Katacoda for today. You have seen multiple scenarios here if you have still time you can go on or come back later to experiment more patterns with Pulsar. In todays labs we will still use Pulsar but demonstrating other tools. 

👉 Let's now move to the next lab 2️⃣

[![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-4.png?raw=true)](https://github.com/DataStax-Academy/workshop-pulsar/wiki/LAB2_Kesque)




