## Personal Info:
* Name: Ali Alperen Sönmez
* Group: B2
## Issue and wiki links:
| Contribution  | Related Issue(s) & Wiki Page(s) |
| ------------- | ------------- |
| Conducted a research about API's and found a usefull API for the practice app. | [#74](https://github.com/bounswe/bounswe2023group4/issues/74) |
## Third Party URI:
* Name: Exchange Rates
* Route: https://api.exchangerate.host/convert
* Description: Given parameters, returns a json about corresponding exchange rate.
* Name: REQRES
* Route: https://reqres.in/api/users/
* Description: Given parameters, returns a json about a list of fake users.
## API functions for Exchange Rates:
### GetExchangeRate:
* Name: GetExchangeRate
* Route: localhost:8000/api/exchange_rate_collect
* Description: Gives an exchange rate instance to the user by taking a json from the third party API.
### POSTExchangeRate:
* Name: POSTExchangeRate
* Route: localhost:8000/api/exchange_rate_new
* Description: This function is used to take an exchange rate from the user and put it to the database.
### ClearExchangeRates:
* Name: ClearExchangeRates
* Route: localhost:8000/api/exchange_rate_clear
* Description: Deletes all the exchange rate instances from the database.
## API functions for REQRES:
### GetData:
* Name: GetData
* Route: localhost:8000/api/user-1_collect
* Description: Gives a fake user profile to the user by taking a json from the third party API.
### POSTUser:
* Name: POSTUser
* Route: localhost:8000/api/user-1_new
* Description: This function is used to take a fake user profile from the user and put it to the database.
### ClearUsers:
* Name: ClearUsers
* Route: localhost:8000/api/user-1_clearall
* Description: Deletes all the fake user instances from the database.
## Unit tests for Exchange Rates:
* Test 1:<br>
Checking whether the exchange rate object is created.<br>
![1](https://github.com/bounswe/bounswe2023group4/assets/72912553/12bc5477-5310-4731-91be-5daea909c04b)
* Test 2:<br>
Checking whether we can get a response with given parameters.<br>
![2](https://github.com/bounswe/bounswe2023group4/assets/72912553/e0fd5e03-ab16-4818-83fe-1dd989831f5a)
* Test 3:<br>
Checking whether the post functionality works properly.<br>
![3](https://github.com/bounswe/bounswe2023group4/assets/72912553/92d5318c-7f01-49c0-baab-0bb87781573d)
* Test 4:<br>
Checking whether we can create an exchange rate by using third party API.<br>
![4](https://github.com/bounswe/bounswe2023group4/assets/72912553/08511b27-8a7c-4ab3-8e69-976bd20dfc7e)
* Test 5:<br>
Checking whether the clearall functionality works properly.<br>
![5](https://github.com/bounswe/bounswe2023group4/assets/72912553/66c31b88-c62a-4873-a4a9-55d1efcc2f20)
## Unit tests for REQRES:
* Test 1:<br>
Checking whether the user profile object is created.<br>
![1](https://github.com/bounswe/bounswe2023group4/assets/72912553/9d1d5e09-0eab-4f05-a6d2-7f59ed472670)
* Test 2:<br>
Checking whether we can get a response with given parameters.<br>
![2](https://github.com/bounswe/bounswe2023group4/assets/72912553/787cde6f-3361-4493-82e2-1f46484bd1aa)
* Test 3:<br>
Checking whether the post functionality works properly.<br>
![3](https://github.com/bounswe/bounswe2023group4/assets/72912553/43ab80ab-bde3-42d5-b274-c33e3e378d4f)
* Test 4:<br>
Checking whether we can create an exchange rate by using third party API.<br>
![4](https://github.com/bounswe/bounswe2023group4/assets/72912553/5123fecf-7b9a-478d-9987-0f7020bbc4fb)
* Test 5:<br>
Checking whether the clearall functionality works properly.<br>
![5](https://github.com/bounswe/bounswe2023group4/assets/72912553/bc91c71a-b039-4c7d-8a3e-df60b3d15b40)
# Challenges:
* One of the biggest challenges in this project was learning and implementing a new framework, Django.
* Debugging and troubleshooting were also significant challenges throughout the development process.
* Time management was another challenge, but it was manageable with effective planning and prioritization.
* Additionally, ensuring code quality and maintainability was a continuous challenge that required ongoing attention and effort.