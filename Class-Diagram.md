# Class Diagram Iteration 1
The image below shows my first iteration of a UML class diagram made with drawio for the Smart Library Management System (SLMS). At the top is a base class User with attributes userID, userName, and userPassword, and methods Login() and getUserType(). Three subclasses inherit from it: Member, Librarian, and Administrator.
Member includes attributes booksBorrowed and bookLimit, with methods for checking borrowing info, searching books, checking availability, and reserving books. Librarians has methods to add and remove books, process borrow requests, and generate reports. Administrators has methods to create members and librarians, deactivate users, and create library rules.
At the bottom is a Book class with attributes bookTitle, bookAuthor, and bookStatus, plus methods getStatus() and setStatus(). Arrows indicate inheritance from User to the three roles and associations from Member and Librarians to Book.

<img width="717" height="734" alt="image" src="https://github.com/user-attachments/assets/50cdc634-8353-4ee6-8afa-85e1737bbe6b" />

# Class Diagram Iteration 2 
The second iteration class diagram expands the functionality of the first one by adding operations that better reflect the SLMS requirements. 
In the Member class, new methods such as borrowBook() and returnBook() have been added to support the borrowing process and the attribute bookLimit helps enforce the rule that members can only borrow a limited number of books.
borrowRequest() and reserveRequest()  were added to the Librarian class to represent how librarians handle borrowing and reservation actions. 
Book class was improved by adding the dueDate attribute, allowing the system to track when borrowed books should be returned

<img width="804" height="797" alt="image" src="https://github.com/user-attachments/assets/1c9d711f-7975-433e-a50e-14ed49bb9792" />



