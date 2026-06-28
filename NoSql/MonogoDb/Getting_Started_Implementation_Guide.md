# MongoDB Training – Getting Started & Implementation Guide

This guide helps you set up your environment and implement the concepts covered in the 7-hour NoSQL & MongoDB training.

---

## 1. Environment Setup

### Option A: MongoDB Atlas (Recommended)

1. Go to [https://www.mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free account and deploy an **M0 Free Tier** cluster
3. Create a database user with **Read and write to any database** privileges
4. Add your IP address to the IP Access List
5. Get your connection string (looks like):
   ```
   mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/
   ```

### Option B: Local MongoDB Installation

**macOS (using Homebrew):**
```bash
brew tap mongodb/brew
brew install mongodb-community@7.0
brew services start mongodb-community@7.0
```

**Verify installation:**
```bash
mongosh --version
```

---

## 2. MongoDB Shell Basics (`mongosh`)

```bash
# Connect to Atlas
mongosh "mongodb+srv://user:pass@cluster0.xxxxx.mongodb.net/"

# Connect locally
mongosh

# Basic commands
show dbs
use training_db
show collections
db.help()
```

---

## 3. Implementation Examples

### 3.1 CRUD Operations

```js
// Create (Insert)
db.users.insertOne({
  name: "Alice Johnson",
  email: "alice@example.com",
  age: 28,
  city: "New York",
  interests: ["tech", "music"],
  createdAt: new Date()
});

db.users.insertMany([ /* multiple documents */ ]);

// Read
db.users.find({ city: "New York" });
db.users.find({ age: { $gte: 25 } }).sort({ age: -1 }).limit(5);

// Update
db.users.updateOne(
  { email: "alice@example.com" },
  { $set: { city: "Boston" }, $inc: { loginCount: 1 } }
);

// Delete
db.users.deleteOne({ email: "alice@example.com" });
```

### 3.2 Data Modeling – E-commerce Example

**Recommended Schema Design:**

```js
// users collection
{
  _id: ObjectId(),
  name: "Alice Johnson",
  email: "alice@example.com",
  addresses: [
    { type: "home", street: "123 Main St", city: "New York", zip: "10001" }
  ],
  preferences: { theme: "dark", notifications: true }
}

// products collection
{
  _id: ObjectId(),
  name: "Wireless Headphones",
  price: 89.99,
  category: "Electronics",
  variants: [
    { color: "Black", stock: 45, sku: "WH-BLK" },
    { color: "White", stock: 32, sku: "WH-WHT" }
  ]
}

// orders collection (snapshot pattern)
{
  _id: ObjectId(),
  userId: ObjectId("..."),
  items: [
    {
      productId: ObjectId("..."),
      name: "Wireless Headphones",
      price: 89.99,
      quantity: 1
    }
  ],
  total: 89.99,
  status: "shipped",
  createdAt: ISODate()
}
```

### 3.3 Aggregation Pipeline Example

```js
db.orders.aggregate([
  { $match: { status: "shipped" } },
  { $unwind: "$items" },
  {
    $group: {
      _id: "$userId",
      totalSpent: { $sum: "$items.price" },
      orderCount: { $sum: 1 }
    }
  },
  { $sort: { totalSpent: -1 } },
  { $limit: 10 }
]);
```

### 3.4 Indexing

```js
// Single field index
db.users.createIndex({ email: 1 }, { unique: true });

// Compound index
db.orders.createIndex({ userId: 1, createdAt: -1 });

// Check index usage
db.orders.find({ userId: "..." }).explain("executionStats");
```

---

## 4. Application Integration

### Node.js + Mongoose (Recommended)

```bash
npm install mongoose
```

```js
const mongoose = require('mongoose');

mongoose.connect(process.env.MONGODB_URI);

const userSchema = new mongoose.Schema({
  name: String,
  email: { type: String, unique: true },
  age: Number,
  addresses: [{ type: String, city: String }]
});

const User = mongoose.model('User', userSchema);

// Usage
const user = await User.create({ name: "Bob", email: "bob@example.com" });
```

### Python + PyMongo

```bash
pip install pymongo
```

```python
from pymongo import MongoClient

client = MongoClient("mongodb+srv://...")
db = client["training_db"]

# Insert
db.users.insert_one({"name": "Charlie", "email": "charlie@example.com"})

# Query
users = db.users.find({"city": "New York"})
```

---

## 5. Lab Implementation Checklist

- [ ] Connected to MongoDB (Atlas or local)
- [ ] Created `training_db` database
- [ ] Implemented `users`, `products`, and `orders` collections
- [ ] Created at least 3 indexes
- [ ] Built one aggregation pipeline for analytics
- [ ] Tested embedding vs referencing decisions

---

## 6. Resources

- [MongoDB Documentation](https://www.mongodb.com/docs/)
- [MongoDB University (Free)](https://learn.mongodb.com/)
- [Aggregation Pipeline Builder](https://www.mongodb.com/docs/manual/core/aggregation-pipeline/)

---

**Next Steps:**  
After completing the labs, review your schema design with the instructor and optimize based on query patterns.