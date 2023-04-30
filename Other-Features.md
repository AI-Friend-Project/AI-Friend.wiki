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
We use Firebase authentication system by user's email authentication.
```kotlin
MyApplication.auth.createUserWithEmailAndPassword(email, password)
```
Insert email and password, do email authentication. Then user can do log-in.

If it `isSuccessful` to join-in, run 

>`SetAI()` to create AI chat room,

>`documentCreate(email)` to create user's document in `user` collection,

>and `notiCreate(email)` to create user's `notification` collection in `user`.

***

# Writing Board
## Tab2.kt
It shows the board list about user's interests by `tab2Recyclerview` from `Tab2Adapter`.
```kotlin
   ...binding.tab2Recyclerview.adapter = Tab2Adapter(requireContext(), itemList)
```
If user clicks recycler's item, go to `FavdetailActivity`, sending clicked board's name by intent.
```kotlin
class Tab2Adapter(val context: Context, val itemList: List<FavData>):
   ...holder.itemView.setOnClickListener{
            var intent = Intent(holder.itemView?.context, FavdetailActivity::class.java)
            intent.putExtra("favName", itemList[position].favName)
            ContextCompat.startActivity(holder.itemView.context,intent,null)
        }
```

## FavDeatailActivity.kt
It shows board's main screen with recent 4 posts and users who can enter that board -it means that have same interest-.

Save board's name to `favName` by intent.
```kotlin
val intent = Intent(this, BoardViewActivity::class.java)
        intent.putExtra("favName", favName)
        val intent2 = Intent(this, FriendViewActivity::class.java)
        intent2.putExtra("favName", favName)
```
And move activity when click `btnViewMore` or `btnFriendMore`.
```kotlin
binding.btnViewMore.setOnClickListener{
            startActivity(intent)
        }
        binding.btnFriendMore.setOnClickListener{
            startActivity(intent2)
        }
```
Run functions `getFavUsers()`, `joinFriendList(...)`, `exceptMyFriend(...)`, `makeUsersRecyclerView(...)` and `saveItemList(...)` to get users list who are not friend with this user.

And shows users list by `mainUserRecyclerView` from `UserAdapter`
```kotlin
binding.mainUsersRecyclerView.adapter = UserAdapter(this, itemList)
```
### UserAdapter.kt
if click `requestBtn`, run `request(email.toString())` to send and `favDetailActivity.getFavUsers()` to update users list.


## BoardViewActivity.kt

## BoardWritingActivity.kt