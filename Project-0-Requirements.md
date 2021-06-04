# project 0: Store Application
DUE: June 16th, 2021 
Arlington .NET 
Instructor: Mark Moore

You will be creating a "Store Application" for a chain store of your choosing (i.e. a chain of grocery stores, a chain of jewelry stores, clothing, skateboards, etc). You will have a console user interface (UI) that allows the user to 1) create an account and log in, 2) choose a store from a list of locations, 3) view all the available products of that store, 4) fill a cart with a user-chosen product, 5) choose the number of products, and then 6) check out. 
The user will be able to view details of only their own past orders and will be able to view a history of orders of any one specific location. 
You do not need to include an admin level access. Assume any user can do/view these things. Upon log-out, the program will not quit but allow another user to log in. On the log-in page there will be the option to quit the program.

You will SOLID, DRY, and OOP principles. I will be looking for modularization of methods and creation of classes to handle logically related functionality. 

## functionality
* place orders to store locations for customers
* add a new customer
* search customers by name
* display details of an order
* display all order history of a store location
* display all order history of a customer
* input validation
* exception handling
* persistent data (to a DB); no hardcoding of data.(prices, customers, order history, etc.)
* (+5 pts): order history can be sorted by earliest, latest, cheapest, most expensive)
* (+5 pts): get a suggested order for a customer based on his order history)
* (+5 pts): display some statistics based on order history)

## design
* use EF Core with database-first approach
* use a DB in third normal form
* use the minimum accessibility for fields, properties, and classes within your application.
* Exception Handling. prevent out of range values in a logical way.
* define and use an interface for all helper classes.
* (+5 pts): use an eventHandler with at least 3 methods.

### core / domain / business logic
* have one project that contains all business logic
* have one library project that contains domain classes (customer, order, store, product, etc.)
* have a separate library project for Db Access (mentioned below)
* documentation with `<summary>` XML comments on all public types and members (including: `<params>` and `<return>`)

#### customer
* has ID number, first name, last name, etc.
* (optional: has a default store location to order from)

#### order
* has a store location
* has a customer
* has an order time(s) for when the order was placed
* can contain multiple different products in the same order
* rejects orders with unreasonably high product quantities
* (+5: some additional business rules, like special deals)

#### location
* has an inventory
* inventory decreases when orders are accepted
* rejects orders that cannot be fulfilled with remaining inventory
* (+5 pts): for at least one product, more than one inventory item decrements when ordering that product

#### product
* has a name
* has price
* has a description

### user interface (THIS IS A LOW-PRIORITY COMPONENT. It will be replaced when we move to project 1)
* interactive console application
* has only display and input related code

### data access (recommended)
* class library
* contains data access logic but no business logic
* use repository pattern for separation of concerns

### testing
* at least 10 test methods
* focus on unit testing the business logic
* testing the console app is low priority because it will be replaced with the WebUI.