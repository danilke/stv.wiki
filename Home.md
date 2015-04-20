# API


## Response codes
### Success
* SUCCESS 200
* CREATED 201
* ACCEPTED 202

### Errors
* UNAUTHORIZED 401
* FORBIDDEN 403
* NOT_FOUND 404
* METHOD_NOT_ALLOWED 405
* NOT_ACCEPTABLE 406
* CONFLICT 409
* UNSUPPORTED_MEDIA_TYPE 415

### Custom errors
* NO_CONNECTION 450
* JSON_PARSER_ERROR 451
* VALIDATION_FAILURE 452

### Server errors
* INTERNAL_SERVER_ERROR 500

## Jobs

### Job types
                 | Get list of job types
----------------:|-----------------
URL              | /jobtypes
Method           | GET 
Sample Call      | <pre>[<br>&#9;{<br>&#9;&#9;"id": "1",<br>&#9;&#9;"name": "Full-time",<br>&#9;&#9;"position": "0"<br>&#9;},<br>&#9;{<br>&#9;&#9;"id": "2",<br>&#9;&#9;"name": "Part-time",<br>&#9;&#9;"position": "1"<br>&#9;},<br>&#9;{<br>&#9;&#9;"id": "3",<br>&#9;&#9;"name": "Temporary",<br>&#9;&#9;"position": "2"<br>&#9;},<br>&#9;{<br>&#9;&#9;"id": "4",<br>&#9;&#9;"name": "Intern",<br>&#9;&#9;"position": "3"<br>&#9;}<br>]</pre>

## Candidates
                 | Get list of candidates jobs
----------------:|-----------------
URL              | /jobs/:job_id/candidates
Method           | GET
URL Params       | limit
Sample Call      | <pre>[<br>&#9;{<br>&#9;&#9;"id": "103",<br>&#9;&#9;"job": "inserted job",<br>&#9;&#9;"employee_profile": "inserted employee profile",<br>&#9;&#9;"status": "1"<br>&#9;},<br>&#9;{<br>&#9;&#9;"id": "109",<br>&#9;&#9;"job": "inserted job",<br>&#9;&#9;"employee_profile": "inserted employee profile",<br>&#9;&#9;"status": "1"<br>&#9;},<br>&#9;{<br>&#9;&#9;"id": "179",<br>&#9;&#9;"job": "inserted job",<br>&#9;&#9;"employee_profile": "inserted employee profile",<br>&#9;&#9;"status": "1"<br>&#9;}<br>]</pre>


## Candidates
                 | Get list of candidates jobs
----------------:|-----------------
URL              | /jobs/:job_id/candidates
Method           | GET
URL Params       | limit
Sample Call      | <pre>[<br>&#9;{<br>&#9;&#9;"id": "103",<br>&#9;&#9;"job": "inserted job",<br>&#9;&#9;"employee_profile": "inserted employee profile",<br>&#9;&#9;"status": "1"<br>&#9;},<br>&#9;{<br>&#9;&#9;"id": "109",<br>&#9;&#9;"job": "inserted job",<br>&#9;&#9;"employee_profile": "inserted employee profile",<br>&#9;&#9;"status": "1"<br>&#9;},<br>&#9;{<br>&#9;&#9;"id": "179",<br>&#9;&#9;"job": "inserted job",<br>&#9;&#9;"employee_profile": "inserted employee profile",<br>&#9;&#9;"status": "1"<br>&#9;}<br>]</pre>


## Employments

                 | Get list of filtered jobs
----------------:|-----------------
URL              | /employments
Method           | GET
URL Params   | limit
Sample Call      | <pre>[<br>&#9;{<br>&#9;&#9;"id": "103",<br>&#9;&#9;"job": "inserted job",<br>&#9;&#9;"status": "1"<br>&#9;},<br>&#9;{<br>&#9;&#9;"id": "109",<br>&#9;&#9;"job": "inserted job 2",<br>&#9;&#9;"status": "1"<br>&#9;},<br>&#9;{<br>&#9;&#9;"id": "179",<br>&#9;&#9;"job": "inserted job 3",<br>&#9;&#9;"status": "1"<br>&#9;}<br>]</pre>



                 | Apply for job
----------------:|-----------------
URL              | /employments/:employment_id
Method           | PUT
Data Params      | <ul><li><b>status</b>: current employment status, int (0 - awaiting, 1 - applied, 2 - rejected) [required]</li></ul>
Sample Call      | <pre>{<br>&#9;"status": "1"<br>}</pre>
Notes            | Change status to "apply"


                 | Reject job
----------------:|-----------------
URL              | /employments/:employment_id
Method           | PUT 
Notes            | Change status to "reject"

## Chats

                 | Get list of my chats
----------------:|-----------------
URL              | /chats
Method           | GET
URL Params       | profile=employee/employer
Sample Call      | <pre>[<br>&#9;{<br>&#9;&#9;"id": "3",<br>&#9;&#9;"created_at": "2015-01-13T09:33:46.638Z",<br>&#9;&#9;"name": "Tipa Job"<br>&#9;&#9;"title": "US President",<br>&#9;&#9;"new_messages_count": "3",<br>&#9;},<br>&#9;{<br>&#9;&#9;"id": "10",<br>&#9;&#9;"created_at": "2015-01-14T09:33:46.638Z",<br>&#9;&#9;"name": "Oracle"<br>&#9;&#9;"title": "Java Tester",<br>&#9;&#9;"new_messages_count": "2",<br>&#9;}<br>]</pre>


                 | Start new chat
----------------:|-----------------
URL              | /chats
Method           | POST
Data Params      | <ul><li><b>text</b>: Text, string [max: 512]</li><li><b>status</b>: status, int (0 - awaiting, 1 - read)</li></ul>
Sample Call      | <pre>{<br>&#9;"text": "Hello Mr. John Smith",<br>}</pre>

## Messages

                 | Get all messages of the chat
----------------:|-----------------
URL              | /chats/:chat_id/messages
Method           | GET
URL Params       | datetime
Sample Call      | <pre>/chats/:chat_id/messages?datetime=2015-01-10T14:25:14.674Z</pre>

                 | Write new message
----------------:|-----------------
URL              | /chats/:chat_id/messages
Method           | POST
URL Params       | None
Data Params      | <ul><li><b>text</b>: Text, string [max: 512]</li><li><b>status</b>: status, int (0 - awaiting, 1 - read)</li></ul>
Sample Call      | <pre>{<br>&#9;"text": "Hello Mr. John Smith",<br>}</pre>

## Profiles

                 | Get my employer profile
----------------:|------------------------
URL              | /employer_profile
Method           | GET

                 | Update my employer profile
----------------:|-----------------
URL              | /employer_profile
Method           | PUT
URL Params       | None
Data Params      | <ul><li><b>name</b>: Company name, string [max: 256]</li><li><b>website</b>: Company website, string [max: 256]</li><li><b>email</b>: Company email, string [max: 256]</li><li><b>phone</b>: Company phone, string [max: 32]</li></ul>
Sample Call      | <pre>{<br>&#9;"name": "Oracle",<br>&#9;"website": "www.oracle.com"<br>&#9;"email": "hr@oracle.com",<br>&#9;"phone": "00420765765765"<br>}</pre>

                 | Get my employee profile
----------------:|------------------------
URL              | /employee_profile
Method           | GET

                 | Update my employee profile
----------------:|-----------------
URL              | /employee_profile
Method           | PUT
URL Params       | None
Data Params      | <ul><li><b>first_name</b>: First name, string [max: 256]</li><li><b>last_name</b>: Last name, string [max: 256]</li><li><b>email</b>: User email, string [max: 256]</li><li><b>phone</b>: User phone, string [max: 32]</li><li><b>skill_list</b>: List of skills, string [max: 256]</li><li><b>education</b>: Academic degree, string [max: 256]</li><li><b>experience</b>: Working experience, int [max: 16]</li></ul>
Sample Call      | <pre>{<br>&#9;"first_name": "Jim",<br>&#9;"last_name": "Cook",<br>&#9;"email": "jim.cook@gmail.com",<br>&#9;"phone": "00420123123123",<br>&#9;"skill_list": "Java, JSP, Oracle",<br>&#9;"education": "Bc.",<br>&#9;"experience": "4"<br>}</pre>

## Filters
                 | Get my filter
----------------:|------------------------
URL              | /filter
Method           | GET
Sample Call      | <pre>{<br>&#9;"skill_list": "SAP, OS, db, servers, networks",<br>&#9;"hourly_rate": "30",<br>&#9;"location": "Praha Česká republika",<br>&#9;"nearbys": "100",<br>&#9;"categories": [<br>&#9;&#9;{<br>&#9;&#9;&#9;"id": "1",<br>&#9;&#9;&#9;"name": "Auto-moto"<br>&#9;&#9;},<br>&#9;&#9;{<br>&#9;&#9;&#9;"id": "3",<br>&#9;&#9;&#9;"name": "Pharmacy"<br>&#9;&#9;},<br>&#9;&#9;{<br>&#9;&#9;&#9;"id": "4",<br>&#9;&#9;&#9;"name": "IT"<br>&#9;&#9;}<br>&#9;],<br>&#9;"job_types":  [<br>&#9;&#9;{<br>&#9;&#9;&#9;"id": "1",<br>&#9;&#9;&#9;"name": "Full-time"<br>&#9;&#9;},<br>&#9;&#9;{<br>&#9;&#9;&#9;"id": "2",<br>&#9;&#9;&#9;"name": "Part-time"<br>&#9;&#9;}<br>&#9;]<br>}</pre>
Notes            | None


                 | Update my filter
----------------:|-----------------
URL              | /filter
Method           | PUT
URL Params       | None
Data Params      | <ul><li><b>skill_list</b>: list of skills, string [max: 256]</li><li><b>hourly_rate</b>: minimal hourly rate, int [max: ?]</li><li><b>location</b>: company location, string [?]</li><li><b>distance</b>: distance nearby, int [max: ?]</li><li><b>category_ids</b>: list of categories' ids, array of int</li><li><b>job_type_ids</b>: list of job types' ids, array of int</li></ul>
Sample Call      | <pre>{<br>&#9;"skill_list": "SAP, OS, db, servers, networks",<br>&#9;"hourly_rate": "30",<br>&#9;"location": "Praha Česká republika",<br>&#9;"distance": "100",<br>&#9;"category_ids": [1, 3, 4],<br>&#9;"job_type_ids": [1, 2]<br>}</pre>
Notes            | None



                 | Send device token after login
----------------:|-----------------
URL              | /devices
Method           | POST
URL Params       | None
Data Params      | <ul><li><b>platform</b>: string, "iOS" or "Android", depends on mobile application</li><li><b>enabled</b>: User has enabled notifications?, int (0 - no, 1 - yes)</li><li><b>device token or id</b>: string </li></ul>
Sample Call      | <pre>{<br>&#9;"platform": "iOS",<br>&#9;"enabled": "1", <br>&#9;"token": "4732b0455e1725d23f2791de55fc14c5786d6965701dddb99802485e2742c0e93"}</pre>
## Emails

Need to be discussed.