For this part, what we are going to do is to make a change in the Schema so that we can add one more new property to our collection of `Contacts` and start using it to represent them.

## Adding the new property to the Schema in our Realm application

Realm allows changes to be added additively to our Schema without the need for any special action. Note that destructive changes are not allowed and will require the user to terminate Sync, make the destructive changes and restart Sync. 

For this, we are going to our Schema section in our Ream App UI. Select the Contact collection and add the following property to the list of properties:

```json
"age": {
  "bsonType": "int"
}
```

This means that our schema will have a new integer property with the name "age" and it will be optional. 

## Add this property to the Schema in the client application

The next step is to add this new property to our Collection schema in our application. To do this we go to the file: `frontend/ContactListWebApp/api.files/model/model.js` and we add

```javascript
age: 'int?'
```

In the Contact object model for properties.

## Show the input “age” in the frontend

The last step will be to uncomment a few lines to add support in the frontend for the user to interact with this new property. To do this:

1. Go to the `frontend/ContactListWebApp/public/index.html` file and uncomment the three TODOs in the table and form to add contact and update contact. 
    1. The first is in line 65. This will show the Age field in the table
    2. The second one is in line 94. This will show the Age property in the “add contact” form
    3. The third one is in line 133. This will show the Age property in the “update contact” form.
2. Go to the `frontend/ContactListWebApp/public/main.js` file and uncomment line 239. This will add the age property from the contact list result to the table. 

