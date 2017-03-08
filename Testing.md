##Testing methods and frameworks:
JUnit - unit tests
Robolectric (unit and intergration tests)
Espresso - UI tests
Mockito - create mock objects for unit tests.


I was playing with gradle and JUnit. Thankfully lot of things are set up in Android Studio, to help test. JUnit and Espresso are included as dependencies. There are 2 types of tests - one which is not android specific - test, and one which requires android specific functions - androidTest.
- test , which are unit tests written with JUnit - go here in this folder.
- androidTest, which are instrumentation tests written with Espresso or other - go here

###References:
- Start: https://developer.android.com/studio/test/index.html
- Tutorial: https://codelabs.developers.google.com/codelabs/android-testing/index.html?index=..%2F..%2Findex#0
- UI testing with Espresso: https://www.youtube.com/watch?v=W8LJjfkTKik&list=PLWz5rJ2EKKc-6HWg_jyP0U1zrVLHn65b2
- code snippet used: https://qathread.blogspot.com/2014/09/discovering-espresso-for-android-how-to.html
- okhttp mockwebserver: https://github.com/square/okhttp/tree/master/mockwebserver
- espresso testing: https://developer.android.com/training/testing/ui-testing/espresso-testing.html