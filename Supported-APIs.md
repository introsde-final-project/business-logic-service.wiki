### Supported API Requests

All the response of these APIs are in `JSON` format. Since we implement our business logic in the information that we obtain from Storage Service, we use `GET` request in this application.

`Request #1: GET /user`

Lists all the user in the database.

`Request #2: GET /user/{uId}`

Gives all the personal information plus health profile of user identified by {uId}. In addition to that it also gives a quote as *Thought of the Day* to the user. Furthermore, this request also obtains the suggested goals and activities based on the Blood Pressure of the User and Food based on BMI of the user.

`Request #3: GET /user/{uId}/{measureType}`

Returns the list of values of {measureType} for user identified by {uId}.

`Request #4: GET /user/{uId}/{measureType}/{hmhId}`

Returns the value of {measureType} identified by {hmhId} for user identified by {uId}.