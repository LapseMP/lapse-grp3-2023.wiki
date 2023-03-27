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

8. Allow for personalisation including privacy of user profile and managing content that is for sale.

9. Enforce a high-level of security in the application to protect user information.

10. Design a modular application that is extensible to allow for adding new functionality and features.

The scope of this project includes developing a software application using Angular with Ionic, Firebase and NestJS as the basic technologies. 


***

## User Characteristics

_Note that all users will be public in the first iteration of the project_

The users of the social media application can be classified into two categories, namely:

1. Private Profile Users 
2. Public Profile Users.

Private Profile users are users who select the content on their profile to be visible only to pre-approved users (friends/followers). Private Profile users cannot list their content as for sale. They will interact with other users, both public and private, and investments will most likely be their primary source of time revenue.

Public Profile users are users who select the content on their profile to be visible to all platform users. They are able to list their content as for sale. They will also interact with both private users whom they follow and public users. Content sales or interaction will probably be their primary source of time revenue.


***

## User Interaction

> As a Private User:
* I can log into the platform
* I can manage my profile settings
* I can interact with public content - view, like and comment
* I can interact with the private content of users I follow
* I can share content with users who follow me
* I can accept and reject follow requests
* I can buy content from the marketplace
* I can view and manage my content portfolio
* I can post my content and categorise it using hashtags

> As a Public User:
* I can do everything a private user can do
* The content I share is visible to all platform users
* I can sell my content on the marketplace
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
  * Users can comment on engaging content by spending time
  * Users can comment and like other users' comments - as soon as we do this comments become content, making a recursive type structure that may be difficult to manage… Maybe add once basic functionality is in place?
* The economy will allow users to earn time by owning content that many users interact with
  * Users will earn time rewards when the content they own is liked
  * Users will earn time when the content they own is commented on
* The economy will allow users to earn time by creating content that other users want to invest in
  * Users can list their content as for sale on the marketplace where other users can invest
  * Users set a base price for the content they listed
* The economy will enforce increased tax as user time balance increases to discourage users from earning time but not spending it through interaction.
  * Base tax percentage for any user above the tax bracket
* Commission will be paid to the platform during transactions to recycle time back into the platform economy - we can make this equal exchange, but then people may only like users' posts who have high time balances since it's cheaper, alternatively, the extra time can just disappear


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
* Users’ minutes will tick down in real-time whilst using the app
* Users will be taxed on certain transactions such as bidding for other posts.
* Users will exchange some of their minutes to posts they interact with via commenting, liking, etcetera. 
> ### Converters:
* Users will be able to purchase other posts on the app with their minute balance, which will transfer ownership and give them any kickback from the interaction.
* Users will be charged a flat amount to create content to ensure that posts are not spammed and to incentivise quality content creation.

***

## Our Features

> ### Users can create content:
* Upload a photo
* Write a caption

> ### Users can view their own Profile:
* Containing their profile information
* Containing all the posts they created and own

> ### Users can view their Portfolio:
* Focused on showing users the return on investment per post
* All posts users own are displayed

> ### Following Feed (Home page)
* Users can view posts of users whom they follow
* Posts will be updated in real-time
* All interactions with posts are real-time

> ### Trending Feed (Home page)
* Users can view posts that are currently trending
* Posts will not be updated in real-time, but retrieved based on conditions to be trending
* All interactions with posts are real-time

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
* Users must be able to recover passwords

> ### Profile:
* Users must be able to choose either to change their privacy settings (public and private)
* Users must be able to edit their profile eg. edit bio, profile picture
* Users must be able to follow certain people and accept follow requests
* Users must be able to see the posts they have created
  * Public users must be able to list posts as for sale
* Users must be able to see and respond to notifications:
  * Offers on listed posts
  * Follow requests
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
* Public users must be able to list their posts as for sale or not for sale
  * if for sale a user must set price


> ### User Feed
* Search on the Explore Page: 
  * Filter by hashtag
  * Search for a username
* Scroll through content feed
  * Following feed:
    * Users who you follow
  * Trending feed
    * Posts that are currently trending
  * Search feed
    * Posts that you filtered through search
* View post descriptors:
  * Creator of the post’s profile picture and username
  * Number of likes
  * Number of comments
  * Price if for sale
  * Hashtag category
  * For sale/not for sale
  * Post’s caption
  * Post content

> ### Interactions
* Users must be able to like posts
* Users must be able to comment on posts
* Users must be able to buy posts

> ### Time
* Users must be able to see their current time-balance
* Users must be able to see the cost of their actions after interacting 
* Users must get a time-reward for daily login
* Users must see the amount they are taxed based on their time balance
* Users must be able to use time to buy content:
 * Users must be able to see a hold on their account for active bids
 * Users must be able to see when their offer is accepted or rejected based on time balance
  * Users must be able to see their time revenue based on interactions

***

> ### Use Case Diagrams

* Authentication Subsystem
  * ![image](https://user-images.githubusercontent.com/114673615/228065080-ab46052c-fe3a-4a16-9455-a0b1157013da.png)

* Profile Subsystem
  * ![image](https://user-images.githubusercontent.com/114673615/228067577-314d6d55-f814-4855-a105-17e08fa2d032.png)


* Posting Subsystem
  * ![image](https://user-images.githubusercontent.com/114673615/228065576-365363fa-c426-42a5-ba09-0a709ec6a32f.png)

* Feed Subsystem
  * ![image](https://user-images.githubusercontent.com/114673615/228067521-5d95f93a-3025-4a65-83f9-246b19df622a.png)


* Interactions Subsystem
  * ![image](https://user-images.githubusercontent.com/114673615/228067616-cf5f8c4f-0d29-44ec-abec-2e086b3ff90e.png)



* Time Subsystem
  * ![image](https://user-images.githubusercontent.com/114673615/228065516-6cf4f10f-4fad-4938-9fc7-b3f3f02f7b9f.png)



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
