# IPT 2 Week 2 Take-Home Lab: Library Catalog in JSON

**Name:** ELLAINE JOY AGCAOILI
**Section:** BSIT-3B

## Part 1: Error Table

| Line | Error | Fix |
|------|-------|-----|
| 3 | Key uses single quotes | `"location"` |
| 9 | `True` is capitalized (JSON booleans are lowercase) | `true` |
| 10 | Leading zero in number `03` | `3` |
| 11 | Trailing comma inside the genres array `"Classic",]` | `["Novel", "Classic"]` |
| 11 | Trailing comma after the last property in the object | Removed the comma after `]` |
| 14 | Key `isbn` has no quotes | `"isbn"` |
| 16 | Comments (`//`) are not allowed in JSON | Removed the comment |
| 18 | Missing comma after `"copies": 2` | `"copies": 2,` |

## Screenshots

### catalog.php working
![catalog working](catalog.php.png)

### Postman: Part 4 (4 requests, with status code and Content-Type)
1. books-api.php
2. books-api.php?genre=Poetry
3. books-api.php?available=true
4. books-api.php?genre=Classic&available=true

![postman 1](books-api.png)
![postman 2](peotry.png)
![postman 3](available.png)

### Postman: books-db.php 500 response (MySQL stopped)
![db 500](500.png)

### Other screenshots (jsonlint, catalog error, Postman 4, books-db working)
![screenshot 1](Screenshot%202026-12-08%20105245.png)
![screenshot 2](Screenshot%202026-12-08%20105334.png)
![screenshot 3](Screenshot%202026-12-08%20110315.png)
## Reflection Questions

1. Why does books-api.php send a Content-Type: application/json header, but catalog.php does not?

The header tells other programs that the response is JSON data, so they know how to read it. catalog.php shows a web page in the browser, and PHP already sends it as HTML by default. That is why it needs no extra header.

2. In Part 5, why did you have to convert "1" to true and "Poetry,Classic" to an array before sending the JSON?

The database gives every value back as plain text. The JSON has to use the correct types, which are a boolean for available and an array for genres. If I skipped the conversion, the output would not match the format from Part 4, and other programs could read it wrongly.

3. What would happen to another program reading your API if you forgot array_values() after filtering?

array_filter() keeps the old index numbers, so some numbers are skipped. Because of that, books would be sent as an object with odd keys instead of a list. A program expecting a normal array could break or read the data wrongly.
