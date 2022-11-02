## How to self-host the Firebase server
1. Go to the [Firebase Console](https://console.firebase.google.com/)
2. Create a new project
3. Go to the Firestore Database tab under "Build"
4. Click "Create Database"
5. Click on "Start in Production Mode"
6. Select the location of your Database. This should preferably be the location closest to you
7. After that, go to the "Project Overview"
8. Click on "Web"
9. Select a name for your project
10. Copy the firebaseConfig constant. For example:
```javascript
const firebaseConfig = {
  apiKey: "key",
  authDomain: "domain",
  projectId: "id",
  storageBucket: "bucket",
  messagingSenderId: "senderId",
  appId: "appId"
};
```
11. Replace the firebaseConfing in this repository with yours in the firebase.js file, located under [**/src/firebase.js**](https://github.com/PuckyEU/MyFavMovies/blob/master/src/firebase.js).

> :warning: Make sure that you leave **everything else untouched** including the **"export"** before the **firebaseConfing** const!