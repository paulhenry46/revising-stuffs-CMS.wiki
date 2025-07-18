To add a Google login to your Laravel site, you’ll need to create OAUTH credentials in the [Google Developer Console](https://console.developers.google.com/).
1. Create a project
2. Go to ‘Credentials’ -> ‘Create Credentials’ -> ‘OAuth Client ID’.
3. Fill in all the required fields.
4. For ‘Application Type’, select: ‘Web Application’.
5. In the ‘Name’ field, provide a name for your application.
6. Leave ‘Authorized JavaScripts Origin’ empty.
7. In the list of ‘Authorized redirect URIs’, add: `https://your-domain.com/login/google/callback`

Authorized redirect URIs’ contain the URL of your application where Google redirects the user after logging in using Google. This URL is crucial because it ensures a secure connection between your application and Google’s authentication services. Without this correctly set URI, Google won’t know where to send the user after login, and the login process will fail. Remember the URI you enter here, we’ll need it later when we edit the .env file of our Laravel application.

8. Get ID of Client and put it on .env
9. Get Secret Client token and put it on .env
10. Put URI Callback on .env
11. Activate Google Auth in App with `GOOGLE_AUTH=true`
