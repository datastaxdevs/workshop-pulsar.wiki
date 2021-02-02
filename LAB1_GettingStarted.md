# 🎓 LAB1 - Getting started with Apache Pulsar™

<img src="https://pulsar.apache.org/img/pulsar.svg" width="250" />

---

As described in the [official website](https://pulsar.apache.org), **Apache Pulsar™** is a cloud-native, distributed messaging and streaming platform originally created at Yahoo! and now a top-level Apache Software Foundation project. To know more about the project you can browse the [reference documentation](https://pulsar.apache.org/docs/en/standalone).

<img src="https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/logo-katacoda-2.png?raw=true" width="300"/>

During this first **lab** you will install Apache Pulsar from the tarball, create some infrastructure components, then a topic to store messages, then you will read and write messages from it. You don't have to install anything because we leverage [**Katacoda**](https://www.katacoda.com/), a platform providing interactive learning and training for Software Engineers. 

```
ℹ️ Before Starting
---------------------

- 🚨 WARNING : Katacoda may not work on Brave browsers due to cookies being blocked.
You can either use another browser like Chrome of Firefox or disable your ad-blockers.

- 👍 Let us know when you are done
Please give us a 👍 in the youtube chat when you are done.
```

#### ✅ Open Scenario

- Open the pulsar scenarios web page in a new tab of your browser (right-click or ctrl-click on Mac when opening the link) [https://www.katacoda.com/datastax/courses/pulsar](https://www.katacoda.com/datastax/courses/pulsar)

- Select the first scenario. ***Getting Started with Apache Pulsar™*** by clicking on `Start Scenario` button.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-1.png?raw=true)

#### ✅ Start Scenario

The scenario starts with a short overview and an estimate of the time needed here **15 minutes**. Click on the orange button `Start Scenario` at the bottom of the instructions.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-2.png?raw=true)

*Click `START SCENARIO` as shown with the arrow above*

#### ✅ STEP 1: Install Pulsar

Welcome to the first step of the Katacoda scenario **Install Pulsar**. You don't need to copy the commands. Click a command area on the left panel and it will be pasted in the terminal on the right panel (Magic !). 

After executing each command and **read related instructions** you can navigate to the next phase by clicking `CONTINUE`. During this step 1 you will download the [distribution 2.6.2](https://archive.apache.org/dist/pulsar/pulsar-2.6.2/apache-pulsar-2.6.2-bin.tar.gz) of Pulsar using linux command [wget](https://www.tutorialspoint.com/unix_commands/wget.htm). Then, you will untar the archive using linux command [tar](https://www.tutorialspoint.com/unix_commands/tar.htm).

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-3.png?raw=true)

*Execute commands with a simple click*

#### ✅ STEP 2: Configure Pulsar

This screen will help you **Configure Pulsar** to fit the limitations of the Katacoda environment.

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-4.png?raw=true)

*Execute commands as shown above*

#### ✅ STEP 3: Run Pulsar

In this **Run Pulsar** screen it is now time to start Pulsar. Please wait for Pulsar to fully start before clicking continue. You are allowed to make fun of people that do not read instructions in the youtube chat 🤭

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-5.png?raw=true)

*Execute commands as shown above*

#### ✅ STEP 4: Browse the Cluster

Here you will use the `pulsar-admin` tool. Note that You will get some warning `Warning: Nashorn engine is planned to be removed from a future JDK release`, this is expected and not harmful. Nashorn is a javascript engine that have been introduced in JDK9 but will be deprecated. It is too hard to maintain as the ECMA script specifications move fast and `GraalVM'JS` implementation is fast enough. [source](https://jaxenter.com/nashorn-javascript-engine-deprecated-145320.html)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-6.png?raw=true)

*Execute commands as shown above*

#### ✅ STEP 5: Create a topic

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-7.png?raw=true)

*Execute commands as shown above*

#### ✅ STEP 6: Create a Consumer

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-8.png?raw=true)

*Execute commands as shown above*

#### ✅ STEP 7: Create a Producer

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-9.png?raw=true)

*Execute commands as shown above*

#### ✅ STEP 8: Send and received more messages

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-10.png?raw=true)

*Execute commands as shown above*

#### ✅ End the Scenario

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-11.png?raw=true)

*End scenario with `NEXT SCENARIO`*

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/katacoda-scenario-12.png?raw=true)

🚀🚀 **Great !** 🚀🚀 This is it for this first lab and the use of Katacoda for today. You have seen multiple scenarios here if you have still time you can go on or come back later to experiment more patterns with Pulsar. In todays labs we will still use Pulsar but demonstrating other tools. 

👉 Let's now move to the next lab 2️⃣

<p align="center">
<a href="https://github.com/DataStax-Academy/workshop-pulsar/wiki/LAB2_Kesque">
 <img src="https://dabuttonfactory.com/button.png?t=Move+To+lab2+KESQUE&f=Calibri-Bold&ts=20&tc=fff&hp=45&vp=20&c=11&bgt=unicolored&bgc=15d798" />
</a>
</p>

