There are several APIs used as part of this project:

User Model:     
In order to interact with the user Model we use following API
* Get user by id :  http://trips-diaries.herokuapp.com/api/user/5a0407743cc55a0004fc77c0
* Get user by username: http://trips-diaries.herokuapp.com/api/user?username=alice

Trip Model:     
Since each user in this application can create a trip, there is an API to interact with Trip Model.The trip Model will store all the information related to the trip.  
A user can create , Update , Retrieve and Delete a Trip.
* Find trip by Trip Id : http://trips-diaries.herokuapp.com/api/trip/5a2cb40dce4f6e00047b9a1f
* Get all the trip of a user:  http://trips-diaries.herokuapp.com/api/user/5a0407743cc55a0004fc77c0/trip

Feeds Model:
Feeds are basically user stories. In this application I have created two types of feed.
1. User Feed( Stories of users being followed )
2. Trending Feed ( Famous stories based on likes and popularity)

* User Feed: http://trips-diaries.herokuapp.com/api/feed/5a2cb391ce4f6e00047b9a1c (Alice follows bob, she will see all the stories by him)
* Trending Feed: http://trips-diaries.herokuapp.com/api/feed 

Since,It is a photo based social network, where individuals can share there snaps, I used Flickr APIs to search and upload 
images as part of creating new trip.
To interact with the api we can search using a keyword. For e.g to seach for "London":
* https://api.flickr.com/services/rest/?method=flickr.photos.search&format=json&api_key=afc3a349ce4a23b2b5e7cd58057ca057&text=london        
Using this API I am getting: Desription, URL , Location which will be used to describe the picture, the information can also be updated except the URL.

Admin Model:
Admin is responsible for administration of users, he can see all the users and has authority to delete the user:
* http://trips-diaries.herokuapp.com/api/users/



