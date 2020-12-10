# This is an introduction to a Library.

This project is for a school assignment, where we have to put together a Library including different Classes and use of Methods.


***


##### It will include various of classes, there'll add together in the Main program:

> * [**Loanee** Class]()
> * [**Person** Class]()
> * [**Book** Class]()
> * [**Library** Class]()
> * [**Program** Class]()


##### Table of what will be contained in the different classes:

|            |          Fields           |         Property        |         Constructor         |     Methods     |
|------------|---------------------------|-------------------------|-----------------------------|-----------------|
| **Loanee** |        loaneeNumber       |        LoaneeNumber     | Loanee(int, string, string) |      None       |
| **Person** |           None            |        Email & Name     |                             |      None       |
|  **Book**  |           None            |Title, Author, IsbnNumber| Book(string, string, string)|      None       |
|**Library** |libraryName, loanees, books| Loanees & Books (Lists) |       Library(string)       |GetLibrary(), CreateLoanee(), GetLoanee(), GetAllLoanees(), CreateBook(), GetBook(), GetAllBooks()|
|**Program** |  menuSelect & new Library |           None          |           None              | Main() & Menu();|