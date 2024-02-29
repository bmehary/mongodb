# README #

Mongo DB example container for testing

### Websites

#### Mongo Express 
http://localhost:8081

#### Query Documents
https://www.mongodb.com/docs/manual/tutorial/query-documents/


### Commands

#### Launch interactive bash
`
docker run --rm -it --net=host mongo bash
`

#### Launch `mongosh` session

`
mongosh -u mongo -p password
`
### Mongo Commands

#### Show databases
`show dbs`

#### Show collections
`show collections`

#### Set active database
`use <db>`

#### Select all docs in collection
`db.inventory.find( {} )`

#### Insert Many (dummy data)
```
db.inventory.insertMany([
   { item: "journal", qty: 25, size: { h: 14, w: 21, uom: "cm" }, status: "A" },
   { item: "notebook", qty: 50, size: { h: 8.5, w: 11, uom: "in" }, status: "A" },
   { item: "paper", qty: 100, size: { h: 8.5, w: 11, uom: "in" }, status: "D" },
   { item: "planner", qty: 75, size: { h: 22.85, w: 30, uom: "cm" }, status: "D" },
   { item: "postcard", qty: 45, size: { h: 10, w: 15.25, uom: "cm" }, status: "A" }
]);
```
