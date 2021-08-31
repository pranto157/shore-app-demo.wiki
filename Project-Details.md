Welcome to the shore-app-demo wiki!

## This Project Goal - 
* service to manage alerts for products prices on Ebay.com, the service will allow a user to create an alert so he can receive updates about specific products search phrases delivered to his email address.
* Let users know the product insights according to search results.

## Data Model

![Data Model](https://github.com/pranto157/Pink/blob/master/ShoreApp.png)
1. User ---> Subscription  [ One to Many ]
2. Subscription <----> Products [Many to Many]
3. Here is the [Model](https://github.com/pranto157/shore-app-demo/tree/main/shore_app/models) in codebase. 

## Overview

![Overview](https://github.com/pranto157/Pink/blob/master/dfd.png)

### Summary:
 - The entire app has been built by using Flask Microframework. It provides simplicity, flexibility and fine-grained control. It is opinionated (it lets you decide how you want to implement things). And React has used for frontend.
 -   How its work - 
    - A user can have multiple subscription according to interval 
    - First worker will pull out all the subscription phrases and then it will query Ebay to get product items and eventually it will store all the items in the product table by following many to many relationships with the subscription item. It’s a continuing job. 
    - The second worker will check first when the last time the app has sent an alert for each subscription, if it expired [according to interval](https://github.com/pranto157/shore-app-demo/blob/main/shore_app/models/subscription.py#L33-L38), then it will move forward to get product insight data. 
    - As we need to calculate some insights such as, min price, decreased product price or unchange product thats why we need to keep all the ebay results on our side. And based on stored data we are calculating the [insights](https://github.com/pranto157/shore-app-demo/blob/86467396543e362e44f19e624b996f42f599934e/shore_app/models/product.py#L87-L100). 
    - After collecting all the information the system is ready to send an alert. 
    - Try to write few tests, the sent email alert interval check with different combination can be found [here](https://github.com/pranto157/shore-app-demo/blob/main/tests/test_email_alert.py)

## Note:

* We are communicating with the network bound task and also doing CPU bound tasks. 
if a network bound task is added to the queue, this worker might consume it. And if at the same moment another CPU bound task is queued, then the worker would be blocked on a network task and hence wouldn't be able to process the task which it was supposed to process. That's why I would like to have a separate queue in the system. 

* Calling ebay API then stores all the product information in the database then checks for alert, prepares the insights data and lastly sent for an alert is too much for a single rotation. So I’ve decided to separate them. 

* But having two separate tasks can have a race condition between them if both task scheduling at the same time. To avoid them we can implement a task locking system. 

* The ReactApp frontend needs a lot of improvement. I usually have never worked before, so most of the things I try to search and learn from google. And found this [link](http://allynh.com/blog/adding-a-react-frontend-to-your-flask-project/) which helped me to build a single page app with Flask.

## Structure

```
├── shore_app
│   ├── api
│   │   ├── ebay.py
│   │   ├── __init__.py
│   │   ├── subscription.py
│   │   ├── users.py
│   │   └── views.py
│   ├── models
│   │   ├── __init__.py
│   │   ├── product.py
│   │   ├── subscription.py
│   │   └── user.py
│   ├── static
│   │   ├── scripts
│   │   │   ├── components
│   │   │   │   ├── AddSubscription.js
│   │   │   │   ├── AddUser.js
│   │   │   │   ├── Api.js
│   │   │   │   ├── EditSubscription.js
│   │   │   │   ├── EditUser.js
│   │   │   │   ├── Header.js
│   │   │   │   ├── SubscriptionForm.js
│   │   │   │   ├── SubscriptionList.js
│   │   │   │   ├── UserDropDown.js
│   │   │   │   ├── UserForm.js
│   │   │   │   └── UserList.js
│   │   │   ├── router
│   │   │   │   └── AppRouter.js
│   │   │   └── index.js
│   │   ├── package.json
│   │   ├── package-lock.json
│   │   └── webpack.config.js
│   ├── templates
│   │   ├── base.html
│   │   └── email.html
│   ├── app.py
│   ├── config.py
│   ├── extensions.py
│   ├── __init__.py
│   ├── tasks.py
│   └── utils.py
├── sql
│   └── init.sql
├── tests
│   ├── data
│   │   └── ebay_response.json
│   ├── base.py
│   ├── __init__.py
│   ├── test_ebay.py
│   ├── test_email_alert.py
│   ├── test_sub_res.py
│   └── test_user_res.py
├── create_database.py
├── docker-compose.yaml
├── Dockerfile
├── README.md
├── requirements.txt
├── runner.sh
└── setup.py
```

## Demo

![](https://github.com/pranto157/Pink/blob/master/shore-email1.png)

And ..

![](https://github.com/pranto157/Pink/blob/master/e1.png)

And more ..

![](https://github.com/pranto157/Pink/blob/master/e2.png)





