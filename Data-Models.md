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
String - 1 symb = 4 bytes * 255 symbols = 1020 b
Double = 64 bytes

bank_accounts = {bitckoin: double, dollars: double, rubles: double } = 192 + 12 = 202 b
users = {"login": string, password: string, permission: string, bank_account: string, e-mail: string} =5100  + 12 = 5112 b
transaction = {user_id: string, key_pair: string, meta_data: string} = 3060 + 12 = 3072 b

```
**V = S\*5112 + S\*202 + S\*N\*3072 = S\*(5313 + N\*3072)**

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

## Compare models
```
String - 1 symb = 4 bytes * 255 symbols = 1020 b
Float = 4 bytes
int  = 4 b

bank_accounts = {bitckoin: float, dollars: float, rubles: float } = 12 b
users = {"login": string, password: string, permission: string, bank_account: int, e-mail: string} = 4084 b
transaction = {user_id: int, key_pair: string, meta_data: string} = 2044 b
```
**V = S\*12 + S\*4084 + S\*N\*2044 = S\*(4096 + N\*2044)**

Where _S_ - count of users, _N_ - count transactions each user
## Сonsectary
In the related database, our data model has less size than in not related, but we get more capability for extending functionality our application.