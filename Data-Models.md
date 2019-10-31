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
    * key_pair
    * info
## Estimating data size
![Data size](https://github.com/moevm/nosql2h19-blockchain/blob/dev/images/DataSize.jpg)

## Model redundancy
```
ObjectId = 12 bytes 
String - 1 symb = 4 bytes * 255 symbols = 1020 b
Double = 64 bytes

bank_accounts = 98208 b
users	      = 4608 b
```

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

## Сonsectary