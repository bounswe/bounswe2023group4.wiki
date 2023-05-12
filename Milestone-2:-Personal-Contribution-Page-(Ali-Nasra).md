## Personal Info:
* Name: Ali Nasra
* Group: B2
## Issue and wiki links:
| Contribution  | Related Issue(s) & Wiki Page(s) |
| ------------- | ------------- |
| Scrutinized Poll API's documentation for API implementation | [#72](https://github.com/bounswe/bounswe2023group4/issues/72) |
| Prepared a Swagger tutorial  | [#96](https://github.com/bounswe/bounswe2023group4/issues/96), [Tutorial Page](https://github.com/bounswe/bounswe2023group4/wiki/A-Comprehensive-Tutorial-to-Swagger)|
## Third Party URIs:
* Name: Create poll
* Route: https://api.pollsapi.com/v1/create/poll
* Description: Creates a poll given a question and at most 4 multiple options.
* Name: Get all polls
* Route: https://api.pollsapi.com/v1/get/polls?offset={offset}&limit={limit}
* Description: Allows the user to view their poll feed with a limit of almost 150.
## API functions:
### createPoll:
* Name: createPoll
* Route: localhost:8000/api/polls_createPoll
* Description: Enables the user to create a new poll instance on Poll API.
### ClearPoll:
* Name: ClearPoll
* Route: localhost:8000/api/polls_clearPoll/
* Description: Enables the user to delete all the polls already declared.
### collectPoll:
* Name: collectPoll
* Route: localhost:8000/api/polls_collectPoll/
* Description: Enables the user to retrieve all the polls declared.
## Unit tests:
* Test 1:<br>
We check for the correct creation of polls upon each respective creation call. To verify the result, we compute the number of created polls by that time. We have created 2 poll objects, hence the result must be 2.<br>
![1](https://github.com/bounswe/bounswe2023group4/assets/52269552/b531562c-2db6-4cdd-8098-9f47fe1d2705)
* Test 2:<br>
We check if we can fetch certain polls with a specific parameter. Here, our question is about the elections. In that case, we use the question attribute of the poll to check for the correctness of the response.<br>
![2](https://github.com/bounswe/bounswe2023group4/assets/52269552/fc9a5692-9ac0-4301-989e-8fefc282c2c6)
* Test 3:<br>
We demonstrate that we can create a new poll with different attributes. We verify the result by computing the number of created polls by that time. We have created 2 poll objects earlier and one now, hence the result must be 3.<br>
![3](https://github.com/bounswe/bounswe2023group4/assets/52269552/4c6c7979-643a-4c53-965a-e7dd23b83d8b)
## Sample calls:
### createPoll:
* headers: {'content-type': 'application/json'}
* status code: 200
* JSON: {'question':'How are you doing?', 'firstOption':'Fine', 'secondOption':'Good', 'thirdOption':'Bad', 'fourthOption':'Ambivalent'}
### ClearPoll:
* headers: No header is passed while making the call.
* status code: 200
* JSON: No JSON is passed while making the call.
### collectPoll:
* headers: No header is passed while making the call.
* status code: 200
* JSON: No JSON is passed while making the call.
## Significant Work related to this release:
* My most significant side contribution is investigating Swagger, preparing a didactic tutorial for the other team members, and incorporating relevant code into the API.
## Challenges encountered:
* Lack of familiarity with Backend and frontend development.
* Tackling Django and the sheer amount of embedded functionalities to be assessed.
* Finding a proper and easy API that satisfies the project's requirements and serves as a gentle introduction to backend development.