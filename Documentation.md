# Lapse 
> Invest your time wisely - 
connect meaningfully


***

## Introduction

> This document outlines the requirements for the development of a social media network app that utilises time as a currency to encourage meaningful interaction on a digital platform between users. The application aims to provide an engaging environment where users can spend time engaging with content and earn time by creating meaningful or engaging content. Furthermore, users are encouraged to invest in content where they see potential in order to encourage creators further. The role of this platform is to encourage meaningful interactions and discourage mindless scrolling and bad content. By implementing a time-based economy the application will provide users with a novel and exciting experience.

> In this document, we will outline the functional and non-functional requirements for the development of this application.

### Objectives

The high-level objectives of the platform include:

1. Developing a user-friendly frontend for a mobile viewport with intuitive navigation and interactions to allow users to enjoy interacting with others on the platform without spending too much time getting familiar with the application. 

2. Utilising FireBase to securely manage user authentication.

3. Creating a NestJS API with services to manage user profiles, content creation, interacting with content and transferring content ownership. This should include the management of time spent and earned through all interactions

4. Utilising FireStore and other technologies to allow real-time interaction with user profiles and content as well as user’s real-time time balance

5. Implement a time-based economy that rewards quality users for creating quality content that encourages engagement and discourages bad content and mindless passive platform usage.

6. Implement a time-based scoring system to reflect user engagement and value to the platform. Users' time should thus decrease passively while using the platform and users should be penalised for posting unengaging content.

7. Allow users to manage their content portfolio from which they earn time.

8. Allow for personalisation including managing content that is for sale and changing avatars

9. Enforce a high-level of security in the application to protect user information.

10. Design a modular application that is extensible to allow for adding new functionality and features.

The scope of this project includes developing a software application using Angular with Ionic, Firebase and NestJS as the basic technologies. 


***

## User Characteristics


Users post content on their profile that is visible to all platform users. They are able to list their content as for sale. They will also interact with other users by engaging on their posts or purchasing other users' posts. Content sales or interaction will be their source of time revenue.

Users can be sub-classified loosely into creators and cultivators. Note that these aren’t formal user characteristics and that all users have equal access to the application and its features. These user characteristics refer to the anticipated type of users that will inevitably form through the design of the application.

* Creators will focus on creating quality content. Content sales or interaction will probably be their primary source of time revenue.

* Cultivators are those who appreciate quality content but who do not post themselves very often but are rather on the lookout for posts that are for sale with potential. Investments will most likely be their primary source of time revenue.

* Users may also choose to interact with the application in a manner that combines creation and cultivation. 


***

## User Interaction

> As a User:
* I can log into the platform or register for the platform
* I can change my avatar
* I can interact with content - view, buy and like 
* I can buy content from the marketplace
* I can view and manage my content portfolio
* I can view the posts I created in my profile 
* I can post my content and categorise it using hashtags
* The content I share is visible to all platform users
* I can sell my content on the marketplace by listing it with a price during post creation
* I have full access to the marketplace. So I can buy and sell content.

***

## Business Analysis

>To provide a social media platform where users can interact using posts, likes and comments to engage in a community. This will be done through community engagement by buying and selling posts, investing in content and creating sub-communities by utilising hashtags. The economy which users will use to buy, sell and invest will be time. Users will utilise the time given to them, to gain time by interacting with the community such that they don’t run out of time, otherwise their account will be suspended for a short period of time.

The social media platform creates an economy using time as a currency.

* The economy will incorporate investments
  * Users can buy content created by other users for a once-off time payment
  * Users can then earn the time generated by that content
  * Users can manage their portfolio 
* The economy will allow users to spend time interacting with the content they find interesting
  * Users can like posts that they find engaging by spending time
* The economy will allow users to earn time by owning content that many users interact with
  * Users will earn time rewards when the content they own is liked
* The economy will allow users to earn time by creating content that other users want to invest in
  * Users can list their content as for sale on the marketplace where other users can purchase their posts
  * Users set a base price for the content they listed

***

## The Economy

> The economy of the app can be modelled with these 4 categories. The tap is the way the app refills the user’s balances. The inventory is the way the user balance is handled, the drain is the method in the app that diminishes the user’s balance and converters are methods in the app that the user can exchange their balance for other items.

In the context of this app, it would be as follows:

> ### Tap:
* Users will get minutes daily for logging in.
* Users will receive minutes for engagement on their posts
> ### Inventory:
* Users’ minutes will accrue in a balance that will be visible at the top right of the app.
> ### Drain:
* Users’ minutes will tick down in real time whilst using the app
* Users will exchange some of their minutes to posts they interact with via liking
> ### Converters:
* Users will be able to purchase other posts on the app with their minute balance, which will transfer ownership and give them any kickback from the interaction.
* Users will be charged a flat amount to create content to ensure that posts are not spammed and to incentivize quality content creation.

***

## Our Features

> ### Users can create content:
* Upload a photo
* Write a caption
* Classify using a hashtag

> ### Users can view their own Profile:
* Containing their profile information
* Containing all the posts they created 

> ### Users can view their Portfolio:
* Focused on showing users the return on investment per post
* All posts users own are displayed with their likes, price and creator

> ### Feed (Dashboard page)
* Users can view the posts of all users 
* Posts will be updated in real-time
* All interactions with posts affect user time in real-time
* Users can click on a creator name and it will search for all posts owner or created by that user

> ### Search Feature
* Users can search for posts using:
  * Hashtags (predefined list)
  * Usernames
* Posts will be updated in real-time
* All interactions with posts are real-time

***

## Functional Requirements in Subsystems

> ### Authentication:
* Users must be able to register an account
* Users must be able to log into the app through their phone (or a web browser using mobile viewport for user-friendliness)

> ### Profile:
* Users must be able to edit their profile eg. edit bio, avatar
* Users must be able to see the posts they have created
  * Users must be able to list posts as for sale
* Portfolio Management
  * Users must be able to view what is in their portfolio
  * Users must be able to view a return on investments 


> ### Posting
* Users must be able to create posts
  * A post will consist of an image
  * Add captions to their post
  * Add a hashtag to their post to categorise
    * One hashtag per post
    * Chosen from a predefined list of hashtags
* Users must be able to list their posts as for sale or not for sale
  * if for sale a user must set price


> ### User Feed
* Search on the Explore Page: 
  * Filter by hashtag
  * Search for a username
* Scroll through content feed
  * Dashboard feed
    * View latest posts 
* View post descriptors:
  * Creator of the post’s profile picture and username
  * Number of likes
  * Price, if for sale
  * Hashtag category
  * For sale/not for sale
  * Post’s caption
  * Post content

> ### Interactions
* Users must be able to like posts
* Users must be able to buy posts

> ### Time
* Users must be able to see their current time-balance
* Users must get a time reward for daily login
* Users must be able to use time to buy content
* Users must be able to see their time revenue based on interactions

***

## Database Entities
The following details the database entities and how the data is stored in the database:
>### User
```
userID : "unique identifying string" -> (auto-generated firebase string)
displayName : "unique string" -> (derived from the users' email address)
email : "users' email address"
bio : "description of the user"
created : "dd/mm/yyyy at time" -> (timestamp of profile creation)
time : int -> (time balance remaining of the user)
photoURL : "image reference" -> (reference link to location in firebase storage where images are saved)
posts : collection -> (see below)
```

>### Posts
```
postID : "unique identifying string" -> (derived from user name and an autoincremented integer)
content reference to image -> (reference link to image stored in firebase storage) 
createdBy : "userID" -> (the user that created the post)
ownedBy : "userID" -> (current owner of the post)
createdAt : timestamp -> (date and time the post was created)
caption : "text" -> (caption of the post)
hashtag : "text" -> (hashtag of the post to categorize it)
likes : int -> (total likes accumulated by the post)
time : int -> (the amount of time the post has generated for the current owner)
listing : int -> (price of the post if it is for sale, otherwise is null)
```

***

> ### Use Case Diagrams

* Authentication Subsystem
  * <img width="228" alt="image" src="https://user-images.githubusercontent.com/114673615/235354861-05e73037-a67d-432e-a8d9-6a7cca0793ac.png">


* Profile Subsystem
  * <img width="338" alt="image" src="https://user-images.githubusercontent.com/114673615/235354883-c03f1edc-b771-451f-826c-4018f215f40c.png">

* Posting Subsystem
  * <img width="257" alt="image" src="https://user-images.githubusercontent.com/114673615/235354895-f340c7ee-ec9d-4bf2-af38-ab723a871142.png">


* Feed Subsystem
  * <img width="302" alt="image" src="https://user-images.githubusercontent.com/114673615/235354924-14e9e0b3-8145-47cd-98aa-18602124a295.png">


* Interactions Subsystem
  * <img width="199" alt="image" src="https://user-images.githubusercontent.com/114673615/235354946-1b239fec-ac3e-4317-b2b2-404e2daf14e5.png">




* Time Subsystem
  * <img width="285" alt="image" src="https://user-images.githubusercontent.com/114673615/235354958-605e7d72-0717-4a5f-828e-1c89d3e269c1.png">



***


## Links to other documentation

[Outline](https://docs.google.com/document/d/17qjp9B8DnrNBGhRxCDaeWYpsziJxXI8FT9sBEJ6DMpU/edit)

### Link to BrainStorm

[BrainStorm](https://docs.google.com/document/d/1CWA66m6hqk4uBFNDDhUyPOM4otkNWKjPN_4wtqR2xjM/edit)

### Link to Role Assignment

[RoleAssignment](https://docs.google.com/document/d/1eNBVnSzpq9CQx65Aa8NtL_8bcA1KYa5fpxKlyw6Vkew/edit)

### Link to Sprint Meetings

> Sprint 1 Review:
   - [Review With Arne](https://docs.google.com/document/d/1Md8VW1Clsl52nKa0miJfBo-pFiY3FG-pkidwdY7GlNU/edit)
   - [Review 1 With Liam](https://docs.google.com/document/d/1zYudbS-eO6qQBgslKn8hMnHg2sA09_sc9ztZKXgTWYw/edit)
   - [Review 2 With Liam](https://docs.google.com/document/d/1GgG9_8AvXk50zSeEaF-E7MqgFsQSnyVdRCTckFv_NiE/edit)
