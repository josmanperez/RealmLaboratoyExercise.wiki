Partitions are the abstraction between the Realm object model and the MongoDB document model. Each model operates under different constraints and assumptions.

Partitions link objects in Realm Database to documents in MongoDB. When you initialize a synced realm file, one of its parameters is a partition value. Your client app creates objects in the synced realm. When those objects sync, the partition value becomes a field in the MongoDB documents. The value of this field determines which MongoDB documents the client can access.

At a high level:

1. A partition maps to a subset of the documents in a synced cluster.
2. All documents in a partition have the same read/write permissions for a given user.
3. Realm maps each partition to an individual synced .realm file.
4. Each object in a synced realm has a corresponding document in the partition.

More on partition in this [article](https://www.mongodb.com/developer/how-to/realm-partitioning-strategies/)

As we can only access each user's own contacts, we will use the user id to distinguish between contacts belonging to the same user. 

![Private partition diagram](https://i.imgur.com/DmLK0UL.png)

For this, we will have to create a configuration object and use it to open a Realm. We then need to finish the `openRealm` function in 
1. `frontend/ContactListWebApp/api.files/routes/contacts.js`
2. `frontend/ContactListWebApp/api.files/routes/users.js`