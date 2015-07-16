# Objective

My app, Dishcovery, caters to adventure-seeker foodies in "traveling the world" by instantly suggesting restaurants from countries they’ve never tried before within their budget and distance constraints. 

(another possible feature not in mvp: save "countries" that the user liked; could later tap that country again to reveal more top restaurants with that country)

# Audience

They only need a minute to use the app during breakfast, lunch, or dinner.

Target audience age: Millenials, 18-25

# Experience

When the user opens the app, he is greeted with two questions, both of which he answers with two button taps: How much do you want to spend this meal? How far do you want to travel? Based on these constraints, the app will then take the user to a screen where a new exotic restaurant is waiting for the user -- a restaurant from a country of which the user has most likely never tried before. After eating, he/she presses the "Eaten" button, and the app takes the user to a world map with a country filled in green. This is the country the user just ate at. The joy of shading these countries green, in addition to the pleasure of discovering and learning something new every time he/she uses Dishcovery, are what drives the user to keep using the app.

A UI kind of like Codecademy -- clean and rewarding -- is what inspires my design.

# Technical

## External Services

I am using Yelp's API for restaurant database, location, rating, and hours; and the Google Places API for prices.

## Screens

1. Lets user choose meal budget and radius of travel
2. Shows the user the restaurant chosen for him/her
3. A map of the world in grey, with "countries" that the user has eaten at in green
4. Login screen

## View/View Controllers/Classes

Views: 1 for every controller
View Controllers: 4: meal budget/radius of travel, restaurant chosen for him/her, map 

## Data Models

Login
Budget/travel constraints
Location
Restaurant suggestion
Food history
Map

# MVP Milestones
## 7/13 - 7/17
- Rough storyboard of app (1 day)
- Read Yelp API & Google Places API (1 day)
- Make test user (1 day) (maybe not)

## 7/20 - 7/24
- Implement Yelp API
- Flesh out Design Doc

## 7/27 - 7/31
- Implement Google Places API

## 8/03 - 8/07
- Make an interactive map using Google Maps API
- Design the app using Sketch (2 day)

## 8/10 - 8/14
- Debug