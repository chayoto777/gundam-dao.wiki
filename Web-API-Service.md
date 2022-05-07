# Overview
Movie API is a JSON-based API that can be used to search list of movies with id, title, genre, year and add new rating to movies.

## Common Components
## Common request headers
```
content-type: application/json
```
## Common response status code
```
200: Request successful.
201: Request successful and new resource was created.
404: Not found.
```
## Response status code
| Status code      | Description of status code|
| ----------- | ----------- |
| 200 (OK)      | Request successful.       |
| 201 (Created)   | Request successful and new resource was created.        |
| 202 (Accepted) | Request received but not act upon. |
| 203 (Non-Authoritative Information) | the returned metadata is not exactly the same as is available from the origin server, but is collected from a local or a third-party copy.|
| 204 (No Content) | No content to send for this request. |
| 400 (Bad Request) | Server can't or won't process the request due to something that is perceived to be a client error |
| 401 (Unauthorized) | The client must authenticate itself to get the requested response. |
| 403 (Forbidden) | The client does not have access rights to the content. |
| 404 (Not Found) | The server can not find the requested resource. |
| 500 (Internal Server Error) | The server has encountered a situation it does not know how to handle. |

## HTTP Request   
Example request.   
Get all the gunpla.   
Curl   
```
@app.get("/gunpla/")
async def root():
     return {"info": gunpla_dao.get_all_gunpla()}
```

![image](https://user-images.githubusercontent.com/68981562/167255854-90e06710-e368-4cee-919d-5d276f03ad49.png)

