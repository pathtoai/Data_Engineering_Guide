# MongoDB: A Complete Tutorial

A practical, end-to-end guide — from what MongoDB *is* down to writing real queries and designing schemas. Read top to bottom the first time; use it as a reference after that.

---

## 1. What is MongoDB?

MongoDB is a **NoSQL, document-oriented database**. Instead of storing data in tables of rows and columns (like MySQL or PostgreSQL), it stores data as **documents** — flexible, JSON-like records that can have nested structure and varying shapes.

It is:

- **Document-based** — the unit of data is a document, not a row.
- **Schema-flexible** — documents in the same collection don't have to have the same fields.
- **Horizontally scalable** — built to shard data across many machines.
- **Open source**, with a managed cloud offering called **MongoDB Atlas**.

### Why it exists

Relational databases force you to model data into rigid tables and stitch it back together with JOINs at read time. For a lot of modern applications — user profiles, product catalogs, event logs, content systems — the data is naturally hierarchical and evolves quickly. MongoDB lets you store an object roughly the way your application thinks about it, and change its shape without a migration.

### The mental model in one line

> A **database** holds **collections**, a collection holds **documents**, and a document is a set of **field–value pairs**.

---

## 2. The Core Building Blocks

### 2.1 Document

A **document** is the basic unit of data. It looks like JSON but is stored as BSON (more on that below).

```json
{
  "_id": ObjectId("65f1a2b3c4d5e6f7a8b9c0d1"),
  "name": "Ashish",
  "role": "AI/ML Manager",
  "skills": ["Python", "MongoDB", "LLMs"],
  "address": {
    "city": "Bangalore",
    "country": "India"
  },
  "active": true,
  "joined": ISODate("2024-01-15T00:00:00Z")
}
```

Key properties of a document:

- It's a set of **field–value pairs**. Fields are strings; values can be strings, numbers, booleans, arrays, dates, even **nested documents**.
- Maximum size is **16 MB** per document. (For larger blobs you use GridFS, which chunks files across documents.)
- Field order is preserved.
- Every document has a primary key field called `_id`.

### 2.2 The `_id` field

Every document **must** have a unique `_id` within its collection. If you don't supply one, MongoDB generates an `ObjectId` automatically.

An **ObjectId** is a 12-byte value that is roughly sortable by creation time:

- 4 bytes — a timestamp (seconds since the Unix epoch)
- 5 bytes — a random value unique to the machine/process
- 3 bytes — an incrementing counter

Because the first bytes are a timestamp, sorting by `_id` approximately sorts by insertion order — a handy free feature. You can also set `_id` yourself to any unique value (e.g., an email or a UUID).

### 2.3 Collection

A **collection** is a group of documents — the rough equivalent of a *table* in SQL. But unlike a table:

- There's **no enforced schema by default** — documents in one collection can differ in structure.
- Collections are created lazily; the first insert into a non-existent collection creates it.

You *can* opt into structure with **schema validation** (JSON-Schema rules applied at write time) when you want guarantees.

### 2.4 Database

A **database** is a container for collections. A single MongoDB server (or cluster) can host many databases, each with its own collections, users, and permissions. Three names are reserved: `admin`, `local`, and `config`.

### 2.5 Field

A **field** is a single key inside a document (`name`, `address.city`, etc.). The dotted path notation (`address.city`) is how you reach into nested documents in queries.

### How it maps to SQL

| SQL concept        | MongoDB concept              |
|--------------------|------------------------------|
| Database           | Database                     |
| Table              | Collection                   |
| Row / record       | Document                     |
| Column             | Field                        |
| Primary key        | `_id` field                  |
| JOIN               | Embedding, or `$lookup`      |
| Index              | Index                        |
| Schema (enforced)  | Schema (flexible / optional) |

---

## 3. Storage Format: BSON

You *write* JSON-looking data, but MongoDB *stores* it as **BSON** — "Binary JSON."

BSON is a binary-encoded serialization of JSON-like documents. It exists because plain JSON has limits:

- **Richer types.** JSON only has strings, numbers, booleans, arrays, objects, and null. BSON adds proper `Date`, `ObjectId`, `Binary`, `Decimal128`, 32-bit and 64-bit integers, doubles, regular expressions, and more.
- **Speed.** Binary fields are length-prefixed, so the engine can skip over a field without parsing it — faster to traverse and index.
- **Lossless numbers.** You get real integer and high-precision decimal types instead of JSON's single floating-point number.

So the flow is: **your app sends JSON-like data → the driver encodes it to BSON → MongoDB stores and indexes BSON → results come back decoded into your language's native objects.**

Common BSON types you'll actually use: `Double`, `String`, `Object` (embedded document), `Array`, `Binary`, `ObjectId`, `Boolean`, `Date`, `Null`, `Int32`, `Int64`, `Decimal128`, `Timestamp`.

### The storage engine

Under the hood, the default storage engine is **WiredTiger**, which handles compression, document-level concurrency control, and the on-disk format. You rarely interact with it directly, but it's why MongoDB compresses data well and handles concurrent writes efficiently.

---

## 4. Getting Started

You have two main paths. Pick one.

### Option A — MongoDB Atlas (cloud, easiest, no install)

1. Create a free account at **mongodb.com/cloud/atlas**.
2. Create a **free-tier (M0) cluster** — enough for learning and small projects.
3. Add a **database user** (username + password) and **allow your IP** in Network Access.
4. Click **Connect** → get a connection string that looks like:
   `mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/`

This is the path I'd recommend if you just want to start querying without managing a server.

### Option B — Install locally

- **MongoDB Community Server** — the database itself.
- **mongosh** — the modern shell for talking to it.
- **MongoDB Compass** — an optional GUI to browse data visually.

On macOS (Homebrew):

```bash
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community   # run the server
```

On Ubuntu/Debian, follow the official apt instructions for your distro version, then:

```bash
sudo systemctl start mongod
sudo systemctl enable mongod   # start on boot
```

Then connect with the shell:

```bash
mongosh                          # connects to localhost:27017 by default
```

> MongoDB listens on port **27017** by default.

### First commands in the shell

```javascript
show dbs                  // list databases
use shop                  // switch to (and create on first write) the "shop" db
db                        // show current database
show collections          // list collections in current db
```

---

## 5. CRUD: Create, Read, Update, Delete

All examples below run in **mongosh**. Assume `use shop` first. The `users` collection is created automatically on the first insert.

### 5.1 Create (Insert)

```javascript
// Insert one document
db.users.insertOne({
  name: "Ashish",
  role: "AI/ML Manager",
  city: "Bangalore",
  skills: ["Python", "MongoDB"],
  age: 32,
  active: true
})

// Insert many at once
db.users.insertMany([
  { name: "Priya", role: "Engineer", city: "Pune", age: 28, active: true },
  { name: "Rahul", role: "Analyst", city: "Delhi", age: 41, active: false }
])
```

### 5.2 Read (Find)

```javascript
db.users.find()                              // all documents
db.users.find({ city: "Bangalore" })         // filter by equality
db.users.findOne({ name: "Ashish" })         // first match only

// Projection — choose which fields come back (1 = include, 0 = exclude)
db.users.find({ active: true }, { name: 1, city: 1, _id: 0 })

// Sort, limit, skip (for pagination)
db.users.find().sort({ age: -1 }).limit(5).skip(0)
```

**Query operators** — the workhorses of filtering:

```javascript
db.users.find({ age: { $gt: 30 } })                 // greater than
db.users.find({ age: { $gte: 18, $lte: 40 } })      // range
db.users.find({ city: { $in: ["Pune", "Delhi"] } }) // matches any in list
db.users.find({ active: { $ne: true } })            // not equal
db.users.find({ skills: "Python" })                 // array contains value
db.users.find({ name: { $regex: /^A/ } })           // names starting with A

// Logical combinations
db.users.find({ $and: [{ active: true }, { age: { $lt: 35 } }] })
db.users.find({ $or:  [{ city: "Pune" }, { role: "Engineer" }] })

// Reach into nested documents with dotted paths
db.users.find({ "address.city": "Bangalore" })
```

Quick reference of the operators you'll reach for most:

| Operator | Meaning                  |
|----------|--------------------------|
| `$eq`    | equals                   |
| `$ne`    | not equals               |
| `$gt`    | greater than             |
| `$gte`   | greater than or equal    |
| `$lt`    | less than                |
| `$lte`   | less than or equal       |
| `$in`    | in a list                |
| `$nin`   | not in a list            |
| `$and`   | all conditions true      |
| `$or`    | any condition true       |
| `$exists`| field is present         |
| `$regex` | pattern match            |

### 5.3 Update

```javascript
// Update one document — note the $set operator
db.users.updateOne(
  { name: "Ashish" },
  { $set: { city: "Hyderabad", active: true } }
)

// Update many at once
db.users.updateMany(
  { active: false },
  { $set: { status: "inactive" } }
)

// Numeric increment
db.users.updateOne({ name: "Ashish" }, { $inc: { age: 1 } })

// Array operations
db.users.updateOne({ name: "Ashish" }, { $push: { skills: "Aggregation" } })  // add
db.users.updateOne({ name: "Ashish" }, { $pull: { skills: "MongoDB" } })       // remove
db.users.updateOne({ name: "Ashish" }, { $addToSet: { skills: "Python" } })    // add if absent

// Upsert — update if it exists, otherwise insert
db.users.updateOne(
  { name: "Sara" },
  { $set: { role: "Designer" } },
  { upsert: true }
)
```

**Important:** without an update operator like `$set`, an update would *replace the entire document* with what you pass. Almost always use `$set`.

### 5.4 Delete

```javascript
db.users.deleteOne({ name: "Rahul" })          // first match
db.users.deleteMany({ active: false })         // all matches
db.users.deleteMany({})                        // ⚠️ empties the collection
```

---

## 6. Indexes

Without an index, a query scans every document (a "collection scan"). Indexes let MongoDB jump straight to matching documents — the single biggest lever for query performance.

```javascript
db.users.createIndex({ city: 1 })                  // ascending index on city
db.users.createIndex({ age: -1 })                  // descending
db.users.createIndex({ city: 1, age: -1 })         // compound index
db.users.createIndex({ email: 1 }, { unique: true })  // enforce uniqueness

db.users.getIndexes()                              // see all indexes
db.users.find({ city: "Pune" }).explain("executionStats")  // check if an index is used
```

Rules of thumb:

- Index the fields you **filter and sort** on.
- `_id` is always indexed for you.
- Compound index field **order matters** — it can serve queries on a left-prefix of its fields.
- Indexes speed up reads but add cost to writes and use memory. Don't index everything.

---

## 7. The Aggregation Pipeline

For anything beyond simple finds — grouping, computing, reshaping — you use the **aggregation pipeline**. Documents flow through a series of **stages**, each transforming the stream and passing results to the next (conceptually like Unix pipes).

```javascript
db.orders.aggregate([
  // Stage 1: keep only completed orders
  { $match: { status: "completed" } },

  // Stage 2: group by customer, sum their order totals
  { $group: {
      _id: "$customerId",
      totalSpent: { $sum: "$amount" },
      orderCount: { $sum: 1 }
  }},

  // Stage 3: only customers who spent more than 1000
  { $match: { totalSpent: { $gt: 1000 } } },

  // Stage 4: sort by spend, highest first
  { $sort: { totalSpent: -1 } },

  // Stage 5: top 10
  { $limit: 10 }
])
```

Stages you'll use constantly:

| Stage      | Does                                                      |
|------------|----------------------------------------------------------|
| `$match`   | filters documents (like `find`)                          |
| `$group`   | groups and aggregates (`$sum`, `$avg`, `$max`, `$min`)   |
| `$project` | reshapes documents — include/exclude/compute fields      |
| `$sort`    | orders documents                                         |
| `$limit` / `$skip` | pagination                                       |
| `$unwind`  | splits an array field into one document per element      |
| `$lookup`  | joins data from another collection (MongoDB's "JOIN")    |

`$lookup` example — pulling user info into each order:

```javascript
db.orders.aggregate([
  { $lookup: {
      from: "users",
      localField: "customerId",
      foreignField: "_id",
      as: "customer"
  }}
])
```

---

## 8. Schema Design: Embedding vs. Referencing

MongoDB has no JOINs at the core, so the big modeling decision is **embed or reference**.

### Embedding (nest the related data inside the document)

```javascript
{
  _id: 1,
  name: "Ashish",
  orders: [
    { product: "Laptop", price: 80000 },
    { product: "Mouse", price: 1200 }
  ]
}
```

Good when: the related data is **owned by** the parent, read together, and bounded in size. One read gets everything — fast and simple.

### Referencing (store an id pointing to another document)

```javascript
// users collection
{ _id: 1, name: "Ashish" }

// orders collection
{ _id: 101, userId: 1, product: "Laptop", price: 80000 }
```

Good when: the related data is large, shared across many parents, or grows unboundedly. You then join at read time with `$lookup`.

**The guiding principle:** *data that is accessed together should be stored together.* Model around your **query patterns**, not around a normalized entity diagram. This is the biggest mental shift coming from SQL.

---

## 9. Connecting from Code

The shell is great for learning; real apps connect through an official **driver**. Here's Python with **PyMongo**, since it's a common choice for data/ML work.

```bash
pip install pymongo
```

```python
from pymongo import MongoClient

# Local server, or paste your Atlas connection string here
client = MongoClient("mongodb://localhost:27017/")

db = client["shop"]            # database
users = db["users"]            # collection

# Create
users.insert_one({
    "name": "Ashish",
    "role": "AI/ML Manager",
    "skills": ["Python", "MongoDB"]
})

# Read
for doc in users.find({"role": "AI/ML Manager"}):
    print(doc["name"], doc["skills"])

one = users.find_one({"name": "Ashish"})

# Update
users.update_one(
    {"name": "Ashish"},
    {"$set": {"city": "Bangalore"}, "$push": {"skills": "Aggregation"}}
)

# Delete
users.delete_one({"name": "Ashish"})

# Aggregate
pipeline = [
    {"$match": {"skills": "Python"}},
    {"$group": {"_id": "$city", "count": {"$sum": 1}}}
]
for row in users.aggregate(pipeline):
    print(row)

client.close()
```

The method names mirror the shell almost exactly (`insert_one`, `find`, `update_one`, `aggregate`), so what you learn in `mongosh` transfers directly. Drivers exist for Node.js, Java, Go, C#, and most other languages with the same shape.

---

## 10. When to Use MongoDB (and When Not To)

**Reach for MongoDB when:**

- Your data is naturally hierarchical or document-shaped (profiles, catalogs, content, events).
- Your schema evolves frequently and you don't want migrations for every change.
- You need to scale horizontally across many machines.
- You're prototyping fast and the data model isn't fully settled.

**Prefer a relational database when:**

- You have heavily relational data with many-to-many relationships and complex JOINs.
- You need multi-row, multi-table **ACID transactions** as the norm. (MongoDB *does* support multi-document transactions, but they're the exception, not the design center.)
- Strong, enforced schemas and referential integrity are core requirements.

Neither is "better" — they optimize for different shapes of problem. Plenty of systems use both.

---

## 11. A 15-Minute Starter Exercise

Try this end-to-end in `mongosh` to cement the concepts:

```javascript
use bookstore

// 1. Insert a few books
db.books.insertMany([
  { title: "Deep Learning", author: "Goodfellow", price: 3500, tags: ["AI", "ML"], stock: 4 },
  { title: "Clean Code", author: "Martin", price: 2200, tags: ["Software"], stock: 0 },
  { title: "Designing Data-Intensive Applications", author: "Kleppmann", price: 4000, tags: ["Systems", "Data"], stock: 7 }
])

// 2. Query: books in stock, cheapest first
db.books.find({ stock: { $gt: 0 } }).sort({ price: 1 })

// 3. Query: anything tagged "AI"
db.books.find({ tags: "AI" })

// 4. Update: discount everything by 10%
db.books.updateMany({}, { $mul: { price: 0.9 } })

// 5. Index the field you search on most
db.books.createIndex({ author: 1 })

// 6. Aggregate: total inventory value per tag
db.books.aggregate([
  { $unwind: "$tags" },
  { $group: { _id: "$tags", totalValue: { $sum: { $multiply: ["$price", "$stock"] } } } },
  { $sort: { totalValue: -1 } }
])
```

If you can read and write each of those queries comfortably, you've got the core of MongoDB.

---

## Quick Reference Card

| Task              | Command                                              |
|-------------------|------------------------------------------------------|
| Switch/create DB  | `use mydb`                                            |
| List databases    | `show dbs`                                            |
| List collections  | `show collections`                                    |
| Insert            | `db.coll.insertOne({...})` / `insertMany([...])`      |
| Find              | `db.coll.find({...})` / `findOne({...})`              |
| Update            | `db.coll.updateOne(filter, { $set: {...} })`          |
| Delete            | `db.coll.deleteOne({...})` / `deleteMany({...})`      |
| Count             | `db.coll.countDocuments({...})`                       |
| Index             | `db.coll.createIndex({ field: 1 })`                   |
| Aggregate         | `db.coll.aggregate([ ...stages ])`                    |
| Explain a query   | `db.coll.find({...}).explain("executionStats")`       |

---

*Next steps to go deeper: schema validation rules, transactions, replica sets (high availability), sharding (horizontal scaling), and the full aggregation operator set. Each builds on the foundation above.*
