> > > **Software Requirements Specification for**\
> > > Food Delivery System\
> > > **Prepared by** \
> > > 1.Samiha Samsi(1610652042)\
> > > 2.Anika Tahasin Opsora(1620197042)\
> > > 3.Mrittika Sarker(1631473042)\
> > > **North South University, Bangladesh**\
> > > Software Engineering\
> > > Software Requirements Specification\
> > > **Submitted To**\
> > >**Md.Mushfique Anwar**\
> > > 25.07.2020


**Contents**\
**Revision History 1**\
**1 Introduction 2**\
1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2\
1.2 Intended Audience . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2\
1.3 Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3\
1.4 Product Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3\
**2 Overall Description 4**\
2.1 User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4\
2.2 User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4\
2.3 Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5\
2.4 Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5\
2.5 Assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5\
**3 Requirements 6**\
3.1 Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6\
3.2 Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8\
**Appendices 10**\
**A Glossary 11**




# Chapter 1
## Introduction
  ### 1.1 Purpose: 
 In this time of the pandemic, the online food ordering system plays an important role to keep the restaurant business alive. With the improvement of technology,online food ordering systems are becoming a popular topic. That’s because they are serving the ever-increasing demand for convincing. Therefore, we are interested in making a food ordering system on the android platform. The objective of this project is to allow the customers to find out any kind of food from any restaurant. It will keep all the records of the customers such as their name,phone number, email, home address and the payment history. Also, the main purpose of this project is to develop a food ordering system that not only has a good visual representation of the menu but also which allows the restaurant owners to keep track of their orders and how much profit they are getting by the individual orders.

  ### 1.2 Intended Audience:
Any (food organization) can record their customer’s information through this project. Here the intended audiences are our customers. In the manual system, we have to inscribe customer's information by hand, which is time-consuming and quite a bit difficult to manage. However, with the busy life of any kind of customer, this system gives them a way to order their food from wherever they are. This project is the best way to manage and maintain all the information about the customers and also the restaurants.

  ### 1.3 Intended Use:
Without any management system, it is difficult for any restaurant to keep track of all the customers’ information including phone number, home address etc.
  * In this project, customers can see different menus of different restaurants food.
  * They will have the option to select their desired quantity of the food and after selecting the amount they can add it to the cart function.
  * In the cart page the customers will see their order information and confirmation option.
  * After confirming the order the customers can see the current position of their delivery by GPS tracking.

  ### 1.4 Product Scope:
This project delivers an important tool for the modern world which ensures customer privacy and makes the food ordering system effortless and fast. An
online ordering system for restaurants helps enhance the customer-restaurant relationship by providing end to end Customer Relationship Management (CRM) system. It provides a complete sales dashboard with information about new/active/canceled orders, lifetime sales details, etc.

# Chapter 2
## Overall Description
### 2.1 User Classes and Characteristics:
 **Physical actors:**\
**Primary User(Customer)**-Here customer is the primary user.Customer can use this application in order to order food through online and they will have a bill record with the date and time of the order. \
        **Secondary user(Admin)**– The Admin will keep track of all the information. Admin also will provide license copies to the restaurants owners. In short admin will maintain the app and keep the app working smoothly by following the code of conducts.\
       **Owner of the restaurants**- It can be a primary user or a secondary user. Owner of restaurant can be a primary actor as the admin of the system can access all the information of the the owner of the restaurants. And secondary user because owner of the restaurant can update the food items and price and they can also record the customer’s order list.\
**System actors:**\
 **Server and Database**– The Server will help connect with the database and the database will store data.

  ### 2.2 User Needs

   * All the customers need to have a phone number, name and password for the registration.
   * Customer can see the restaurant’s name with their food menu that is available or not.
   * Customer can see the order progress within the time.
   * They can also see the food offers of the restaurant.
   * Customer will get a confirmation notification of the order to their phone number.
   * Customer can also give a review of the food.

 ###  2.3 Operating Environment
Operating environment for the food delivery system is as listed below-
* Operating System: Android
* Database: Fire-base
* IDE: Android Studio
* Space: Minimum of 500MB
* Ram: Minimum 4GB
 
### 2.4 Constraints
We have hardware and Software requirements for the software. We need android studio to develop this android app. AI and Database may be needed for the application. If RAM is less than 4GB then it takes a lot of time run our application. App security will be maintained by the developers.

### 2.5 Assumptions
* Users will be Bangladeshi inhabitant.
* Users will have basic understanding in English.
* Users will carry devices that are compatible with software.
* Users will have fair connection of internet.

# Chapter 3
## Requirements
### 3.1 Functional Requirements

We have two types of users
* Customers
* Restaurant owners

**1. Function:** Registration\
    **Actor:** Customer,Restaurant owner\
As a user\
First I have to register to the site. Then I can see the menu page and order food from the system as a customer.\
If I am a restaurant owner then i have to register in order to conduct my business.\
**Confirmation/Acceptance:**
   * User have to put their phone number, name and password for registration.
   * During the process of registration a customer will receive an OTP on his/her phone. This verifies whether the number is correct or not.
   * In case of restaurant owners they have to provide TIN number to get business license provided by the admins.
   * If the phone number is not accurate then an alert box will pop up.
   * If the TIN number is invalid an alert box will pop up.
   * After their registration if they try to register again with the same phone number then an alert box will pop up and it will notified that “already registered”.
   * If the registration have done perfectly then user can see the main page of the application with a notification that “successfully registered”.

**2. Function:** Search food\
**Actor:** Customer\
As a user\
I want to search for food.So that, it will be faster and easier for me to get what i want.\
**Confirmation/Acceptance:**
   * User have to put the name of the food or the category to the search function.
   * If the food item is not available it will show “Unavailable” otherwise user can order their food.
   * There will be alternatives for the search food item if the food is not available. Example: If customer search Biriyani there will be more items related to biriyani like morog polao or ilish polao.
   * There will be ingredients choosing option like ( Coffee: With sugar or Without sugar) .

**3. Function:** Order Food\
**Actor:** Customer\
As a user\
I want to order food. So that,I don’t have to go anywhere, I can eat it from my own.\
**Confirmation/Acceptance:**
   * User have to select the food item what they want and they can also seethe price of the food with image.
   * If they want to order many food items there will also be add to cart function through which user can order easily by adding them to the cart.
   * User can also increase the quantity of the food with updated price.
   * There will be discount for the regular customers(those who bought an item 10 times).
   *The customers will receive points if he/she buys more than 1000 taka. At some point the addition of all the bonuses will bring out discounts to the customer.

**4. Function:** Update and delete\
**Actor:** Restaurant owner\
As a user\
I want to update or delete the items of the food.So that, the customers can see the new items to the food list.\
**Confirmation/Acceptance:**
   * User have to capture the image and upload it into the application system, then it will show "updated".
   * User have to select item which they want to delete,after deleted the item it will show "deleted".
   * When the user update or delete any item it will also update the database.
   * Owner can also archive some items for future use depends on the food demand without deleting that them.
  
**5. Function:** Rating\
**Actor:** Customer\
As a user\
I want to rate the foods that I have ordered as well as the restaurants that i have ordered foods from. So that, I can let other people know about the actual quality of the restaurants and foods they serve.\
**Confirmation/Acceptance:**
   * Customers can give feedback about the restaurants based on the services the restaurants provide.
   * Customers can give feedback by rating as well as they can add comments if they want to.
   * Customers can also rate and leave comments on the foods severally. 
   * Restaurant owners do not have permission to delete the comments or change the ratings.
   

**6. Function:** Payment\
**Actor:** Customer\
As a user\
I have to pay the bills for the foods and services I receive from the restaurants.\
**Confirmation/Acceptance:**
   * Customers can pay for the foods online or they can pay upon delivery with cash.
   * In case of offline payment, the customer must pay to the delivery person with cash.
   * If the credit card that the customer uses to pay bills does not have sufficient balance then the customer can pay the rest of the bills upon delivery with cash. 

**USE CASE DETAILS**\
**1.Title:** Registration\
**Actor:** Customer\
 **Scenario:**
1. User have to put their phone number, name and password for registration.
2. User will get confirmation message after registration on their phone number.
3. If the phone number is not accurate then an alert box will pop up.
4. Unregistered Users can’t go for ordering.
5. After their registration if they try to register again with the same phone number then an alert box will pop up.
6. If the registration have done perfectly then user can see the main page of the application.
        
**Exception:**
1. No database connection.
2. Required page not found.
3. Invalid phone number

**Precondition:**
1. User has to download the app.

**Post Condition:** 
1. Successful: Customer successfully registered.
2. Unsuccessful: a) Stay in same page don't create any failure message or correction message.\
                            b) Staying the same page if possible



**2.Title:** Search food \
**Actor:** Customer  
**Scenario:**
1. User have to put the name of the food or the category to the search function.
2. If the food item is not available it will show “Unavailable” otherwise user can order their food.
3. User can see the related food item if the search food item is not available. Example: Search for Biriyani (Unavailable), So related food ilish polao, bhuna khichuri will show.

**Exception:**
1. No database connection.
2. Item not found.
3. Stay in the same page if possible.


**Precondition:**
1. Customer have to select the food item.

**Post Condition:**
1. Successful: a) Searched food item have been found successfully.
2. Unsuccessful: a) Buffering for slow connection.\
                           b) Stay in the same page showing error message.

**3.Tittle:** Add to cart\
**Actor:** Customer\
**Scenario:** 
1. User have to select the food item what they want and they can also see the price of the food with image.
2. If they want to order many food items there will also be add to cart function through which user can order easily by adding them to the cart.
3. User can also increase the quantity of the food with updated price.

**Exception:**
1. No item have been selected.

**Precondition:**
1. Customer have to add food to the cart.

**Post Condition:**
1. successful: a)Item successfully added to cart.
 b)No item added to cart.
3. Stay in same page showing error message.

**4.Tittle:** Update and delete\
**Actor:** Restaurant owner 

**Scenario:** 
1. Admin can update or delete the image of the food from the system. 

**Exception:**
1. Page not found.
2. No database connection.
3. Stay in the same page if possible.

**Precondition:**
1. Admin must be accessed the URL of update or delete food item from the application.
                
**Post Condition:**
1. Successful:a)Item updated.\
b)Item deleted.
2. Stay in same page showing error message.


**5.Title:** Rating\
**Actor:** Customer\
 **Scenario:**
1. Gives feedback about restaurant services and food qualities by rating from 1 star (poor performance) to 4 stars (excellent performance).
2. Adds comments and suggestions as part of feedback if they want to.
3. Once feedback is submitted, it cannot be changed by anyone except the customer him/herself.
        
**Exception:**
1. No database connection.
2. Required page not found.

**Precondition:**
1. Customer has to order food.
2. No hateful comments are allowed.

**Post Condition:** 
1. Feedback submitted successfully.
2. Buffering for the slow connection.
3. Stay on the same page, if possible.



**6.Title:** Payment\
**Actor:** Customer\
 **Scenario:**
1. Checkouts selected food items.
2. Reviews order details.
3. Confirms delivery place.
4. Confirms order.
        
**Exception:**
1. No database connection.
2. Required page not found.
3. Address too short.

**Precondition:**
1. In case of online payment, provides card information.
1. No order will be placed under 50 taka.

**Post Condition:**
1. Successful:   \* Payment is made successfully.\
                 * Redirects to receipt. 

2. Unsuccessful: 
a) Invalid card information. 
                            
b) Stay on the same page do not create any failure message or correction message.
                           
c) Staying the same page if possible


### 3.2 Non Functional Requirements
Apart from the various functional requirements, the software requires some non functional requirements too. Such as-\
**Sign-Up Issues:**
  * The user name must contain at least four characters.
  * Same goes for the password.
  * These fields cannot be left empty.

**Performance Requirements:**
  * The app is expected to run smoothly on Android Kitkat and above versions of Android.
  * The product needs to be fast while generating results from the search section.

**Quality:**
  * Image processing needs to be as efficient and smooth as possible.
  * Overall responding will be swift as well and will not get hanged if heavy traffic of order is placed.

**Security:**
  * The system shall use secure sockets in all transactions that include any confidential customer information.
  * The system shall not leak any information regarding customers.
  * The system shall not try to use other apps from customers’ mobile to gather information about customers.

**Safety:**
  * Stored data of system shall not be damaged or lost.
  * Data will be kept private.\
Appendices

Appendix A
Glossary