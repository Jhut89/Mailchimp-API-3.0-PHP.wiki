![](https://drive.google.com/file/d/1H3FJnFo4G4iw5EeP4EaIQmoHCeNTuaoI/view?usp=sharing)# Post Requests
When you want to send data to MailChimp, or make a new record of something in MailChimp you will want to send a `POST` request. This can be done through this library by calling the `post()` method on any instance of the `ApiResounce` class.

The post method takes in a single argument being the `JSON` serialize-able parameters you wish to send to MailChimp. Typically this is going to be an array of key-value pairs, but any serialize-able object will work. You can send whatever parameters you would like with a request but it should be note that some of MailChimps endpoints require specific parameters to be in a request in order for it to be successful. You should always be sure you are send all the required parameters for the resource you are posting. 

> You can always double check what parameters are required for each resource by viewing the MailChimp API docs: http://developer.mailchimp.com/documentation/mailchimp/reference/overview/

## Posting a new contact to MailChimp

As an example of how to post a resource using this library lets talk through adding a new contact to MailChimp. We can assume we have already correctly instantiated a `$mailchimp` instance so our next step is going to be to get the list_id for the list that we want to post to. 

> You can review how to make `GET` requests here: https://github.com/Jhut89/Mailchimp-API-3.0-PHP/wiki/Get-Requests

We can get the list_id of the list we want by using this libraries `get()` method like this: 
```php
$lists_response = $mailchimp->lists()->get()

// returns a lists collection
```

From the above call we can derive which list is the one we want and from there its id. Now that we have the list_id for the list that we want to post to we can start looking at usage of the `post()` method. The first thing we should do is to double check what resource we want to post to and if it has any required parameters. We can do this by looking at the docs for the resource that we are wanting to post to. In this case we want to post to the `/lists/{list_id}/members` endpoint, documented here: http://developer.mailchimp.com/documentation/mailchimp/reference/lists/members/#create-post_lists_list_id_members

We can see from the documentation that the endpoint that we are posting to has two required parameters being `email_address` and `status`:

<img src="https://lh3.googleusercontent.com/M1YuqyWOZ79PoE1_Xt3_lVY8qvoleyqdt6AvxP1cqH6YslBLNepacV5DOviXX5lc8rFI-SOmzyZKxGtsHNBb=w1272-h1330" /> 