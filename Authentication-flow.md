![Intended user journey for authentication and onboarding](https://trello-attachments.s3.amazonaws.com/5ba7ce1a59976273f6e656a9/5bc1c2302eb45d49ec3c2df0/1f11559acf3a60901cd2ef6daf8897a5/Screen_Shot_2018-10-13_at_23.40.21.png)

## Requesting a token

Make a POST request to the `/auth` route, passing a key `user` in the body of the request.

It must be in a form that body-parser supports (urlencoded or json, NOT formdata)

Bouncer will then check the database's collection of attendees for a matching email:

* If it finds one, it will send a magic link to the email.
* If it doesn't, the user will get an 'unauthorised' response

## Accepting a token

The next time the user makes a request to the bouncer API, it will confirm their token is valid.