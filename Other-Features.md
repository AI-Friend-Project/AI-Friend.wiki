# Join-in & Log-in

## MainActivity.kt
When running the app, check the user's login status and show the appropriate screen.
> If user is not logged in, start `LoginActivity`.

> If user is logged in, run `main()`

## LoginActivity.kt
Type user's email and password.
Check that it matches the stored in firestore.
```kotlin
MyApplication.auth.signInWithEmailAndPassword(email, password)
```

## JoinActivity.kt