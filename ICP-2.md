Team Details:  Gregory Brown (me) and Muhammad Ali worked together on this ICP assignment.  We are both members of team 2 along with David Oh and Pravalhika Kampally.

Objective:  To create a single page application which takes State Code and City Name and returns the weather forecast for that City for the next 5 hours.

Approach:
I began by modifying existing weather.html page provided in the tutorial II source code.
The weather.html file includes the ng-app "weather", ng-controller "weatherctrl", and the function getWeather() which is called when the button is clicked.
![weather.html](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-2/WikiImages/1.png)
I for the most part kept these, but heavily modified the getWeather() function which began with making it more general.
To do this I created text input fields to take the state code and the city name.  Additionally, I modified the getWeather() function to take a state and city, i.e. getWeather(state, city).
The state and city are then passed to the $http.get() request url.
![Changes Highlighted](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-2/WikiImages/2.png)
After testing that this worked I removed some of the unnecessary console.log()s and the css, as neither contributed to the function of the page.


The next step was to get forecast instead of (or as I eventually decided, in addition to) the current weather.
The Weather Underground api also provides an 'hourly' forecast when 'hourly' is replaced with 'conditions' in the url for the $http.get() request.
However this also changes the 'object' returned by the $http.get() request.
To keep up with that I went to the url "http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/MO/Kansas%20City.json" in my browser to see the structure of the new object.
![api object](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-2/WikiImages/3.png)
From this I gathered that to retrieve the temperature from the new object I should set temp = data.hourly_forecast.temp.english;.
After updating the data paths, the url, and a bit of housekeeping with variable names, the code looked like this:
![updated code](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-2/WikiImages/4.png)
However this did not work!  As you can see below in the console log, the data paths were wrong because hourly_forecast is an array! (I had been wondering how I was going to get the separate hours called for in the assignment)
Hence the proper data path for temp should have been data.hourly_forecast[0].temp.english;. (Very glad I didn't take out all the console.log()s so that the data was available).
![Testing with Console](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-2/WikiImages/5.png)
After updating he data paths again the code ran and provided the forcast for the next hour!  


The next step is to get the first 5 entries in the array.  To do this I needed to make the forecast and forecastIcon variables into arrays to accept the data.
Then I created a while loop to populate the forecast and forecastIcon arrays.  Finally using ng-repeat and $index I set up the div to print out the hourly forecasts and forcast Icons.
This is what the code looked like:
![newly updated code](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-2/WikiImages/6.png)


Finally after seeing this in action, I decided that for the usefulness of the page I wanted to see the current weather as well as information about the times of the upcomming forecasts.
Below is the final code:
![final code](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-2/WikiImages/7.png)
And lastly a screen shot of the applicaiton running:
![running ap](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-2/WikiImages/8.png)

Input: MO, Kansas City
Output: (shown above) Kansas City, Mo it is 75 F and Mostly Cloudy
Las Update on August 31, 11:10 AM CDT
Forecast for Kansas City at 12:00 pm is 79.3 F and Mostly Cloudy
Forecast for Kansas City at 1:00 pm is 83.3 F and Partly Cloudy
Forecast for Kansas City at 2:00 pm is 86.2 F and Partly Cloudy
Forecast for Kansas City at 3:00 pm is 90.4 F and Clear
Forecast for Kansas City at 4:00 pm is 90.7 F and Clear

Conclusion:  During the tutorial for this in class programming assignment we learned about HTML5; differences between local storage, cookies, and cache; CSS; CSS3; Bootstrap, JS Lint; Javascript; Angularjs; and AJAX.  For me much of the information about javascript/angularjs was new and very helpful in completing the assignment.  This assignment was very useful for learning about passing variable to js functions, retrieving data via $htttp.get() requests,  and for learning javascript in general. 

References: http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/state%20code/cityname.json
& ICP tutorial II ppt

Muhammed Ali's ICP wiki https://github.com/macgenius27/CS551_team_ICP/wiki/ICP_ASSIGMENT-2
