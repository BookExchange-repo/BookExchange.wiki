This document provides the API documentation for the BookExchange backend service and is subject to changes as the development goes on.

# Error Handling

_Example of JSON server responses:_
```
{
  ...
  "errors": ["FAIL_EXISTS_FIELD1", "FAIL_LENGTH_FIELD2", "CANNOT_CATEGORY_API"],
  ...
}
```

```
{
  ...
  "errors": [],
  ...
}
```

Generally, every valid JSON response from the backend server contains the `errors` string array containing any possible errors during the processing of the data for both GET and POST requests. Even if no errors have occurred, the string array still exists and is empty in this case.
If the key `errors` does not exist in an instance of a received response, it is safe to assume that the JSON response is invalid or corrupted.

The error messages themselves (string type) are delimited by the `_` character and do not contain whitespaces. The first token identifies the type of the error.

## Error types (level 1 token):
1. **_FAIL_**_... – a field is missing or malformed (more info below). When this error occurs, it does not mean that the API has finished processing. It is similar to a "_warning_" type. There may be multiple _FAIL_ type errors in one response.
1. **_CANNOT_**_... – a critical error that indicates that the operation has failed. For security reasons, the exact cause of the error isn't specified, however, it is usually because of incompatibility or wrong data between the client and the server, not a wrong format of the arguments. The presence of one such error implies that the server has stopped processing the request from the client.

## Level 2 token:
1. FAIL_**_TOKEN_**_... – the token at this position in case of a `FAIL` type error indicates the reason why such an error had occurred.

The valid options are: `EXISTS` (a required argument was not found/does not exist), `LENGTH` (the length of the argument does not meet the requirements).
1. CANNOT_**_TOKEN_**_... – the token at this position in case of a `CANNOT` type error shows the name of API category where the error had occurred.

For example: `USERS` or `BOOKS`.

## Level 3 token:
1. FAIL_TOKEN2_**_TOKEN3_** – this token in case of a `FAIL` type error indicates the name of the request field that is malformed.

For example: `ID` or `USERNAME`.
1. CANNOT_TOKEN2_**_TOKEN3_** – this token in case of a `CANNOT` type error indicates the name of the API that failed to process the request.

For example: `GETINFO` or `GETALL`.

# API Listing
* **/api/books/add**, request method: `POST`

_Example of JSON server responses:_
```
{
  "errors": ["CANNOT_BOOKS_ADD"]
}
```

```
{
  "errors": ["FAIL_EXISTS_DESCRIPTION", "FAIL_LENGTH_PRICE"]
}
```

```
{
  "id": "2",
  "errors": []
}
```

This API takes a JSON string supplied via a POST HTTP request to the server. It requires the followings arguments as keys inside the JSON string: `title`, `description`, `price`, `imagepath`. All the values are of string type.

In case of a successful processing, the API returns an ID of the book as a string.

1. `title` – the title (name) of a book to be added (character limit: _254_).
2. `description` – the description of a book to be added (character limit: _8190_).
3. `price` – the price of a book to be added as a decimal string, for example: `22.4587`. The resulting value that is added into the database will be rounded up to 2 decimal places (like `22.46` in this example). (character limit: _9_).
4. `imagepath` – the path to the image folder associated with the current book. This path can be retrieved from the image uploading API. (character limit: _510_).

* **/api/books/getinfoid**?id=_{BOOK_ID}_, request method: `GET`

_Example of JSON server responses:_
```
{
  "genreid": "0",
  "pubyear": "2015",
  "author": "Author",
  "isbn": "0123456789012",
  "postdate": "1520025533",
  "description": "Book description",
  "language": "0",
  "title": "Book title",
  "userid": "3",
  "condition": "The item is in good condition.",
  "imagepath": "images/RtKvPScMmX/",
  "price": "25.70",
  "publisher": "BookCompany Ltd.",
  "id": "3",
  "errors": [],
  "likes": "4"
}
```

```
{
  "errors": ["CANNOT_BOOKS_GETINFOID"]
}
```

This API returns the detailed information about a book given a string of the book's ID number.

1. `id` – the book's ID number as a string. The ID format may change later during development.

* **/api/books/getall**, request method: `GET`

_Example of JSON server responses:_
```
{
  "books": [
    {
      "genreid": "0",
      "pubyear": "2015",
      "author": "Author",
      "isbn": "0123456789012",
      "postdate": "1520017668",
      "description": "This is the description for the C++ book.",
      "language": "0",
      "title": "C++ Book",
      "userid": "1",
      "condition": "The item is in good condition.",
      "imagepath": "images/RtKvPScMmX/",
      "price": "24.98",
      "publisher": "BookCompany Ltd.",
      "id": "1",
      "likes": "4"
    },
    {
      "genreid": "0",
      "pubyear": "2015",
      "author": "Author",
      "isbn": "0123456789012",
      "postdate": "1520017760",
      "description": "This is the description for the C++ book2.",
      "language": "0",
      "title": "C++ Book2",
      "userid": "1",
      "condition": "The item is in good condition.",
      "imagepath": "images/RtKvPScMmX/",
      "price": "25.00",
      "publisher": "BookCompany Ltd.",
      "id": "2",
      "likes": "4"
    },
    {
      "genreid": "0",
      "pubyear": "2015",
      "author": "Author",
      "isbn": "0123456789012",
      "postdate": "1520025533",
      "description": "Book description",
      "language": "0",
      "title": "Book title",
      "userid": "3",
      "condition": "The item is in good condition.",
      "imagepath": "images/path/",
      "price": "25.70",
      "publisher": "BookCompany Ltd.",
      "id": "3",
      "likes": "4"
    }
  ],
  "errors": []
}
```

```
{
  "errors": ["CANNOT_BOOKS_GETALL"]
}
```

In case of a successful processing, the API returns an array of all books with the JSON key `books`.