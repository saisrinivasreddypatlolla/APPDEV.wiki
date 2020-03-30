# Search Page
This page will be shown only to the logged in user, it helps the user to search for a specific book he is interested in with the help of ISBN,Title or Author of the book. 
# Design
Search page contains a Drop down box, allowing him to choose type of search. User can choose between given options
* ISBN of a Book
* Title of a Book
* Author of a Book

A search button along with a input box is provided in the page, allowing him to enter the input and make search.

# Implementation

1. Search can be made with the help of LIKE keyword.
1. If the search is successful then results are shown else user is intimated with message ' No Results Found! '
1. Search should find the results for partially filled inputs
1. Results of the search are then attached with a anchor tags and are shown to the user
1. When user clicks on a particular anchor tag. Primary Key book is passed to the BookPage to render
1. BookPage will display the details of book. BookPage implimentation is [here.](https://github.com/saisrinivasreddypatlolla/APPDEV/wiki/Implementation-of-Book-page)

**Current status:**  Till now we have completed user registration and login pages for the user. Now, we have to implement the search page to search book


# Testing
Testing can be made to check wether the code written is behaving as per the expectations.
Here we can check with some test case including a completed search, partial search and a search with no results found. 
