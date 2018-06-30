# To-Do

## 1
__Refactor some functionality out of `mailchimp`.__

There is a lot of functionality in the `mailchimp` class that is inherited by its extensions that it might make since to move into a trait. One thought is to abstract functionality surrounding the concept of an "endpoint".

Deliverable: A trait used by classes that wrap the concept of an endpoint.

## 2 
__What tests do we care about?__

Its a short question but it has large implications on how the project can grow. Let make a list of what in this project is testable.

Deliverable: A list of testable items in the project.

## 3 
__Update library with new endpoints and functionality.__

This library is only up to date with the **2/23/2017** entry of the mailchimp API [changelog](http://developer.mailchimp.com/documentation/mailchimp/guides/changelog/). The library needs updating for all functionality added after that entry.
