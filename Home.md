# Section A: Description
## A.1) State of System:
All parts of the current system build are completely finished and 100% functional. Everything is working as intended. The system creates a data structure intended to house multiple addressEntry objects that contain multiple variables for each object including: firstName, lastName, address, city, state, zip, phone, and email. A user is able to add new entries from both a file as well as individual entries as specified by the user. The user can also remove entries and list all current entries that are automatically sorted in order alphabetically by last name. Lastly the user is able to look up entries by part or all of a given last name.
## A.2) List of Classes
All of the classes in the system are: AddressEntry, AddressBook, Menu, and AddressBookApplication. AddressEntry creates the individual objects that include all previously listed variables. This class includes methods for setting and getting these individual variables, as well as the default constructors necessary for creating each instance of the objects. It also includes a toString method that allows the printing of each object. Finally, this class includes the methods to override the equals and hashCode methods to allow for only unique entries into the data structure. The AddressBook class creates the data structure used to house all of the AddressEntry objects created during the use of the application. This class includes the methods for manipulating all the data stored in the structure. These methods include: add, remove, list, sort, find, and readFromFile. The Menu class includes methods for printing out prompts to use for user input. This includes prompts for each individual variable entry into an AddressEntry object, as well as prompts for the menu to allow the user to select an option for manipulating the data in the structure in some way. Finally, the AddressBookApplication class houses the main method necessary to run the program. In this main method all instances of objects from other classes are created and all methods necessary to allow the user to manipulate the data stored within the structure.

# Section B: JavaDoc URL

# Section C: UML/Design

# Section D: Working Screenshots
## D.1) Work Instance 1:

## D.2) Work Instance 2:

## D.3) Work Instance 3:

## D.4) Work Instance 4:

# Section E: Commit History

# Section F: Demonstrate Project


