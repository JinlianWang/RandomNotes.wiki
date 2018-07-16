## Android Mobile Push Notification 

### Device Registration

* Create a service that extends FirebaseInstanceIdService to handle the creation, rotation, and updating of registration tokens. Override its ```onTokenRefresh```: 

```
@Override
public void onTokenRefresh() 
{
 
  // Get updated InstanceID token.
 
    String refreshedToken = FirebaseInstanceId.getInstance().getToken();
    Log.w(TAG, "Refreshed token: " + refreshedToken);
 
  // If you want to send messages to this application instance or
  // Instance ID token to your app server.
 
   sendRegistrationToServer(refreshedToken);
}

```

* Add service declaration in app Manifest file.

```
<service
 android:name=".MyFirebaseInstanceIDService">
  <intent-filter>
       <action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
  </intent-filter>
</service>
```

### Message Handling

* Create a service that extends FirebaseMessagingService and override its ``` ``` method to handle the received notification

```
public class MyFirebaseMessagingService extends FirebaseMessagingService

{

private static final String TAG = "MyFirebaseMsgService";

 @Override
  public void onMessageReceived(RemoteMessage remoteMessage)
         {
             super.onMessageReceived(remoteMessage);

           // TODO(developer): Handle FCM messages here.
           // Not getting messages here? See why this may be: https://goo.gl/39bRNJ

          Log.d(TAG, "From: " + remoteMessage.getFrom());

          // Check if message contains a data payload.

          if (remoteMessage.getData().size() > 0) {
            Log.d(TAG, "Message data payload: " + remoteMessage.getData());

          }


    // Check if message contains a notification payload.

      if (remoteMessage.getNotification() != null) 
      {
        Log.d(TAG, "Message Notification Body: " + remoteMessage.getNotification().getBody());
       sendNotification(remoteMessage.getNotification().getBody());

       }

      // Also if you intend on generating your own notifications as a result of a received         FCM
     // message, here is where that should be initiated. See sendNotification method below.
      }

     // [END receive_message]


  /**

   * Create and show a simple notification containing the received FCM message.

   *

   * @param messageBody FCM message body received.

   */


  private void sendNotification(String messageBody) {

      Intent intent = new Intent(this, MainActivity.class);

      intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP);

      PendingIntent pendingIntent = PendingIntent.getActivity(this, 0 /* Request code */, intent,

              PendingIntent.FLAG_ONE_SHOT);



      Uri defaultSoundUri= RingtoneManager.getDefaultUri(RingtoneManager.TYPE_NOTIFICATION);

      NotificationCompat.Builder notificationBuilder = new NotificationCompat.Builder(this)

              .setSmallIcon(R.drawable.ic_launcher)

              .setContentTitle("FCM Message")

              .setContentText(messageBody)

              .setAutoCancel(true)

              .setSound(defaultSoundUri)

              .setContentIntent(pendingIntent);

    NotificationManager notificationManager =

              (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);

    notificationManager.notify(0 /* ID of notification */, notificationBuilder.build());

  }

 
```

* Declare the service in manifest xml file

```
<service
      android:name=".MyFirebaseMessagingService">
    <intent-filter>
          <action android:name="com.google.firebase.MESSAGING_EVENT"/>
    </intent-filter>
</service>
```


## References

* [Firebase Push Notification Implementation in Android and App Server](http://blogs.innovationm.com/firebase-push-notification-implementation-in-android-and-app-server/)