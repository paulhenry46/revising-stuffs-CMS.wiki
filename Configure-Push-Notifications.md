### Configure a project in Firebase
1. Go to https://console.firebase.google.com and "Add a project".
2. Go to the settings of your project.
3. Add a new application
4. Get Your web app's Firebase configuration
5. Go to `Service Account` Tab
6. Generate a new private key
7. Save the file resulting file
8. Go to `Cloud Messaging` Tab
9. Generate Key pairs in Web Push Certificate
### Configure the app
10. Rename the file of the step 7. in `fcm.json` and move it at the root of the app.
11. Edit `/resources/views/posts/news.blade.php`
11.A Edit the `firebaseConfig` with datas of step 4.
11.B Edit vapidKey with the public key generated in step 9