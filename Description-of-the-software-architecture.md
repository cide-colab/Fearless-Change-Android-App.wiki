**Programming Language:**
As programming language was choosen Kotlin instead of Java. That is because Kotlin has some features that makes developing easier and faster than developing with Java for example the handling of Nullables. In addition Kotlin is meanwhile the official programming language for Android.

**Android SDK:**
For Android-Developing the Android-SDK is necessary. But what should be discussed is the minimum used version of the sdk. Newer versions offers more features but are not comatible with older Versions of Android. Lower API-Levels are more compatible but missing important features. So in this project is used the API-Level 21 as the minimum SDK-Version as good compromise between features and compatibility.

**Android Jetpack:** Android Jetpack "is a collection of Android software components to make it easier for you to develop great Android apps. These components help you follow best practices, free you from writing boilerplate code, and simplify complex tasks, so you can focus on the code you care about." (https://developer.android.com/jetpack/) Because of this reasons, Jetpack is used in the app. But not every Jetpack component is used, only the following:
* _Lifecycles:_ This component manages the lifecycles of activities and fragments in the app. For example when navigating from the dashboard activity to the search acitivity, the lifecycle-status of both activities changes. The Lifecycles-Component helps to react to this changes and handle them.
* _LiveData:_ LiveData is an observable to inform the activities and fragments about changes on the data in the database. But it is more then a classic observable. It works together with the Lifecylcles-Component and throws only, when the lifecycle is in active state. So it is not necessary to manually check if data is updated every time. For example when a pattern is markes as favorite in one activity, the other activity also knows this, when navigating back without a manual update.

* _ViewModel:_ This component stores UI-Data and works also together with the lifecycle component. It helps to hold data when the component state changes or the configuration changes. For example when the user rotates the screen, the ViewModel holds the data and the developer have not to fetch the data again from database. This makes development easier and faster and increases the performance of the application, as well.

* _Room:_ See in section "database".

**Layers of the architecture:** The application has different layers, that are similar in the whole app. The following image shows the general relationships beteween them. On top of all there are the layouts which are filled with data from fragments or activities. Activities can also inject other fragments. Both, activities and fragments, receive their data from the ViewModel, where all UI-related data is stored. The ViewModels get their data from the different repositories. Actual the repositories just chains the functions of the DAOs to the ViewModels. But they make it easier when for example a backend is connected to the app because here is the process of retreiving data capsuled. The repositories decide from where the data will be fetched, not the ViewModel itself. At this moment there are only the DAOs which accessing the local SQLite-database.
**_TO DISCUSS: Fragment/Activity injects the Layouts. But is it in the Layer in top or in bottom of the fragment/activity?_**

![Different Layers in the App](https://raw.githubusercontent.com/fherborn/FearlessChange/master/Pictures/LayerDiagramm.png)

In following image is it shown for the Dashboard as an example. Helper classes like adapters or initializers are not shown because they would make the image more complex and are not mandatory for understanding the basic architecture.

![Layer Example for the Dashboard](https://raw.githubusercontent.com/fherborn/FearlessChange/master/Pictures/DashboardDiagram.png)

**Used Patterns:**
* _Delegation Pattern (bei PatternCards)_
* _Singleton Pattern (nach Java Stil nicht nach Kotlin Stil in AppDatabase)_
* _Adapter Pattern (bei so ziemlich allen Views)_

_Auch verwendet aber kein Pattern:_
_Kotlin extensions (in AndroidExtensions)_

**Database:**
The data is saved in an Android-SQLite-Database. But there is an additional Layer above the database that we used. That is the "Room Persistence Library" which makes it easier to work with the database. More information about that library can be found here: `https://developer.android.com/topic/libraries/architecture/room`

The data is organised in an classical SQL-Scheme which is documented in the following Entity-Relationship-Model:
![Entity-Relationship-Model](https://raw.githubusercontent.com/fherborn/FearlessChange/master/Pictures/ER-Model.png)