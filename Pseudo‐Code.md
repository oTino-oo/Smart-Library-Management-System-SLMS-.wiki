# USER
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

# MEMBER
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

# LIBRARIAN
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

# ADMINISTRATOR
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

# BOOK
 CLASS Book
    title
    author
    status

    FUNCTION getStatus()
        RETURN status

    FUNCTION setStatus(s)
        status = s
END CLASS