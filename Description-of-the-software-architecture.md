Programming Language:
* Kotlin

Used Frameworks:
* Android SDK, API-Level 27

_minSdkVersion 21 <-- Die min SDK ist die wichtige nicht die target sdk_

_targetSdkVersion 27_

_**Architekturkomponenten**_

* ~~Room~~

_**Lifecycles**_
_Manage your activity and fragment lifecycles_

_**LiveData**_
_Notify views when underlying database changes_

_**Room**_
_Fluent SQLite database access_

_**ViewModel**_
_Manage UI-related data in a lifecycle-conscious way_

_mehr dazu: https://developer.android.com/jetpack/ die gesamte app ist am ehesten an den Jetpack Komponenten orientiert_

Layer Architecture:

_https://www.google.de/search?q=jetpack+android&rlz=1C1ASRM_enDE702DE702&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjZ_4WEt8vdAhVJCxoKHa4EC8EQ_AUIDCgD&biw=1920&bih=938#imgrc=aOO0aYrAIRd2XM:_

* Insert Picture of different used Layers in general ("Big picture") Views -> Fragments -> Activites -> ViewModel -> Repository -> Dao -> Database

Describing architecture of each component:
* Dashboard
* Notes
* CardDetail
* Search
* Settings

Used Patterns:
* Viewmodel

Database Description:
* Insert ER-Model