# Client-side Mashup #
![Screen capture of application](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-3/WikiImages/Wikiscreen.png)

### Team Details ###
Greg Brown & Muhammad Ali

Links:

[Greg's video](https://www.youtube.com/watch?v=HP9aJ8Kdmhk)

[Greg's html](https://github.com/toadSTL/CS5551_2-2_ICP/blob/master/ICP-3/CS5551-Tutorial-III/CS5551-Tutorial-III/nutrition.html)

[Greg's js](https://github.com/toadSTL/CS5551_2-2_ICP/blob/master/ICP-3/CS5551-Tutorial-III/CS5551-Tutorial-III/js/nutrition.js)

[Muhammad's Wiki](https://github.com/macgenius27/CS551_team_ICP/wiki/ICP_ASSIGMENT-3)

### Objective ###
Create a client-side mashup which allows users to input a food item and receive the calories per serving and serving weight in grams.  The page will also read out the user's input using IBM Watson text-to-speech API.

### Approach ###

Working from the examples provided in Tutorial-III source code and from experience with past tutorials we create an app, a controller, and functions which are called by the user and incorporate the users input through a button and text field respectively.  This is very similar to the ICP2.

### Input ###

Generally any food can be given as an input.  I used the following as examples:

chicken curry

cheese pizza

apple

### Output ###

The search term is spoken by the IBM Watson and the calories and serving weight in grams are displayed:

chicken curry: Calories: 243.26 cal Serving Weight: 234.57 g

cheese pizza: Calories: 2268.98 cal Serving Weight: 853 g

apple: Calories: 56.68 cal Serving Weight: 109 g

### Code Explanation ###

As we can see below the page presented to the user is an html page which uses angularjs (<script> at top) and our own nutrition.js functions (<script> at bottom).  The page uses a single app, 'nutritionModule', and a single controller, 'nutrutionController' and all the functionality on the page is included withing the scope of this controller.  The user has an input text field and what they write in that field is recorded in the 'food' variable.  When the 'Search' button is pressed getNutrition() and textToSpeech() functions are called.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <script type="application/javascript" src="http://code.angularjs.org/1.4.4/angular.min.js"></script>
    <title>Nutrition Client-Side Mashup</title>
    <link rel="stylesheet" href="css/bootstrap.min.css">
</head>
    <body>
        <div ng-app="nutrtionModule" ng-controller="nutritionController">
            <div class="col-md-8 col-sm-8"  style="width: 100%;">
                <h3>Search for Nutrition</h3>
                <form class="contact-form" >
                <!--HERE IS WHERE USERS SUBMIT FOOD-->
                    <input type="text"  ng-model="food" style="width: 50%;"  placeholder="Enter Food Name...">
                    <input type="button" ng-click="textToSpeech();getNutrition()" value="Search">
                </form>
            </div>
            <div>
                <div class="col-md-4">
                    Food: {{food}}
                </div>
                <div class="col-md-4">
                    Calories: {{calories}}
                </div>
                <div class="col-md-4">
                    Serving Weight: {{servingWt}}
                </div>
            </div>
        </div>
        <script src="js/nutrition.js"></script>
    </body>
</html>
```
These functions are defined in nutrition.js.  getNutrition() performs $http.get() request to get the data from the NutritionIX API, passing food as the searched variable.  The data object which is returned, provides 1 hit at index 0 and the 'fields' under that hit are the data.  We append unit labels to the data and pass to variables calories and servingWt.  As we can see above these variables are displayed int the \<div>s after the \<div> containing the <form>.

```javascript
var app = angular.module( 'nutrtionModule',[]);

app.controller('nutritionController', function($scope, $http){
    $scope.getNutrition = function () {
        $http.get('https://api.nutritionix.com/v1_1/search/' + $scope.food + '?results=0:1&fields=*&appId=ebef0451&appKey=1fb3db833bdba1e32c1a474ce5e7c2c8').success(function(data) {
            //Below call to console.log() for debugging
            console.log(data);
            $scope.calories=data.hits[0].fields.nf_calories + " cal";
            $scope.servingWt=data.hits[0].fields.nf_serving_weight_grams + " g";

            //BELOW calls to console.log() for debugging
            //console.log($scope.food);
            //console.log($scope.calories);
            //console.log($scope.servingWt);
        })

    }

    $scope.textToSpeech = function(){
        var speech = new Audio( "https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=53f0305f-8a97-4eda-8294-6d3a7cc24828&password=tUGiJiXidzJ6&text=" + $scope.food );
        speech.play();
    }
});
```

Lastly the textToSpeech() function gets the audio from the IBM Watson text to speech API, passing the 'food' variable.  The audio it gets back, a vocalization of the searched food, is then played.

### Conclusion ###

Creating a client-side mashup is useful because it collects data or functions from various sources and gives the user access to the data or functions in a single location, as we have seen in this programming exercise.  Additionally it can enable the functions to be independent so that, if one fails the others will not, however this is not implemented in my code.  The idea is to use multiple controllers which can be nested and thus data can be passed among them.

This was very useful practice in using APIs especially APIs with keys and using angularjs.

### References ###

CS5551-Tutorial-III.pptx

