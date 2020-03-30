## Implementation of Book page

When the user clicks on the book link, it will redirect to this page. This page will give the information of the book like title, publish year, etc.
 
## Design:

Book details page contains a container displaying the details of the book as follows:

* ISBN
* Title
* Author
* Year of Publication

## Implementation
 
* When the user clicks on a specific book on the home page. It should redirect to another HTML page "bookdetails.html". The API call will be "/bookdetails". With the help of the primary key of books table of specific book, it is easy to get the book details and send it to the bookdetails.html page.
* Need to add a new route in application.py file.
* After retrieving the book details from the database, it will be displayed on the book page.
* The book title will be like a heading in the middle of the page. Author name and publication year below that with a smaller size.