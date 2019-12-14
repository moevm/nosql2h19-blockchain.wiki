## DB schema
![Schema](https://github.com/moevm/nosql2h19-blockchain/blob/dev/images/Diagram.png)
## Entities list of model
* Users
* Bank accounts
* Transactions
## Description of collections, data type and entities
* Users - a collection of users our wallet consists of 5 fields:
    * login - text
    * password - text
    * permition - text
    * bank_account - ObjectId 
    * e-mail - text
* Bank accounts - a collection of bank account our wallet consist of different resurses wich user own:
    * bitckoin - double
    * dollars - double
    * rubles - double
* Transactions
    * user_id
    * key_pair
    * info
## Estimating data size
![Data size](https://github.com/moevm/nosql2h19-blockchain/blob/dev/images/DataSize.jpg)

## Model redundancy
```
ObjectId = 12 bytes
String - 1 symb = 4 bytes * 10 symbols = 40 b
Double = 8 bytes

users = {"login": string, password: string, permission: string, e-mail: string} = 40 b
bank_accounts = {"user_id": string, bitckoin: double, dollars: double, rubles: double } = 64 b
transaction = {user_id: string, key_pair: string, meta_data: string} = 120 b

```
**"Clean" data volume**
**V = S\*40 + S\*64 + S\*N\*120 = S\*(104 + N\*120)**

**Actual volume**
**V = S\*173 + S\*44 + S\*N\*200 = S\*(213+ N\*200)**

Where _S_ - count of users, _N_ - count transactions each user

| Actual volume | "Clean" data volume | Diff |
|---|---|---|
| 113.01 KB | 102.8 KB | 5.8 KB |

## The direction of growth of the model with an increase in the number of objects of each entity.
As the database grows, the entity users will grow faster compared to the bank account, because it has two indexes.

## Queries to model, which realize sceneries of uses
``` python
db.users.find_one({"login": login})
db.users.update_one(
{"_id": user_id},
           {"$set": {"password": password, "e-mail" : e_mail}}
)
db.bank_accounts.delete_one({"_id": user["bank_account"]})
db.bank_accounts.insert_one(init_bank_account).inserted_id
db.users.create_index([("login", pymongo.ASCENDING)], unique=True)
db.bank_accounts.update_one({"_id": instance_user_from["bank_account"]}, { "$inc": {resources: -value_remitt}})
```
## An analogue of the data model for SQL DBMS
![SQL](https://github.com/moevm/nosql2h19-blockchain/blob/dev/images/model.png)

```MySQL
insert into Users (login, password, permition, `e-mail`, bank_account_id) values ("akuma", "123ads", "admin", "akuma@mail.com", 1);
insert into `Bank accounts` (Bitcoin, Dollars, Rubles, `Key`) values (12.1, 0.0, 1.0, "sdsdfsfSDsfsfqe");
insert into Transaction (Bitcoin, Dollars, Rubles, `Key`) values ("sdsdfsfSDFsf3esf3", "27.11.19-23:19");
update `Bank accounts` set Bitcoin = 9, Dollars = 120 where id = 8;
select  login, bank_account_id, Bitcoin  from `Bank accounts` bk join  Users u on  bk.id = u.bank_account_id;
select count(`permition`) as CountUsers from Users where `permition`="user";
select  login,  `Key`, metadata from `Bank accounts` bk join  Users u on bk.id = u.bank_account_id join Transaction t on t.`key` = bk.`Key`;
```

## Compare models
```
String - 1 symb = 4 bytes * 10 symbols = 40 b
Float = 4 bytes
int  = 4 b
foregion key users = 2*int
foregion key transactions = string = 40 b

bank_accounts = {bitckoin: float, dollars: float, rubles: float } = 12 b
users = {"login": string, password: string, permission: string, bank_account: int, e-mail: string} = 164 b
transaction = {user_id: int, key_pair: string, meta_data: string} = 24 b
```
**"Clean" data volume**
**V = S\*12 + S\*164 + S\*N\*24 = S\*(176 + N\*24)**

**Actual volume = S\*12 + S\*8 + S\*164 + S\*N\*(24 + 40) = S\*(184 + N\*64)**

Where _S_ - count of users, _N_ - count transactions each user
## Сonsectary
In the related database, our data model has less size than not related, but we get more capability for extending the functionality of our application.