### Request and Response

- Media type format
 Both request and response should be in JSON format
- Upon a request, the response should be either in status code 200, 201 or 204
  - with or without response data. If there is a response data the
format would always be in
  - ``` {"message": "success", .....more data if applicable... }```
- On Failure, the status code is either in 4xx or 5xx and in the format of
  - ``` {"errors": "String of The Error Message" }```