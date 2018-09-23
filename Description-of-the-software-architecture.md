Programming Language:
As programming language was choosen Kotlin instead of Java. That is because Kotlin has some features that makes developing easier and faster than developing with Java for example the handling of Nullables. In addition Kotlin is meanwhile the official programming language for Android.

Android SDK:
For Android-Developing the Android-SDK is necessary. But what should be discussed is the minimum used version of the sdk. Newer versions offers more features but are not comatible with older Versions of Android. Lower API-Levels are more compatible but missing important features. So in this project is used the API-Level 21 as the minimum SDK-Version as good compromise between features and compatibility.

Android Jetpack:

_**Lifecycles**_
_Manage your activity and fragment lifecycles_

_**LiveData**_
_Notify views when underlying database changes_

_**Room**_
_Fluent SQLite database access_

_**ViewModel**_
_Manage UI-related data in a lifecycle-conscious way_

_mehr dazu: https://developer.android.com/jetpack/ die gesamte app ist am ehesten an den Jetpack Komponenten orientiert_

~~Layer Architecture:~~
![Different Layers in the App](https://raw.githubusercontent.com/fherborn/FearlessChange/master/Pictures/LayerDiagramm.png)
_Dieses Bild könnte zu den Architekturkomponenten_
_https://www.google.de/search?q=jetpack+android&rlz=1C1ASRM_enDE702DE702&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjZ_4WEt8vdAhVJCxoKHa4EC8EQ_AUIDCgD&biw=1920&bih=938#imgrc=aOO0aYrAIRd2XM:_

~~Describing architecture of each component:~~
* ~~Dashboard~~
* ~~Notes~~
* ~~CardDetail~~
* ~~Search~~
* ~~Settings~~

Used Patterns:
* ~~Viewmodel~~
* _Delegation Pattern (bei PatternCards)_
* _Singleton Pattern (nach Java Stil nicht nach Kotlin Stil in AppDatabase)_
* _Adapter Pattern (bei so ziemlich allen Views)_

_Auch verwendet aber kein Pattern:_
_Kotlin extensions (in AndroidExtensions)_

Database:
The data is saved in an Android-SQLite-Database. But there is an additional Layer above the database that we used. That is the "Room Persistence Library" which makes it easier to work with the database. More information about that library can be found here: `https://developer.android.com/topic/libraries/architecture/room`

The data is organised in an classical SQL-Scheme which is documented in the following Entity-Relationship-Model:
![Entity-Relationship-Model](https://raw.githubusercontent.com/fherborn/FearlessChange/master/Pictures/ER-Model.png)