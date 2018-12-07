This webservice follows a 2 legged OAuth Authentication protocol, or, also known as Consumer key Authentication. More details about it can be found [here](http://drupal.org/node/1827698)

For testing the webservices with its OAuth parameters and to understand how to create the URL with the signing for OAuth 1.0 you can use this PHP client. You will have to use svn to checkout the "whole package" from here: [http://code.google.com/p/oauth/source/checkout](http://code.google.com/p/oauth/source/checkout). The [PHP client](PHP client) can be run from your local machine if it has the PHP interpreter installed, XAMPP is one very good way. Use any good opensource libraries available for your client platforms to generate OAuth 1.0 compatible requests. Postman is a good choice too.

OAuth 1:

`Key: eT6paAVe9CPkzjwZQBtqrAv8bXqDWce9`

`Secret: tiNiZ3Pdc7tEHE8cnU2Zg7yfKcxiTAXK`

The request must be part of URL. Here is an example from Postman client for listing page:

Request:
![](https://github.com/gumdal/IndianSnakes-iOS/raw/master/Wiki%20Resources/request.png)

Response:
![](https://github.com/gumdal/IndianSnakes-iOS/raw/master/Wiki%20Resources/response.png)
