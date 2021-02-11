# Specification Sheet

## User Management

### User Registration
* generally a self registration is possible
* logon is provided by the following authentication providers:
  * GitHub
  * Google
  * local logon
* each user is identified by the provided e-mail
* after registration a confirmation e-mail is sent to the provided e-mail to make sure the e-mail is valid
* if confirmed an info mail is sent to shop owner that a new user has registered

#### Questions:
* should a user be able to change the logon provider, e.g. to switch from local logon to Google logon?
* should we allow Facebook and Twitter?

### Required User Data:
* given name
* surname
* e-mail
* shipping address including:
  * Name
  * street address
  * ZIP
  * locality
  * country
* invoice address including:
  * Name
  * street address
  * ZIP
  * locality
  * country
* payment options:
  * invoice
  * credit card
  * paypal

### Optional User Data
* telephone number, either mobile or landline
* if the telephone number is required is configurable per web shop

### User Data Options
* each user can have one or more invoice addresses
* but just one default invoice address
* each user can have one or more shipping addresses
* but just one default shipping address
* each user must have one default invoice address
* each user must have one default shipping address

### Role Management
* there are three roles:
  * admin
  * operator
  * user
* the roles are not hierarchical, so each role must be assigned, explicitly

#### Questions:
* should the telephone number be checked, too?
* if yes, then how? By sending an SMS requesting a response?