# Reuse Statements and Licenses

## Dependencies  

### Firebase SDK   
The Firebase SDK is licensed under the Apache License 2.0 license   
No changes were made   
[LICENSE](https://github.com/firebase/firebase-android-sdk/blob/master/LICENSE)  

### GSON  
GSON is licensed under the Apache License 2.0 license   
No changes were made   
[LICENSE](https://github.com/google/gson/blob/master/LICENSE)  

### AndroidX     
AndroidX is Apache the Apache License 2.0 license   
No changes were made     
[LICENSE](https://android.googlesource.com/platform/frameworks/support/+/androidx-master-dev/LICENSE.txt)     

### Algolia Client Android
Algolia Client Android SDK is licensed under the MIT license    
No changes were made     
[LICENSE](https://github.com/algolia/algoliasearch-client-android/blob/master/LICENSE)   

### Android Retrofuture   
No changes were made    
Android Retrofuture is licensed under the GNU General Public License, version 2, with the Classpath Exception  
[LICENSE](https://github.com/retrostreams/android-retrofuture/blob/master/GPL_ClasspathException)   
[SOURCE](https://github.com/retrostreams/android-retrofuture)   

### JUnit    
No changes were made    
JUnit is licences under Eclipse Public License 1.0    
[LICENSE](https://github.com/junit-team/junit4/blob/master/LICENSE-junit.txt)   
[SOURCE](https://github.com/junit-team/junit4)

### RecyclerView
No changes were made    
RecyclerView is licensed under the Apache License 2.0 license    
[LICENSE](https://github.com/googlesamples/android-RecyclerView/blob/master/LICENSE)    
[SOURCE](https://github.com/googlesamples/android-RecyclerView) 

### ZXing
No changes were made    
ZXing is licensed under the Apache License, Version 2.0    
[LICENSE](https://github.com/dm77/barcodescanner/blob/master/LICENSE)    
[SOURCE](https://github.com/dm77/barcodescanner)    

### Google Books API
No changes were made       
Google Books API is licensed under the Apache License, Version 2.0
[LICENSE](https://www.apache.org/licenses/LICENSE-2.0)          
[SOURCE](https://developers.google.com/books/docs/v1/reference/bookshelves)       

## Included in source

### Search index listener    
Located at Alexandria/functions/search/index.js    
Based on [this](https://www.algolia.com/doc/guides/sending-and-managing-data/send-and-update-your-data/tutorials/firebase-algolia/#ongoing-live-sync-to-algolia)    
Algolia Search Client Javascript SDK and documentation is licensed under the MIT license    
[LICENSE](https://github.com/algolia/algoliasearch-client-javascript/blob/develop/LICENSE.txt)

### Notification firebase function    
Located at Alexandria/functions/notifications/functions/index.js    
Based on [this](https://github.com/firebase/functions-samples/blob/master/fcm-notifications/functions/index.js)    
Firebase Function Samples is licensed under the Apache License 2.0 license     
[LICENSE](https://github.com/firebase/functions-samples/blob/Node-8/LICENSE)  

### Notification service    
Located at Alexandria\app\src\main\java\ca\ualberta\CMPUT3012019T02\alexandria\service\NotificationService.java   
Based on [this](https://stackoverflow.com/questions/16045722/notification-not-showing) and [this](https://github.com/firebase/quickstart-android/blob/d307afe958a672bebdf3394c10017cc671c027e2/messaging/app/src/main/java/com/google/firebase/quickstart/fcm/java/MyFirebaseMessagingService.java)          
Stackoverflow code samples are licensed under the MIT License.   
[LICENSE](https://opensource.org/licenses/MIT)      
Firebase quickstart android is licensed under the Apache License 2.0 license    
[LICENSE](https://github.com/firebase/quickstart-android/blob/d307afe958a672bebdf3394c10017cc671c027e2/LICENSE)   

### Tab Fragments
Located at java/ca.ualberta.CMPUT3012019t02.alexandria/fragment/exchange/ExchangeFragment.java    
and java/ca.ualberta.CMPUT3012019t02.alexandria/fragment/exchange/LibraryFragment.java    
Based on [this](https://youtu.be/bNpWGI_hGGg)    

### Bottom Navigation Drawer
Located at java/ca.ualberta.CMPUT3012019t02.alexandria/activity/MainActivity.java       
Based on [this](https://www.youtube.com/watch?v=jpaHMcQDaDg)    

### RecyclerViewAdapter
Located at java/ca.ualberta.CMPUT3012019t02.alexandria/adapter/BookRecyclerViewAdapter       
Based on [this](https://youtu.be/T_QfRU-A3s4)    

### RecyclerView Ellipses Object    
Located in java/ca.ualberta.CMPUT3012019t02.alexandria/model/holder/UserViewHolder       
Based on [this](https://stackoverflow.com/questions/30284067/handle-button-click-inside-a-row-in-recyclerview)     

### Downloading / Uploading / Deleting Data to and from Firebase Storage
Located at Alexandria/app/src/main/java/ca/ualberta/CMPUT3012019T02/alexandria/controller/ImageController.java  
Based on  
[https://firebase.google.com/docs/storage/android/download-files#download_to_a_local_file](https://firebase.google.com/docs/storage/android/download-files#download_to_a_local_file)  
[https://firebase.google.com/docs/storage/android/upload-files#upload_from_data_in_memory](https://firebase.google.com/docs/storage/android/upload-files#upload_from_data_in_memory)  
[https://firebase.google.com/docs/storage/android/delete-files#delete_a_file](https://firebase.google.com/docs/storage/android/delete-files#delete_a_file)  
The code samples are licensed under the Apache 2.0 License    
[LICENSE](https://www.apache.org/licenses/LICENSE-2.0)   

### Handler Refreshing Lists in RecyclerViewAdapters   
Located at java/ca.ualberta.CMPUT3012019t02.alexandria/fragment/MessageFragment.java   
other instances of the use of this Handler also extend from this source   
based on    
[https://stackoverflow.com/questions/37404521/how-to-make-listview-to-refresh-after-every-5-sec-when-data-come-from-a-server](https://stackoverflow.com/questions/37404521/how-to-make-listview-to-refresh-after-every-5-sec-when-data-come-from-a-server)    
The code sample is licensed under the MIT License.   
[LICENSE](https://opensource.org/licenses/MIT)   

### Get Bitmap from URI
Located in alexandria\activity\EditMyProfileActivity.java and alexandria\activity\myBook\EditBookActivity.java Based on: https://stackoverflow.com/questions/13023788/how-to-load-an-image-in-image-view-from-gallery   
The code sample is licensed under the MIT License.   
[LICENSE](https://opensource.org/licenses/MIT) 

### Request permissions for camera
Located [here](https://github.com/cmput301w19t02/Alexandria/blob/f2bacdec0636189599e574ab0afd94739148b804/app/src/main/java/ca/ualberta/CMPUT3012019T02/alexandria/activity/ISBNLookup.java)     
Based on: [this](https://stackoverflow.com/questions/35484767/activitycompat-requestpermissions-not-showing-dialog-box)     
The code sample is licensed under the MIT License.     
[LICENSE](https://opensource.org/licenses/MIT)     

### Location Activity
Located in alexandria\activity\LocationActivity     
Modified version of https://github.com/googlemaps/android-samples/blob/master/tutorials/CurrentPlaceDetailsOnMap/app/src/main/java/com/example/currentplacedetailsonmap/MapsActivityCurrentPlace.java      
The code sample is licensed under the Apache 2.0 license.     
[LICENSE](https://www.apache.org/licenses/LICENSE-2.0)