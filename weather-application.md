
## TEAM-4

## MEAN STACK APPLICATION FOR REAL-TIME WEATHER FORECAST


### TEAM MEMBERS:
### PRANAY KRISHNA RACHAMADUGU(CLASS ID: 31)
### SOWMYA REDDY KATUKURI(CLASS ID: 20)
### ANMISHA BRAHMADEVARA(CLASS ID: 7)
### SAI PRASAD RAJU BOLLEPALLI(CLASS ID: 6)


## Motivation

### Our application is meant to share the weather details like temperature, air pressure, chance of rain and hourly forecast.

## Project Description

### This Application has a login and register pages where the first time user will enter their details in the register page and then login with their credentials. User credentials are stored in mongodb server as a database. When user logs into the page it displays home page displaying their name and also it displays other users who have registered. The home page contains weather-ingo icon and also logout icon. When user clicks on weather-info icon it navigates to the weather-info page and user can check the weather information by entering the city name in the check-box. It displays the weather in the specified place and also displays hourly weather information. If user clicks on logout icon then user will be re-directed to the login page.

## Login Component 

### The authentication service is used to login and logout of the application, to login it posts the users credentials to the API and checks the response for a JWT token, if there is one it means authentication is successful so the user details including the token are added to local storage.

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/1.png)

### CRUD methods for managing the users via the API

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/2.png)

### login component template contains a login form with username and password fields


![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/3.png)


### The typescript part of the login component 

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/4.png)


### Register component Template

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/5.png)

### Register Typescript

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/6.png)


### The config.json file where we declare the connections to the MongoDB

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/7.png)

### API Services for the application

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/8.png)


### Weather-info component where the functions to fetch the geolocation and weather details are implemented

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/9.png)

### Weather-info Template

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/10.png)


## Outputs

### Mongodb database

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/output2.png)

### Login page 

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/output3.png)

### Register page 

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/output1.png)


### Weather Information

![](https://github.com/pranaykrishna1/WeatherApplication/blob/master/Documents/output5.png)






