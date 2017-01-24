#To-Do

##Better Implementation of jsondecode()
~~Find a better way to use `jsondecode()` in the curl functions in `mailchimpRoot.php`. Current setup poses problems if anything other than valid JSON is returned as `jsondecode()` will return `null`.~~

~~coming 2.0.01~~

##Refactor Verbs
~~Current design has parent::POST($some_input) then child::POST($some_input, $some_other_input). PHP does not like this and gives a warning. Like:~~

~~`Backtrace from warning 'Declaration of Lists_Members::POST() should be compatible with Lists::POST($name, $reminder, $emailtype, $company, $address_street, $address_street2, $address_city, $address_state, $address_zip, $country, $from_name, $from_email, $subject, $language, $optional_parameters = Array)' at \mailchimp-api-3-0-php\lists\members\listsMembersRoot.php 129:`~~

~~I am considering refactoring all verbs to be contained in the `MailChimp` class and use instances of each child as definitions for what inputs are appropriate. More to come on this.~~

##Add Verify_SSL feature
~~coming v2.0.01~~

##Add debug feature
~~coming v2.0.01~~

