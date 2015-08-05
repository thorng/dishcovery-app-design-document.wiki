# Objective

My app, Dishcovery, caters to adventure-seeker foodies in "traveling the world" by instantly suggesting restaurants from countries they’ve never tried before within their budget and distance constraints. 

(another possible feature not in mvp: save "countries" that the user liked; could later tap that country again to reveal more top restaurants with that country)

# Audience

Dishcovery targets adventure-seeking foodies who wish to culturally diversify themselves by traveling and exploring, but also have a day-to-day routine and thus cannot travel and explore every day.

They only need a minute to use the app during breakfast, lunch, or dinner.

Target audience age: Millenials, 18-25

# Experience

When the user opens the app, he is greeted with two questions, both of which he answers with two button taps: How much do you want to spend this meal? How far do you want to travel? Based on these constraints, the app will then take the user to a screen where a new exotic restaurant is waiting for the user -- a restaurant from a country of which the user has most likely never tried before. After eating, he/she presses the "Eaten" button, and the app takes the user to a world map with a country filled in green. This is the country the user just ate at. The joy of shading these countries green, in addition to the pleasure of discovering and learning something new every time he/she uses Dishcovery, are what drives the user to keep using the app.

UI Inspirations:
- Codecademy.org
- QuizUp

# Technical

## External Services

* Google Place's API for restaurant database, location, rating, and hours
* CoreLocation Framework to grab the user's current location
* SwiftCSV to parse a .csv file into a Swift dictionary
* Realm to store user's food history

## Screens

1. Lets user choose meal budget and radius of travel
2. Shows the user the 3 restaurants chosen for him/her
3. Shows more detailed results for each restaurant after the user clicks on a restaurant
4. A map of the world in grey, with "countries" that the user has eaten at in green
5. Loading screen

## View/View Controllers/Classes

Classes:
1. One for every View Controller
2. .csv parser class
3. Country randomizer algorithm class
4. Restaurant Object
5. Network class for network requests

Views: 
1. One for every controller
2. One for every restaurant choice (3 max for restaurant overview screen)

View Controllers: 
1. Meal budget/radius of travel
2. Restaurant chosen for him/her
3. Map 

## Data Models

Login
Budget/travel constraints
Location
Restaurant suggestion
Food history
Map

# MVP Milestones
## 7/13 - 7/17
- [x] Rough storyboard of app (1 day)
- [x] Read Yelp API & Google Places API (1 day)

## 7/20 - 7/24
- [x] Implement Google Places API
- [x] Flesh out Design Doc
- [x] Implement CoreLocation Framework, get user's longitude/latitude
- [x] Parse txt file of countries into a Dictionary
- [x] Create randomizer algorithm
- [x] Link all variables collected (CoreLocation, Randomizer) with Google Places API to get info
- [x] Finish MVP!! :dancer: 

## 7/27 - 7/31
- [x] Display restaurant on new InfoViewController!
- [ ] Create a ViewController for restaurant picker, 3 restaurants
- [x] Create a beautiful Sketch mockup
- [ ] Implement Sketch assets into XCode
- [ ] Start polishing app
- [ ] Improve randomizer algorithm

## 8/03 - 8/07
- [ ] Make an interactive map using Google Maps API
- [ ] Debug/Clean code

## 8/10 - 8/14
- [ ] Debug