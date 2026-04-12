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
10. Rename the file of the step 7. in `FCM.json` and move it at the root of the app.
11. Edit `.env` with the data from firebase
```
FirebasePush=true
FCM_PUSH=true

FCM_apiKey=AIzaSyBt_s-lhb1au1###
FCM_authDomain=your-app-name-random.firebaseapp.com
FCM_projectId=your-app-name-random
FCM_storageBucket=your-app-name-random.firebasestorage.app
FCM_messagingSenderId=102326###
FCM_appId=1:102326###:web:0f2e9#######

FCM_VAPID_PUBLIC_KEY=BKEVAAUI-XWPPHqwX0cC2j-lz##########
FCM_SERVICE_ACCOUNT_PATH=/path/FCM.json
```
To receive notifications on smartphone, users must install it as a PWA.