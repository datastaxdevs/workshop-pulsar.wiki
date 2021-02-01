# 🎓 LAB3 - Saas Apache Cassandra™ with ASTRA

<img src="https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/astra-00-logo.jpg?raw=true" width="250" />

---

#### ✅ STEP 1: Register to Astra Service

`ASTRA` service is available at url [https://astra.datastax.com](https://dtsx.io/workshop). `ASTRA` is the simplest way to run Cassandra with zero operations at all - just push the button and get your cluster. `Astra` offers **5 Gb Tier Free Forever** and you **don't need a credit card** or anything to sign-up and use it. 

- **Register (if needed) and Sign In to Astra** : You can use your `Github`, `Google` accounts or register with an `email`.
Make sure to chose a password with minimum 8 characters, containing upper and lowercase letters, at least one number and special character

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/astra-01-signin.png?raw=true)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/astra-02-createdb1.png?raw=true)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/astra-03-createdb2.png?raw=true)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/astra-04-createdb3.png?raw=true)

![](https://github.com/DataStax-Academy/workshop-pulsar/blob/main/materials/img/astra-05-createdb4.png?raw=true)


#### ✅ STEP 2: Create and configuration your instance (1)

- Choose the **free plan** (**DO NOT CHOOSE FREE SERVERLESS**, as of today it is still in alpha version). 

- The **cloud provider** has been chosen for you (GCP is the only one available in free tier for price reasons).

- **Select the region**: This is the region where your database will reside physically (choose one close to you or your users). For people in EMEA please use `europe-west1` idea here is to reduce latency.

- ** Click `Configure Database`**

![my-pic](https://github.com/DataStax-Academy/battlestax/blob/master/tutorial/creatastra-1.png?raw=true)

You now show a new screen You will find below which values to enter for each field.

![my-pic](https://github.com/DataStax-Academy/battlestax/blob/master/tutorial/creatastra-2.png?raw=true)
- **Fill in the database name** - `myFreetierDb.` While Astra allows you to fill in these fields with values of your own choosing, please follow our reccomendations to make the rest of the exercises easier to follow. If you don't, you are on your own! :)<br/>- **Fill in the keyspace name** - `battlestax`. It's really important that you use the name battlestax here in order for all the exercises to work well. We realize you want to be creative, but please just roll with this one today.<br/>- **Fill in the Database User name** - `battle_user`. Note the user name is case-sensitive. Please use the case we suggest here.<br/>- **Fill in the password** - `battle_password1`. Fill in both the password and the confirmation fields. Note that the password is also case-sensitive. Please use the case we suggest here.<br/>- **Create the database**. Review all the fields to make sure they are as shown, and click the **`Create Database`** button.<br/><br/>You will see your new database `Pending` in the Dashboard.<br/>![my-pic](https://github.com/DataStax-Academy/battlestax/blob/master/tutorial/creatastra-3.png?raw=true)<br/><br/>The status will change to `Active` when the database is ready, this will only take 2-3 minutes. You will also receive an email when it is ready.<br/></details>|

```sql
describe keyspaces
```

```sql
use pulsar
```

```sql
CREATE TABLE pulsar.products (
    id text PRIMARY KEY,
    description text
) 
```

```sql
SELECT id,value FROM pulsar.products;
```




