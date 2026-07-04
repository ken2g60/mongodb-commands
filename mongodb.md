> show dbs
> use database-name
> show collections
> db.dropDatabase()
> brew services start mongodb-community
> brew services stop mongodb-community
> mongosh
> use collection-name
> db.database-collection.insertOne({name: "ken", info: {location: "accra"}})
> db.database-collection.find()
> db.database-collection.find().pretty()

Database
Collection -> table
Documents -> data

https://www.youtube.com/watch?v=mV3qKK4b7iI&list=RDmV3qKK4b7iI&start_radio=1

shell

> db.flights.insertOne({})
> db.flights.find().pretty() -> all
> db.flightData.findOne({ \_id: ObjectId("6a1e2cf38178db45aed44acb")})

BSON binary data
-- create
insertOne(data, options)
insertMany(data, options)

-- read
find(filter, options)
findOne(filter, options)

-- update
updateOne(filter, data, options)
updateMany(filter, data, options)
replaceOne(filter, data, options)

-- delete
deleteOne(filter, options)
deleteMany(filter, options)

> db.flightData.deleteOne({departureAirport: "TXL"})
> db.flightData.deleteOne({\_id: ObjectId("")})
> db.flightData.updateOne({distance: 2000}, {$set: {marker: "delete"}})
> db.flightData.updateMany({}, {$set: {marker: "delete" }})
> db.flightData.find().pretty()

```json
    db.flightData.insertMany([
    {
        "departureAirport": "MUC",
        "arrivalAirport": "SFO",
        "aircraft": "Airbus A380",
        "distance": 12000,
        "intercontinental": true
    },
    {
        "departureAirport": "LHR",
        "arrivalAirport": "TXL",
        "aircraft": "Airbus A320",
        "distance": 950,
        "intercontinental": false
    }
])
```

> db.flightData.find().pretty()
> db.flightData.find({name: "Max"})
> db.flightData.findOne({distance: {$gt: 1200000}}).pretty()
> db.flightData.update({ _id: ObjectId("")}, {$set: { delayed: true }})

````json
db.flightData.replaceOne({ _id: ObjectId("5544334443")}, {
        "departureAirport": "MUC",
        "arrivalAirport": "SFO",
        "aircraft": "Airbus A380",
        "distance": 12000,
        "intercontinental": true
    })
    ```
````

```json
db.passengers.insertMany(
[
  {
    "name": "Max Schwarzmueller",
    "age": 29
  },
  {
    "name": "Manu Lorenz",
    "age": 30
  },
  {
    "name": "Chris Hayton",
    "age": 35
  },
  {
    "name": "Sandeep Kumar",
    "age": 28
  },
  {
    "name": "Maria Jones",
    "age": 30
  },
  {
    "name": "Alexandra Maier",
    "age": 27
  },
  {
    "name": "Dr. Phil Evans",
    "age": 47
  },
  {
    "name": "Sandra Brugge",
    "age": 33
  },
  {
    "name": "Elisabeth Mayr",
    "age": 29
  },
  {
    "name": "Frank Cube",
    "age": 41
  },
  {
    "name": "Karandeep Alun",
    "age": 48
  },
  {
    "name": "Michaela Drayer",
    "age": 39
  },
  {
    "name": "Bernd Hoftstadt",
    "age": 22
  },
  {
    "name": "Scott Tolib",
    "age": 44
  },
  {
    "name": "Freddy Melver",
    "age": 41
  },
  {
    "name": "Alexis Bohed",
    "age": 35
  },
  {
    "name": "Melanie Palace",
    "age": 27
  },
  {
    "name": "Armin Glutch",
    "age": 35
  },
  {
    "name": "Klaus Arber",
    "age": 53
  },
  {
    "name": "Albert Twostone",
    "age": 68
  },
  {
    "name": "Gordon Black",
    "age": 38
  }
])
```

> db.passengers.find().toArray()
> db.passengers.find().forEach((passengerData) -> {printjson(passengerData)})
> db.passengers.find({}, {name: 1}).pretty()

# other data types can store in mongodb: embedded, arrays document

> db.flightData.updateMany({}, {$set: { status: {description: "one-time", lastUpdated: "1 hour" }}})
> db.passengers.updateOne({name: "Albert Twostone"}, {$set: {hobbies:["sport", "cooking"]}})

# looking for nested data

> db.flightData.find({"status.description"})

# assignment

```json
db.patients.insertMany([
    {
    "name": "kofi",
    "age": 22,
    "history": ["cold", "cough"]
    },
])
```

> db.patients.updateOne({name: "kofi"}, {$set: {age: 23}})
> db.patients.findOne({age: {$gt: 30}}).pretty()
> db.patients.deleteMany({ history: "cold" });

# document sechema

# relations

> db.patients.insertOne({name: "max", dieaseSummary: "max-summary-id"})
> db.dieasesSummaries.insertOne({\_id: "max-summary-id", description: ["cold", "cough"]})

# joining the data

> db.patients.findOne().dieaseSummary
> var dsid = db.patients.findOne().dieaseSummary
> db.dieaseSummaries.findOne({\_id: dsid})
> db.patients.insertOne({name: "Ken", age: 11, dieaseSummary: {dieases: ["cold", "cough"]}})
> db.patients.findOne()

# one to one relationship

> use car
> db.person.insertOne({name: "max", age: 22, salary: 200000})
> db.cars.insertOne({name: "bmx", price: 122000, owner: ObjectId("")})

# one to many relationship

> use support
> db.questionThread.insertOne({creator: "max", question: "car works", answer: ["q1", "q2"]})
> db.answers.insertMany([{_id: "q1", text: "correct"}, {_id: "q2", text: "correct"}])

# many to many relationship

> db.product.insertOne({title: "cokkin", isbn: 100})
> db.orders.insertMany([{title: "cooking", quantity: 10, price: 20}])

# schema validation

# The MongoDB Limits: https://docs.mongodb.com/manual/reference/limits/

# The MongoDB Data Types: https://docs.mongodb.com/manual/reference/bson-types/

# More on Schema Validation: https://docs.mongodb.com/manual/core/schema-validation/

# dbpath and logpath

sudo mongod --dbpath ~/path --logpath ~/path

# More Details about Config Files: https://docs.mongodb.com/manual/reference/configuration-options/

# More Details about the Shell (mongo) Options: https://www.mongodb.com/docs/manual/reference/method/

# More Details about the Server (mongod) Options: https://docs.mongodb.com/manual/reference/program/mongod/

# The MongoDB Compass Docs: https://docs.mongodb.com/compass/master/install/

# Only available in the Enterprise Edition => Exploring Schemas in Compass: https://docs.mongodb.com/compass/master/schema/

# writeConcern

> db.person.insertOne({name: "ken"}, {writeConcern: { w: 0, j: false, wtimeout: 1}})
> db.person.insertOne({name: "ken"}, {ordered: true})

# import json file to mongodb

# outside the mongosh

> mongoimport tv-shows.json -d database-name -c collection-name --jsonArray --drop

# insertOne(): https://docs.mongodb.com/manual/reference/method/db.collection.insertOne/

# insertMany(): https://docs.mongodb.com/manual/reference/method/db.collection.insertMany/

# Atomicity: https://docs.mongodb.com/manual/core/write-operations-atomicity/#atomicity

# Write Concern: https://docs.mongodb.com/manual/reference/write-concern/

# Using mongoimport: https://docs.mongodb.com/manual/reference/program/mongoimport/index.html

# operators

# eq -> equal to

> db.movies.find({runtime: {$eq: 60}})

# ne -> not equal to

> db.movies.find({runtime: {$ne: 60}})

# lt -> less than

> db.movies.find({runtime: {$lt: 60}})

# gt -> greater than

> db.movies.find({runtime: {$gt: 60}})

# lte -> less than or equal to

> db.movies.find({runtime: {$lte: 60}})

# in ->

> db.movies.find({runtime: {$in: [30, 42]}}).pretty()

# access array

> db.movies.find({genre: ["Drama"]}).pretty()

# or

> db.movies.find({$or: [{"rating.average": {$it: 5}}, {"rating.average": {$gt: 9.3}}]}).pretty()

# nor

> db.movies.find({$nor: [{"rating.average": {$it: 5}}, {"rating.average": {$gt: 9.3}}]}).pretty()

# count

> db.movies.find().count()

# and

> db.movies.find({$and: [{"rating.average": {$gt: 9.3}}, {"genre": "Drama"}]}).pretty()
> db.movies.find({$and: [{"genre": "Drama"}, {"genre": "Horror"}]}).pretty()
> db.movies.find({$and: [{"genre": "Drama"}, {"genre": "Horror"}]}).count()

# not

> db.movies.find({runtime: {$not: {$eq: 60}}}).count()

> db.movies.find({"rating.average": {$lte: 60}}).pretty()

# exists

db.movies.find({age: {"age": true, $gt: 30}}).pretty()

# types

> db.users.find({phone: {$type: "number"}}).pretty()

# regex

> db.movies.find({summary: {$regex: /musical/}}).pretty()

# expr

> db.moves.find({$expr: {$gt: [5,1]}}).pretty()

# all

> db.moves.find({genre: {$all: ["action", "thriller"]}}).pretty()

## Helpful Articles/ Docs:

# More on find(): https://docs.mongodb.com/manual/reference/method/db.collection.find/

# More on Cursors: https://docs.mongodb.com/manual/tutorial/iterate-a-cursor/

# Query Operator Reference: https://docs.mongodb.com/manual/reference/operator/query/
