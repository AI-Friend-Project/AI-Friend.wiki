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
> If `isSuccessful` and `check.Auth()`, it success log-in.

> If `isSuccessful` and fail to `check.Auth()`, user didn't do email authentication.

> If fail task, user didn't join-in or insert incorrect email or password.

## JoinActivity.kt