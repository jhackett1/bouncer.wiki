## Requesting a token

Make a POST request to the `/auth` route, passing a key `user` in the body of the request.

It must be in a form that body-parser supports (urlencoded or json, NOT formdata)

Bouncer will then check the database's collection of attendees for a matching email:

* If it finds one, it will send a magic link to the email.
* If it doesn't, the user will get an 'unauthorised' response

## Accepting a token

The next time the user makes a request to the bouncer API, it will confirm their token is valid.