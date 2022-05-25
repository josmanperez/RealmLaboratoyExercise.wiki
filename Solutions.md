# Exercise 1: Authentication

## Register a User

```js
async function registerUser(email, password) {
  try {
    await app.emailPasswordAuth.registerUser(email,password)  
  } catch (err) {
    throw err;
  }
}
```

## Login a user 

```js
async function emailSignIn(body) {
  console.log("Email/Pass SigIn");
  const credentials = Realm.Credentials.emailPassword(body.email, body.pass);
  try {
    const user = await app.logIn(credentials);
    return user;
  } catch (err) {
    throw err
  }
}
```

# Exercise 2: Open a Realm

Remember to add this in both files: 
1. `frontend/ContactListWebApp/api.files/routes/contact.js`
2. `frontend/ContactListWebApp/api.files/routes/users.js`

```js
const config = {
  schema: [Contact, User],
  sync: {
    user: realmApp.currentUser,
    partitionValue: realmApp.currentUser.id
  }
};
try {
  return await Realm.open(config);
} catch (err) {
  console.log("failed to open realm", err.message);
  throw err.message;
}
```

# Exercise 3: CRUD Operations

## Read Contacts

```js
 const contacts = realm.objects('Contact').sorted('firstName');
 if (!isListener) {
   contacts.addListener(listener)
   isListener = true;
 }
 return contacts;
```

## Create Contacts 

```js
realm.write(() => {
  realm.create("Contact", {
      _id: new BSON.ObjectID(),
      _partition: realmApp.currentUser.id,
      firstName: body.firstName,
      lastName: body.lastName,
      age: (age == -1) ? null : age
  })
});
```

## Update Contact 

```js
const updatedContact = realm.write(() => {
  const contact = realm.objectForPrimaryKey('Contact',id)
  contact.firstName = body.firstName
  contact.lastName = body.lastName
  if (age != -1) {
    contact.age = age
  }
});
return updatedContact;
```

## Delete Contact

```js
realm.write(() => {
  const contact = realm.objectForPrimaryKey('Contact',id)
  realm.delete(contact)
});
```

# (BONUS) Additive Schema Changes
## Adding the new property to the Schema in our Realm application

```json
{
  "title": "Contact",
  "bsonType": "object",
  "required": [
    "_id",
    "_partition"
  ],
  "properties": {
    "_id": {
      "bsonType": "objectId"
    },
    "_partition": {
      "bsonType": "string"
    },
    "firstName": {
      "bsonType": "string"
    },
    "lastName": {
      "bsonType": "string"
    },
    "age": {
      "bsonType": "int"
    }
  }
}
```

## Add this property to the Schema in the client application
In the file: `frontend/ContactListWebApp/api.files/model/model.js` add the following in the Contact properties:

```js
age: 'int?'
```

## Show the input “age” in the frontend

The last step will be to uncomment a few lines to add support in the frontend for the user to interact with this new property. To do this:
1. Go to the `frontend/ContactListWebApp/public/index.html` file and uncomment the three TODOs in the table and form to add contact and update contact. 
   1. The first is in line 65. This will show the Age field in the table
   2. The second one is in line 94. This will show the Age property in the “add contact” form
   3. The third one is in line 133. This will show the Age property in the “update contact” form.
2. Go to the `frontend/ContactListWebApp/public/main.js` file and uncomment line 239. This will add the age property from the contact list result to the table. 
