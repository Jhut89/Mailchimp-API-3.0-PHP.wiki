# Considerations

This library is meant to make life easier for those developing around the MailChimp API. If it's not doing that, then something is wrong. Please open an issue should you find any problems using this library. Understand though that as I write this I am the only current contributor to this codebase, and it is going to be a lot to upkeep. Thats where you smart people come in! ;) Please consider becoming a contributor by forking and making a pull request for any fixes or or new content you would like to see added.

## Code Standard

The intention for this library is to become compliant with the [PSR2](http://www.php-fig.org/psr/psr-2/) standard. While it is currently a long way off from this it is on the roadmap, and I will be making incremental changes towards this standard. Please make sure that all pull requests are as close as possible to being in line with this standard.

## Twitter Lead Generation Cards

You will notice this library does not have an endpoint for the 'Twitter Lead Generation Cards' Endpoint in the MailChimp API. That is because Twitter recently announced they would no longer support these, and it is my belief that soon that endpoint will no longer be available.