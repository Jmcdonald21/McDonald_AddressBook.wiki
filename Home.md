# Section A: Description
## A.1) State of System:
All parts of the current system build are completely finished and 100% functional. Everything is working as intended. The system creates a data structure intended to house multiple addressEntry objects that contain multiple variables for each object including: firstName, lastName, address, city, state, zip, phone, and email. A user is able to add new entries from both a file as well as individual entries as specified by the user. The user can also remove entries and list all current entries that are automatically sorted in order alphabetically by last name. Lastly the user is able to look up entries by part or all of a given last name.
## A.2) List of Classes
All of the classes in the system are: AddressEntry, AddressBook, Menu, and AddressBookApplication. AddressEntry creates the individual objects that include all previously listed variables. This class includes methods for setting and getting these individual variables, as well as the default constructors necessary for creating each instance of the objects. It also includes a toString method that allows the printing of each object. Finally, this class includes the methods to override the equals and hashCode methods to allow for only unique entries into the data structure. The AddressBook class creates the data structure used to house all of the AddressEntry objects created during the use of the application. This class includes the methods for manipulating all the data stored in the structure. These methods include: add, remove, list, sort, find, and readFromFile. The Menu class includes methods for printing out prompts to use for user input. This includes prompts for each individual variable entry into an AddressEntry object, as well as prompts for the menu to allow the user to select an option for manipulating the data in the structure in some way. Finally, the AddressBookApplication class houses the main method necessary to run the program. In this main method all instances of objects from other classes are created and all methods necessary to allow the user to manipulate the data stored within the structure.

# Section B: JavaDoc URL
https://jmcdonald21.github.io/McDonald_AddressBook/

# Section C: UML/Design
![Project 1 UML Diagram](https://user-images.githubusercontent.com/57681338/155384762-10787f5e-1327-4330-8fe5-4318791d9c98.jpeg)


# Section D: Working Screenshots
## D.1) Work Instance 1:
![workshot1 - 1](https://user-images.githubusercontent.com/57681338/155384796-e9389b63-456b-46a6-9051-fab9f895be58.JPG)
![workshot1 - 2](https://user-images.githubusercontent.com/57681338/155384802-ffa105f7-3d25-432b-bbfc-7d0d33f3d08b.JPG)
![workshot1 - 3](https://user-images.githubusercontent.com/57681338/155384815-d15646d9-0c8c-4614-8013-f35a7bdf86c2.JPG)

## D.2) Work Instance 2:
![workshot2 - 1](https://user-images.githubusercontent.com/57681338/155384847-ae51b33c-e56c-46b5-947f-4be72fa5f79d.JPG)
![workshot2 - 2](https://user-images.githubusercontent.com/57681338/155384855-2837649c-dbab-4e15-a51c-879ed7582fb3.JPG)
![workshot2 - 3](https://user-images.githubusercontent.com/57681338/155384868-858cffdc-5408-42a3-b3d7-ac837336a098.JPG)

## D.3) Work Instance 3:
![workshot3 - 1](https://user-images.githubusercontent.com/57681338/155384905-7d532339-bc94-43b7-8947-33be91f902c3.JPG)
![workshot3 - 2](https://user-images.githubusercontent.com/57681338/155384913-dd50cc85-c5c9-40e4-8145-53e18657caf6.JPG)
![workshot3 - 3](https://user-images.githubusercontent.com/57681338/155384930-03929193-6622-4d37-a164-9c89e4392f76.JPG)

## D.4) Work Instance 4:
![workshot4 - 1](https://user-images.githubusercontent.com/57681338/155384940-7f57582f-9991-4cf0-b35f-8f71f616673b.JPG)
![workshot4 - 2](https://user-images.githubusercontent.com/57681338/155384946-24045e24-4a6f-493e-986d-1fa6918cb66c.JPG)

# Section E: Commit History
![commitHistory](https://user-images.githubusercontent.com/57681338/155398281-e1e0c85f-44ff-4330-bd20-0b3ce0bcefc7.JPG)
![octotree](https://user-images.githubusercontent.com/57681338/155398286-19b4d410-652c-4d08-9bbf-d9f89cf3a33d.JPG)

# Section F: Demonstrate Project
https://youtu.be/3cOIRqM4lvU

