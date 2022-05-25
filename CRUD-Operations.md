## Read Contacts

To return the contacts, we must first read them from our Realm. To do this, we must fill in our read function in `frontend/ContactListWebApp/api.files/routes/contacts.js``

## Create Contact

This will allow us to create a contact to our local Realm database. As the collections are synchronised, this will also create the contact in Atlas. To add this functionality, we need to implement the function save in the file `frontend/ContactListWebApp/api.files/routes/contacts.js``

## Update Contact

This will allow us to update a contact from our local Realm database. As the collections are synchronised, this will also update the contact in Atlas. To add this functionality, we need to implement the function update in the file `frontend/ContactListWebApp/api.files/routes/contacts.js`

## Delete Contact

This will allow us to remove a contact from our local Realm database. As the collections are synchronised, this will also delete the contact in Atlas. To add this functionality, we need to implement the function remove in the file `frontend/ContactListWebApp/api.files/routes/contacts.js`