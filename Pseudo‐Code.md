# First iteration (Classes)
CLASS User

    userID
    userName
    userPassword

    FUNCTION Login(name, password)
        IF name = userName AND password = userPassword
            RETURN true
        ELSE
            RETURN false

    FUNCTION getUserType()
        RETURN "User"
END CLASS

CLASS Member : User

    booksBorrowed
    bookLimit

    FUNCTION checkBorrowingInfo()
        PRINT booksBorrowed
        PRINT bookLimit

    FUNCTION searchBook(title)
        PRINT "Searching", title

    FUNCTION checkAvailability(book)
        RETURN book.status

    FUNCTION reserveBook(book)
        IF book.status = "Available"
            book.status = "Reserved"

    FUNCTION getUserType()
        RETURN "Member"
END CLASS

 CLASS Librarian : User

    FUNCTION addBook(book)
        PRINT "Book added"

    FUNCTION removeBook(book)
        PRINT "Book removed"

    FUNCTION borrowRequest(member, book)
        IF book.status = "Available"
            book.status = "Borrowed"

    FUNCTION generateReport()
        PRINT "Report generated"

    FUNCTION getUserType()
        RETURN "Librarian"
END CLASS

CLASS Administrator : User

    FUNCTION createMember()
        PRINT "Member created"

    FUNCTION createLibrarian()
        PRINT "Librarian created"

    FUNCTION deactivateUser(user)
        PRINT "User deactivated"

    FUNCTION createLibraryRules()
        PRINT "Rules created"

    FUNCTION getUserType()
        RETURN "Administrator"
END CLASS

CLASS Book
    
    title
    author
    status

    FUNCTION getStatus()
        RETURN status

    FUNCTION setStatus()
        status = newStatus

END CLASS

# Second iteration (Classes)

CLASS User

    id
    name
    password

    FUNCTION Login(inputName, inputPassword)
        IF inputName = name AND inputPassword = password
            RETURN true
        ELSE
            RETURN false
    END FUNCTION

    FUNCTION getUserType()
        RETURN "User"
    END FUNCTION
END CLASS

CLASS Member : User

    booksBorrowed
    bookLimit

    FUNCTION checkBorrowingInfo()
        DISPLAY booksBorrowed
        DISPLAY bookLimit
    END FUNCTION

    FUNCTION searchBook(title)
        DISPLAY "Searching", title
    END FUNCTION

    FUNCTION checkAvailability(book)
        RETURN book.status
    END FUNCTION

    FUNCTION reserveBook(book)
        IF book.status = "Available"
            book.status = "Reserved"
        END IF
    END FUNCTION

    FUNCTION borrowBook(book)
        IF booksBorrowed < bookLimit AND book.status = "Available"
            book.status = "Borrowed"
            booksBorrowed = booksBorrowed + 1
        END IF
    END FUNCTION

    FUNCTION returnBook(book)
        IF book.status = "Borrowed"
            book.status = "Available"
            booksBorrowed = booksBorrowed - 1
        END IF
    END FUNCTION

    FUNCTION getUserType()
        RETURN "Member"
    END FUNCTION

END CLASS

CLASS Librarian : User

    FUNCTION addBook(book)
        DISPLAY "Book added"
    END FUNCTION

    FUNCTION removeBook(book)
        DISPLAY "Book removed"
    END FUNCTION

    FUNCTION borrowRequest(member, book)
        IF book.status = "Available"
            book.status = "Borrowed"
        END IF
    END FUNCTION

    FUNCTION reserveRequest(book)
        IF book.status = "Available"
            book.status = "Reserved"
        END IF
    END FUNCTION

    FUNCTION generateReport()
        DISPLAY "Report generated"
    END FUNCTION

    FUNCTION getUserType()
        RETURN "Librarian"
    END FUNCTION
END CLASS
CLASS Administrator : User

    FUNCTION createMember()
        DISPLAY "Member created"
    END FUNCTION

    FUNCTION createLibrarian()
        DISPLAY "Librarian created"
    END FUNCTION

    FUNCTION deactivateUser(user)
        DISPLAY "User deactivated"
    END FUNCTION

    FUNCTION createLibraryRules()
        DISPLAY "Rules created"
    END FUNCTION

    FUNCTION getUserType()
        RETURN "Administrator"
    END FUNCTION

END CLASS

CLASS Book

    title
    author
    status
    dueDate

    FUNCTION getStatus()
        RETURN status
    END FUNCTION

    FUNCTION setStatus(newStatus)
        status = newStatus
    END FUNCTION
END CLASS

# Main Program 

DISPLAY "Smart Library Management System"

DISPLAY user role options
1 Member
2 Librarian
3 Administrator

INPUT role

CREATE Book object
SET title, author, status

CREATE Member object
SET member details and borrowing limit

CREATE Librarian object
SET librarian details

CREATE Administrator object
SET administrator details

IF role = Member

    INPUT username
    INPUT password

    IF login successful

        REPEAT
            DISPLAY Member Menu
            INPUT choice

            IF choice = Search
                CALL searchBook

            IF choice = Check Availability
                CALL getStatus

            IF choice = Borrow Book
                CALL borrowBook

            IF choice = Return Book
                CALL returnBook

            IF choice = Reserve Book
                CALL reserveBook

            IF choice = Borrowing Info
                CALL checkBorrowingInfo

        UNTIL user exits

END IF


IF role = Librarian

    REPEAT
        DISPLAY Librarian Menu
        INPUT choice

        CALL librarian function

    UNTIL user exits

END IF


IF role = Administrator

    REPEAT
        DISPLAY Administrator Menu
        INPUT choice

        CALL admin function

    UNTIL user exits

END IF

END PROGRAM