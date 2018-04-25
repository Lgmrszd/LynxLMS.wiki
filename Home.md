# LynxLMS
## Introduction
LynxLMS is a library management system developed as a course project for Introduction to Programming II course (BS1 S18). This project uses Python 3.6.3 and PyQT 5 (Graphical User Interface), Peewee 2.10.2 (Object-Relational Mapping) frameworks.
## Installation
Download and install Python 3.6.3 (or higher) environment. Clone or download all source files from GitHub (https://github.com/Lgmrszd/LynxLMS) and install requirements using the command
`python3 -m pip install -r requirements.txt`
To run application simply run main.py
## Working principles
We have distributed all operations on the database through 8 managers

![Managers](https://imgur.com/D2awidN.png)

User manager performs operations on users, group manager on groups and document manager on documents and copies, also it deals with priority queue for documents and with outstanding requests. Booking manager (or booking system) performs such operations as check out. document copy, return a copy, pay fine and renew. Also, this module allows the user to view check out history and check available copies of the certain document. Task manager is able to place and run tasks at a certain time, event manager implements observer pattern and notifier is being used to notify users via email.
Several important points about working principles of specific parts of the project are presented below.
### Documents
* Document has several copies.
* Librarian is able to check out a certain copy to a certain user.
* It is possible to add copy only if information about a document is already in the system.
* If the document has no copies or all of them are deleted, a document is considered as deleted.
* It is not possible to delete information about document or copy completely from a system (for a librarian), but they can be marked as removed and then they cannot be checked out.
### Users
* As for documents it is not possible to remove a user from the system completely, but it is possible to change the group of user to ‘Deleted’ and then check out will be forbidden for this user.
### Queue
* If there is now any available copy of certain document left, the user is placed in a queue
* If someone returns or adds copy, a user with the highest priority will receive this copy
* The queue can be abandoned, all users will be notified
### Outstanding request
* If there is no available copy of certain document left, a librarian can place an outstanding request for specific user and this document.
* After the request is placed, queue for the document abandoned and no one can renew this copy during the request.
* Request cancels when the user for whom this request was placed receive copy of the document.
* First available copy will be checked out to the user immediately.
### Auth
* Every operation on UserAuth (Librarians and admin) require admin's login and password as confirmation to separate Auth and AuthUsers classes (Auth depends on AuthUsers, but AuthUsers doesn't depend on Auth).
* All operations which require authentication are being logged into main.log
* Logging format is: `(date and time)    | (Message type) (Tag) class.method( Arguments ) : (Response or clarification)`

`(date and time)` - date and time in the format `YYYY-MM-DD HH:MM:SS,MS`

`(Tag)` - AG - access granted, AD - access denied, AU - operation on AuthUsers

`(Arguments)` - arguments passed to the function. Objects that are data models can be represented as `Class[id]`, integers as `int(value)` strings `as 'value'`

`(Response or clarification)` - contains some additional information. For example, for add operations, it contains an ID of a new element
### Check out history
* Every check out and return operations are written in history.
* It is not possible to edit or remove any information from check out history using LMS.
### Tasks
* Tasks are performing in separate thread and using signals to inform GUI.

## Representation of classes
![OOP representation](https://imgur.com/4nLdyrI.png)
Every document type is represented as a separate class that inherits from common document class.
## Database
In this project, SQLite is used as a primary database. All data is represented in several data models.
![Data models](https://imgur.com/mTNKkVF.png)
Copies, users, groups, history and each document type (excluding base model) are represented in separate tables. The connection between tables is shown in the diagram below
![Tables](https://imgur.com/h0l2Y3i.png)
## Final Notes
If you have any issue with this application, please report about it using Github. Also, if you want to contact us, use email `a.antonov@innopolis.ru` .