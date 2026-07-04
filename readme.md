# MongoDB Commands

## Start and connect

```bash
brew services start mongodb-community
brew services stop mongodb-community
mongosh
```

```javascript
show dbs
use database-name
show collections
```

## Database and collection basics

```javascript
db.dropDatabase()
db.createCollection("flightData")
show collections
```

## Insert documents

```javascript
db.flights.insertOne({});

db.flightData.insertMany([
  {
    departureAirport: "MUC",
    arrivalAirport: "SFO",
    aircraft: "Airbus A380",
    distance: 12000,
    intercontinental: true,
  },
  {
    departureAirport: "LHR",
    arrivalAirport: "TXL",
    aircraft: "Airbus A320",
    distance: 950,
    intercontinental: false,
  },
]);
```

## Read documents

```javascript
db.flights.find().pretty();
db.flightData.find();
db.flightData.findOne({ _id: ObjectId("<id>") });
db.passengers.find({}, { name: 1 }).pretty();
```

## Update and delete documents

```javascript
db.flightData.updateOne({ distance: 2000 }, { $set: { marker: "delete" } });
db.flightData.updateMany({}, { $set: { marker: "delete" } });
db.flightData.deleteOne({ departureAirport: "TXL" });
db.flightData.replaceOne(
  { _id: ObjectId("<id>") },
  {
    departureAirport: "MUC",
    arrivalAirport: "SFO",
    aircraft: "Airbus A380",
    distance: 12000,
    intercontinental: true,
  },
);
```

## Query operators

```javascript
db.movies.find({ runtime: { $eq: 60 } });
db.movies.find({ runtime: { $ne: 60 } });
db.movies.find({ runtime: { $lt: 60 } });
db.movies.find({ runtime: { $gt: 60 } });
db.movies.find({ runtime: { $lte: 60 } });
db.movies.find({ runtime: { $in: [30, 42] } }).pretty();
db.movies
  .find({
    $or: [{ "rating.average": { $lt: 5 } }, { "rating.average": { $gt: 9.3 } }],
  })
  .pretty();
db.movies
  .find({ $and: [{ "rating.average": { $gt: 9.3 } }, { genre: "Drama" }] })
  .pretty();
db.movies.find({ runtime: { $not: { $eq: 60 } } }).count();
db.movies.find({ summary: { $regex: /musical/ } }).pretty();
```

## Import JSON data

```bash
mongoimport tv-shows.json -d database-name -c collection-name --jsonArray --drop
```
