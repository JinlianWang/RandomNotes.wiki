Hard to remember many technical details, if you are not working on Android every day. So it is worth to put down some notes so that it is easier to pick up. 

### [Pass object from one activity to another through intent](http://stackoverflow.com/questions/2139134/how-to-send-an-object-from-one-android-activity-to-another-using-intents)

A good note: If you're just passing objects around then Parcelable was designed for this. It requires a little more effort to use than using Java's native serialization, but it's way faster (and I mean way, WAY faster). Also explain very well over how Parcel interface can be implemented. 

### [Start another activity for result or no result](http://stackoverflow.com/questions/10407159/how-to-manage-start-activity-for-result-on-android)

A very good explanation over the process of how to start an activity through Activity.startActivityForResult, and handle either the second activity returns a result or in cases that the second activity is canceled (no result is returned), through the usage of request code, result code and Activity.onActivityResult. 

### [Using lists in Android (ListView) - Tutorial](http://www.vogella.com/tutorials/AndroidListView/article.html)

An adapter is the Android counterpart of table view delegate/data source in iOS. It can be seen from the constructor of ArrayAdapter (which extends BaseAdapter that implements ListAdapter), `public ArrayAdapter (Context context, int resource, T[] objects)`. It takes an array of objects, and provides a list of methods for ListView to query for various information, most importantly, the `public View getView (int position, View convertView, ViewGroup parent)' method which provides each item view for rendering the ListView. 

To monitor the touch/tap of a particular item/entry of ListView, the following code snip shows how:

```
listView.setOnItemClickListener(new OnItemClickListener() {
    public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
        selectedFooListItem = (FooListItem) listView.getItemAtPosition(position);
        gotoDetailActivity(selectedFooListItem);
    }
});
```

[Using lists and grids in Android with RecylerView - Tutorial](http://www.vogella.com/tutorials/AndroidRecyclerView/article.html) talks about how to use a RecyclerView which is preferred over ListView. 

[Fragment transitions with shared elements](https://medium.com/@bherbst/fragment-transitions-with-shared-elements-7c7d71d31cbb#.3ib65t6sn) not only presents how to build a shared element transition introduced in Lollipop, but also shows how to build a grid layout (similar to collection layout in iOS) using RecyclerView. 


### [How to install a apk to device from PC](http://stackoverflow.com/questions/9718104/how-to-install-apk-from-pc)

Couple ways: a) Through `adb install path-to-apk` command; b) Sent to gmail android client; c) Host it on web server and links to apk file; d) File manager app + copy to SD card. 

### [Android Service](http://www.vogella.com/tutorials/AndroidServices/article.html)

Why do we need a service??? A service is declared in AndroidManifest.xml like Activity does:
```
<service
  android:name="MyService"
  android:icon="@drawable/icon"
  android:label="@string/service_name"
  >
</service> 
```
And it is usually started in Activity or Application or other Android components, using Intent:
```
// use this to start and trigger a service
Intent i= new Intent(context, MyService.class);
// potentially add data to the intent
i.putExtra("KEY1", "Value to be used by the service");
context.startService(i);
```

[Call Service from Another App by action](http://stackoverflow.com/questions/16336595/using-application-service-in-another-application)
[Call Service from another app by class name](http://stackoverflow.com/questions/17316232/how-to-start-android-service-from-another-android-app)


### Android emulator keeps spinning new instances

This is one of most common emulator bugs - emulator is acting up. You can use the following command to reset the emulator:

```
adb kill-server
sudo adb devices
```

### Copy and Paste 

Use this command `adb shell input text 'my string'` to copy and paste text to Android emulator. 

### [Parsing XML Data](http://developer.android.com/training/basics/network-ops/xml.html)

In Android, the xml can be parsed using XmlPullParser. It works just like going through a string of information in serial,looking for the information that is needed. It probably does in this way to save the memory. To parse JSON though, it does differently, everything is loaded in memory, by creating a [JSONObject](http://developer.android.com/reference/org/json/JSONObject.html), and then the values can be queried anytime when needed. 

### How to use SQLite in Android?

* There are two big players in Android SQLite, [SQLiteOpenHelper](http://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper.html) and [SQLiteDatabase](http://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.html). SQLiteDatabase is the one used to query, delete, update records in SQLite tables. It also exposes interface to work with SQL Transactions. It is usually used as it is without creating any subclass.  SQLiteHelper is a helper class that is used to help with database creation and version management. You usually create your own helper subclass overriding the onCreate, onUpgrade and onOpen methods. 

* Two ways to access the SQL database that is created. First through DDMS perspective (Windows/Open Perspective/Other/DDMS) of eclipse. In the perspective, select the device/emulator on the left and use the FileExplore on the right to browse to ‘data/data/[package name]/databases/[database name]. You can export and save a copy of the SQLite database out of emulator/device and save it to your Mac and then use an external tool to browse its schema and content (like SQLite Professional). Another way is to use `adb shell`. Enter the adb shell and then use `cd data/data/[package name]/databases/` to switch to the folder, and then `sqlite3 [database name]` to get into the database. After that, you can use `.help` to get a list of sqlite3 commands, such as `.schema`, `.tables` and others, in addition to sql statements(query, delete and update). Note that the sql statements needs to be ending with “;”, but not other sqlite3 commands.

* Design challenges/questions 1: How DB is aligned with models/caching/service call? 

* Design challenges/questions 2: How an upgrade is handled? Probably can rely on some schema upgrade action class, in which there will be an upgrade method without would call the SQLiteDatabase instance to perform upgrade actions, say adding a new column. 

### User Defaults/Preferences

Like NSUserDefaults in iOS, [SharedPreferences](http://developer.android.com/reference/android/content/SharedPreferences.html) provide a way to store user preferences across application launch. Likewise, the preferences are deleted once the app is deleted (but stay the same when app is upgraded). If you need to have some storage option that persists across application delete/removal, try to use external storage or network/server storage, see [Data Storage](
http://developer.android.com/guide/topics/data/data-storage.html). 

The following code snippets show how to read/write preferences:

```
SharedPreferences preferences.edit = PreferenceManager.getDefaultSharedPreferences(context);

//read
int storedPreference = preferences.getInt("storedInt", 0);

//write, do not forget to call commit
Preferences.Editor edit=preferences.edit();
edit.putString(key, value);
edit.commit();
```

There are some variations of shared preference, like Activity preferences, see more discussion [Here](http://stackoverflow.com/questions/3310066/making-data-persistent-in-android). 

### Rest Clients

“Modern techniques for implementing REST clients on Android 4.0 and below” is a very good article (though some part are a bit dated due to its published in 2012). 

It contains two parts, [Part 1](http://neilgoodman.net/2011/12/26/modern-techniques-for-implementing-rest-clients-on-android-4-0-and-below-part-1/) is to use [Loaders](http://developer.android.com/reference/android/content/CursorLoader.html) and [Part 2](http://neilgoodman.net/2012/01/01/modern-techniques-for-implementing-rest-clients-on-android-4-0-and-below-part-2/) is to talk about [Using Service](http://developer.android.com/reference/android/app/IntentService.html). In general, Service is more preferable to Loaders, due to the nature of REST calls: it calls web services which can take long(not short lived), which fits well due to the very difference of Service and Loaders. Service lives outside the Activity’s life cycle and so can take as long as the REST calls needs, while for Loader’s case, it is tightly tied to the life cycles of Activity (through Loader Manager) and so not fit with REST calls. You do not want your REST calls to be finished and started when your Activity is restarted. However, the Loaders are a very good fit for loading SQLite databases and also local content providers, say Contacts, which also provides . A good reference for Loaders is on [Android API Guide](http://developer.android.com/guide/components/loaders.html). Two good tutorials, [Vogella Turoial on SQLiteDatabase, ContentProvider and Loaders](http://www.vogella.com/tutorials/AndroidSQLite/article.html), and this [tutorial](http://www.grokkingandroid.com/using-loaders-in-android/) explains the concept and API very clearly. 

To make a REST call, URLConnection or HttpClient is previously used, however, with [Volley Library](http://developer.android.com/training/volley/index.html), it does not make sense anymore to rebuild the wheels for your app since Volley offers so many support for all kinds of usage scenarios(though it is not heavy at all), in particular, the automatic scheduling, prioritization and canceling. 

### [How to create Context Menu in Android](http://www.stealthcopter.com/blog/2010/04/android-context-menu-example-on-long-press-gridview/)

It is a very good article about how to create a simple set of context menu. It contains 3 steps. First, register a view for context menu. 
```
Button btn = (Button) findViewById(R.id.button_example);  
registerForContextMenu(btn); 
```

Secondly, override the onCreateContextMenu method to create the menu when long pressed event happens on the view: 
```
 @Override  
   public void onCreateContextMenu(ContextMenu menu, View v,ContextMenuInfo menuInfo) {  
super.onCreateContextMenu(menu, v, menuInfo);  
    menu.setHeaderTitle("Context Menu");  
    menu.add(0, v.getId(), 0, "Action 1");  
    menu.add(0, v.getId(), 0, "Action 2");  
}  
```
Thirdly, handle the event when the menu is selected:
```
   @Override  
public boolean onContextItemSelected(MenuItem item) {  
        if(item.getTitle()=="Action 1"){function1(item.getItemId());}  
    else if(item.getTitle()=="Action 2"){function2(item.getItemId());}  
    else {return false;}  
return true;  
}  
```

When handling the event, the MenuItem can also contains the MenuInfo which contains extra info where the context menu happens, for example a particular item in ListView:
```
AdapterContextMenuInfo info = (AdapterContextMenuInfo) item.getMenuInfo();
int position = info.position; //the position in the adapter for which the context menu is being displayed.
```

### [Application](http://developer.android.com/reference/android/app/Application.html) and [Application Declaration in AndroidManifest.xml](http://developer.android.com/guide/topics/manifest/application-element.html)

Application plays a special role in Android app and it has two special characteristics. It is instantiated before any other app components, like Activity, Service or Receiver is created. And it is accessible from any other components through `getApplication` in Activity/Service and `(Application)view.getContext().getApplicationContext()`.  

Due to the above two special characteristics, we usually initialize the model layer, the communication layer, the service layer (web services, database connection, business models, shared/user preferences, session management, etc.) in onCreate of your custom application object, and provide global access to other components of the applications. 

[BEST PRACTICE: APPLICATION](http://yakivmospan.wordpress.com/2014/04/17/best-practice-application/) provides a very good summary of the best practices. It also provides two other usage of Application: 1) You can monitor when the application goes to background(through ComponentCallbacks2.TRIM_MEMORY_UI_HIDDEN flag); 2) You can monitor when the application is totally off by counting all activities are destroyed (through Application.ActivityLifecycleCallbacks). You can create and use a custom application in two steps:
```
public class App extends Application {
    // your logic goes here
}
```
And Initialize your custom Application in manifest (just add name tag that should matches your Application path)
```
<!--AndroidManifest.xml-->
<application
    android:name="yourpackage.App"
    android:icon="@drawable/ic_launcher"
    android:label="@string/app_name"
    android:theme="@style/AppTheme">
```

### How to use dialog in Android? 

There are two ways to display a [Dialog](http://developer.android.com/reference/android/app/Dialog.html) in Android, with fragment and without fragment. The later is recommended since it integrates well with the fragment concept and better management with Activity lifecycle. 

To use a dialog without a fragment, you override the `protected Dialog onCreateDialog(int id)` method to return a dialog. The dialog can be created by instantiating a dialog directly or it can be created through 

```
ProgressDialog pDialog = new ProgressDialog(this);
pDialog.setMessage(...);
pDialog.setIndeterminate(true);
pDialog.setCancelable(true);
pDialog.setOnCancelListener(new OnCancelListener() {
....
});
dialog = pDialog;
return dialog;
```

or through dialog builder

```
AlertDialog.Builder dlgBldr = new AlertDialog.Builder(this);
dlgBldr.setTitle(getErrorMsg());
dlgBldr.setPositiveButton(getText(R.string.okay), new DialogInterface.OnClickListener() {
      public void onClick(DialogInterface dialog, int which) {
           dialog.dismiss();
      }
});
return dlgBldr.create();
```

Once the dialog creation logic is done in onCreateDialog method, you can display a dialog through `public final void showDialog(int id) ` or ` public final boolean showDialog(int id, Bundle args)`, dismiss it through ` public final void dismissDialog(int id)`, or remove it through `public final void removeDialog(int id) `. 

You can also prepare a dialog every time before it is being shown through `protected void onPrepareDialog(int id, Dialog dialog, Bundle args)`. 

Showing dialog with a fragment is the recommended way of showing a dialog in Android. It encourages reuse of code and logic, and it also provides support for rotation without any extra work. To show a dialog with fragment, you have to create a fragment class that extends [DialogFragment](http://developer.android.com/reference/android/support/v4/app/DialogFragment.html), and overrides its method `public Dialog onCreateDialog (Bundle savedInstanceState)` to return a Dialog. The dialog returned can be created the same way as showing dialog without fragment as discuss above. 

To show/display a dialog fragment, you can call the following methods on the fragment instance, `public void show (FragmentManager manager, String tag)` or `public int show (FragmentTransaction transaction, String tag)`.  To pass some data to fragment dialog, you can set the fragment arguments while creating the dialog fragment and retrieves the data anytime while creating the dialog. To pass the data back from fragment dialog, you can set the [targetFragment](http://developer.android.com/reference/android/support/v4/app/Fragment.html#getTargetFragment()) while creating the dialog fragment and then call `getTargetFragment.onActivityResult (int requestCode, int resultCode, Intent data)` when it is ready to pass back the data. 

### Network Connectivity and its Monitoring

It is done by [ConnectivityManager](http://developer.android.com/reference/android/net/ConnectivityManager.html). ConnectivityManager can be accessed through the following code: 

```
ConnectivityManager cm = (ConnectivityManager) getSystemService(Context.CONNECTIVITY_SERVICE);
```

To get detailed information about the current connectivity, use `ConnectivityManager#getActiveNetworkInfo` and query for information such as network type, subtype, connected, roaming, etc;

To monitor the network connectivity, you can register the system broadcast, using the following code:
```
protected final IntentFilter connectivityFilter = new IntentFilter(ConnectivityManager.CONNECTIVITY_ACTION);

protected final BroadcastReceiver connectivityReceiver = new BroadcastReceiver() {
        public void onReceive(Context context, Intent intent) {
            boolean hasConnExtra = intent.hasExtra(ConnectivityManager.EXTRA_NO_CONNECTIVITY);
            String connectType = "unknown";

            if (hasConnExtra) {
                connected = !intent.getBooleanExtra(ConnectivityManager.EXTRA_NO_CONNECTIVITY, false);
            } else if (intent.hasExtra(ConnectivityManager.EXTRA_NETWORK_INFO)) {
                NetworkInfo ni = intent.getParcelableExtra(ConnectivityManager.EXTRA_NETWORK_INFO);
                connectType = ni.getTypeName();
                connected = ni.isConnected();
            }
        }
    };
```
It is usually done when the app is launched, so put it under `Application#onCreate` implementation and register by `registerReceiver(connectivityReceiver, connectivityFilter)`. 


### How to create a splash screen for Android apps? 

When the application is first launched, usually it may need to download certain configuration files or check whether to login the user automatically. It would take sometime, and it would not be user friendly if the user is shown a blank screen or not responsive screen. Here is when the splash screen comes from. Splash screen will be shown as soon as possible when the app is launched and take as long as the time that is necessary to prepare the app before showing it to the user. 

There is no such launch image setting as in iOS app. So to create an Android splash screen, you have to resort to Activity: use the first Activity (the launcher) to display the launch image. The image has to be set to the background image of the Activity content, it would be shown much quicker. 

A good implementation can be found here on [stack overflow article](http://stackoverflow.com/questions/5486789/how-do-i-make-a-splash-screen-in-android), and the code is posted below:

```
public class Splash extends Activity {

    /** Duration of wait **/
    private final int SPLASH_DISPLAY_LENGTH = 1000;

    /** Called when the activity is first created. */
    @Override
    public void onCreate(Bundle icicle) {
        super.onCreate(icicle);
        setContentView(R.layout.splashscreen);

        /* New Handler to start the Menu-Activity 
         * and close this Splash-Screen after some seconds.*/
        new Handler().postDelayed(new Runnable(){
            @Override
            public void run() {
                /* Create an Intent that will start the Menu-Activity. */
                Intent mainIntent = new Intent(Splash.this,Menu.class);
                Splash.this.startActivity(mainIntent);
                Splash.this.finish();
            }
        }, SPLASH_DISPLAY_LENGTH);
    }
}

Note: [Splash Screens the Right Way](https://www.bignerdranch.com/blog/splash-screens-the-right-way/) talks about doing the splash the right way: instead of delaying for a fixed time, show the splash screen until the app is ready. 

```

Another implementation of a splash screen is to show a loading progress indicator, as [How to Handle Common Android UI Components](http://www.informit.com/articles/article.aspx?p=2066699). 

### [Content Provider](https://developer.android.com/guide/topics/providers/content-providers.html)

The biggest reason to use content provider is to provide data access to other apps. It does have some benefits to have a specific pattern to expose data to the same app, at the cost of more work, see [StackOverflow debates](http://stackoverflow.com/questions/4936712/when-to-use-a-content-provider). 

[Android SQLite database and content provider - Tutorial](http://www.vogella.com/tutorials/AndroidSQLite/article.html)

[Access Content Provider from a different app](http://stackoverflow.com/questions/5714224/accessing-custom-content-provider-from-different-app)

[Permission Model to consume content provider from another app](https://groups.google.com/forum/?fromgroups=#!topic/android-developers/f8twQW8zdkA)

### [Broadcast Receiver](https://developer.android.com/reference/android/content/BroadcastReceiver.html)

[Android BroadcastReceiver - Tutorial](http://www.vogella.com/tutorials/AndroidBroadcastReceiver/article.html)

You can use broadcast receiver to communicate between an app and its services. There are system level broadcasts, like system booted, batter level change, and receiving a phone call,etc, see a list constants defined within [Context](https://developer.android.com/reference/android/content/Context.html). [This turtorial](http://www.vogella.com/tutorials/AndroidBroadcastReceiver/article.html#automatically-starting-services-from-a-receivers) talks about how to start a service when receiving a system booted broadcast. 

System level broadcasts have security concerns. First, other apps may try to listen to it; Second, other apps may try to broadcast it. Some ways to reduce the concerns: First, create a custom permission with protection level = "signature" to limit it to only your own app, see [Stackoverflow - android-make-broadcast-receiver-secure](http://stackoverflow.com/questions/15977410/android-make-broadcast-receiver-secure). Second, Use [Local Broadcast Manager](https://developer.android.com/reference/android/support/v4/content/LocalBroadcastManager.html), which would limit the broadcast within the app, see [Using LocalBroadcastManager in Service to Activity Communications
](https://www.intertech.com/Blog/using-localbroadcastmanager-in-service-to-activity-communications/). 

See the following snippets on Broadcast Receiver: 

```
private BroadcastReceiver broadcastReceiver = new BroadcastReceiver() {
	@Override
	public void onReceive(Context context, Intent intent) {
		String action = intent.getAction();
		switch (action) {
			case ACTION_REPORT_REFRESHED:
				//refresh the UI in a different activity to update the report
				break;
		}
	}
};

@Override
public void onResume() {
	super.onResume();
	LocalBroadcastManager.getInstance(getContext()).registerReceiver(broadcastReceiver, new IntentFilter(ACTION_REPORT_REFRESHED));
}

public void onPause() {
	super.onPause();
	LocalBroadcastManager.getInstance(getContext()).unregisterReceiver(broadcastReceiver);
}

//Send a broadcast to refresh the report in a different activity
LocalBroadcastManager.getInstance(ImageSelectionActivity.this).sendBroadcast(new Intent(ACTION_REPORT_REFRESHED));
```
### Multithreading/Multi-Process/Networking

[AsynTask](https://developer.android.com/reference/android/os/AsyncTask.html) enables multithreading without creating Thread/Handler yourself; simply overriding couple methods to perform the task and update UI when done, see methods like doInBackground and onPostExecute. See [Make a network call using Asyntask](http://stacktips.com/tutorials/android/android-recyclerview-example#25-activity-using-recyclerview) for a good example of making a network call and update UI using the response. With this said, it is usually a better idea to use a good open source library for serious networking purpose, like [Using Retrofit 2.0 as REST client - Tutorial](http://www.vogella.com/tutorials/Retrofit/article.html). 

AsynTask is only for task of shorter period(see explanation [here](http://stackoverflow.com/questions/12797550/android-asynctask-for-long-running-operations)), for long lasting background task, it is recommended to use FutureTask, see [Java FutureTask Example Program](http://www.journaldev.com/1650/java-futuretask-example-program) or starting a IntentService, especially if you want your task to survive your activity, see explanation on [StackOverflow](http://stackoverflow.com/questions/19572337/which-strategy-to-choose-when-doing-long-running-tasks-on-android). 

### Android Gesture Support

Use [Gesture Detector](https://developer.android.com/reference/android/view/GestureDetector.html) to determine whether a gesture has happened to a View, see [Android Gestures and Touch Mechanics](https://www.sitepoint.com/android-gestures-and-touch-mechanics/) for detecting common gestures like single tap, double tap, swipe/fling, scroll, scale, etc. Note that Android uses a [ScaleGestureDetector](https://developer.android.com/reference/android/view/ScaleGestureDetector.html) for detecting scale/pinch gesture, and it does not provide a native support for swipe/fling direction, though a generic implementation is described in [Stack Overflow](https://stackoverflow.com/questions/4139288/android-how-to-handle-right-to-left-swipe-gestures). 

### [Service Call using Retrofit](https://github.com/square/retrofit)

A quick documentation about [using Retrofit](http://square.github.io/retrofit/). A great tutorial - [Using Retrofit 2.x as REST client](http://www.vogella.com/tutorials/Retrofit/article.html), see the following code snippet: 

```
//Define API Interface
public interface TwitterApi {
    String BASE_URL = "https://api.twitter.com/";

    @FormUrlEncoded
    @POST("oauth2/token")
    Call<OAuthToken> postCredentials(@Field("grant_type") String grantType);

}


//Create http client
OkHttpClient okHttpClient = new OkHttpClient.Builder().addInterceptor(new Interceptor() {
            @Override
            public okhttp3.Response intercept(Chain chain) throws IOException {
                Request originalRequest = chain.request();

                Request.Builder builder = originalRequest.newBuilder().header("Authorization",
                        token != null ? token.getAuthorization() : credentials);

                Request newRequest = builder.build();
                return chain.proceed(newRequest);
            }
        }).build();

//Create Retrofit
Retrofit retrofit = new Retrofit.Builder()
		.baseUrl(TwitterApi.BASE_URL)
		.client(okHttpClient)
		.addConverterFactory(GsonConverterFactory.create())
		.build();

//Create API instance
twitterApi = retrofit.create(TwitterApi.class);
    
//Define Callback    
Callback<OAuthToken> tokenCallback = new Callback<OAuthToken>() {
	@Override
	public void onResponse(Call<OAuthToken> call, Response<OAuthToken> response) {
		...
	}

	@Override
	public void onFailure(Call<OAuthToken> call, Throwable t) {
		t.printStackTrace();
	}
};
    
//Make the call    
twitterApi.postCredentials("client_credentials").enqueue(tokenCallback);
```

##### Relevant Classes Used

* API Interface - define request and response;
* RetrofitClient - add intercepter (where common headers are added);
* Abstract Service Callback - generic call back implementation to extract out common service/error handling;
* Service Manager - singleton to create API interface instance;
* Service Contract - one interface for View, another one for Presenter;
* Service Presenter - use Service Manager to call the API and handle the success/failures by updating relevant Service Contract View interface;
* View - implements the Service Contract View Interface, and owns Service Presenter and call its "Presenter" interface method to call APIs;
* Model - business logic/model;
* Response - wrap around model classes. 

### [Layout Change Animations (Sliding Height)](https://coderwall.com/p/35xi3w/layout-change-animations-sliding-height)

```
val animator = ValueAnimator.ofInt(0, viewExpandedHeight)
animator.duration = mAnimationDuration
animator.addUpdateListener { animation ->
	view.layoutParams.height = animation.animatedValue as Int
	view.requestLayout()
}
animator.addListener(object : Animator.AnimatorListener {
	override fun onAnimationStart(animation: Animator) {
		view.visibility = VISIBLE
	}

	override fun onAnimationEnd(animation: Animator) {

	}

	override fun onAnimationCancel(animation: Animator) {

	}

	override fun onAnimationRepeat(animation: Animator) {

	}
})
animator.start()
```

### Gallery Operations

* Get album names
```
private List<Album> getAlbums() {
	List<Album> albums = new ArrayList<>();
	String[] projection = new String[]{
			MediaStore.Images.Media.DATA,
			MediaStore.Images.Media.BUCKET_DISPLAY_NAME,
			MediaStore.Images.Media.DATE_TAKEN
	};

	Cursor cur = getContext().getContentResolver().query(MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
			projection, // Which columns to return
			null,       // Which rows to return (all rows)
			null,       // Selection arguments (none)
			MediaStore.Images.Media.BUCKET_DISPLAY_NAME + " COLLATE NOCASE");

	if (cur != null) {
		Album allPhotosAlbum = null;
		Album lastAlbum = null;
		while (cur.moveToNext()) {
			if (allPhotosAlbum == null) {
				allPhotosAlbum = new Album();
				allPhotosAlbum.setImageCount(cur.getCount());
				allPhotosAlbum.setAlbumTitle(getString(R.string.all_photos));
				allPhotosAlbum.setThumbnailImageFile(getImageFile(cur));
				albums.add(allPhotosAlbum);
			}

			String albumName = cur.getString(cur.getColumnIndex(MediaStore.Images.Media.BUCKET_DISPLAY_NAME));
			//New album
			if (lastAlbum == null || !albumName.equals(lastAlbum.getAlbumTitle())) {
				lastAlbum = new Album();
				lastAlbum.setAlbumTitle(albumName);
				lastAlbum.setThumbnailImageFile(new File(cur.getString(cur.getColumnIndex(MediaStore.Images.Media.DATA))));
				albums.add(lastAlbum);
			}
			lastAlbum.setImageCount(lastAlbum.getImageCount() + 1);
		}
		cur.close();
	}
	return albums;
}
```

* Get images by album name
```
List<File> setImageFileNames(String albumName) {
	private List<File> files = new ArrayList<>();
	String[] projection = new String[]{
			MediaStore.Images.Media.DATA,
			MediaStore.Images.Media.BUCKET_DISPLAY_NAME,
			MediaStore.Images.Media.DATE_TAKEN
	};

	Cursor cur = null;
	if (albumName.equals(getString(R.string.all_photos))) {
		cur = getContext().getContentResolver().query(MediaStore.Images.Media.EXTERNAL_CONTENT_URI, projection, null, null,
				MediaStore.Images.Media.DATE_TAKEN + " DESC");
	} else {
		cur = getContext().getContentResolver().query(MediaStore.Images.Media.EXTERNAL_CONTENT_URI, projection,
				MediaStore.Images.Media.BUCKET_DISPLAY_NAME + " = ? ", new String[]{albumName}, MediaStore.Images.Media.DATE_TAKEN +
						" DESC");
	}

	if (cur != null) {
		while (cur.moveToNext()) {
			files.add(new File(cur.getString(cur.getColumnIndex(MediaStore
					.Images.Media.DATA))));
		}
		cur.close();
	}
	return files;
}
```

### [Android Activity as a dialog](https://stackoverflow.com/questions/1979369/android-activity-as-a-dialog)
[Android Activity As Dialog Example](http://tutorialsbuzz.com/2014/06/android-activity-as-dialog-example.html)

You can also use DialogFragment to create dialog, see [Android DialogFragment Tutorial](http://www.androidbegin.com/tutorial/android-dialogfragment-tutorial/). First create dialog fragment, 
```
public class DFragment extends DialogFragment {
	@Override
	public View onCreateView(LayoutInflater inflater, ViewGroup container,
			Bundle savedInstanceState) {
		View rootView = inflater.inflate(R.layout.dialogfragment, container,
				false);
		getDialog().setTitle("DialogFragment Tutorial");		
		// Do something else
		return rootView;
	}
}
```
and use it: 
```
DFragment dFragment = new DFragment();
// Show DialogFragment
dFragment.show(fm, "Dialog Fragment");
```

### [Bottom Sheet Dialog in Android](http://www.androhub.com/bottom-sheets-dialog-in-android/)

Create bottom sheet dialog, using
```
public class BottomSheetFragment extends BottomSheetDialogFragment {
 
    //Bottom Sheet Callback
    private BottomSheetBehavior.BottomSheetCallback mBottomSheetBehaviorCallback = new BottomSheetBehavior.BottomSheetCallback() {
 
        @Override
        public void onStateChanged(@NonNull View bottomSheet, int newState) {
            if (newState == BottomSheetBehavior.STATE_HIDDEN) {
                dismiss();
            }
 
        }
 
        @Override
        public void onSlide(@NonNull View bottomSheet, float slideOffset) {
        }
    };
 
    @Override
    public void setupDialog(Dialog dialog, int style) {
        super.setupDialog(dialog, style);
        //Get the content View
        View contentView = View.inflate(getContext(), R.layout.fragment_bottom_sheet, null);
        dialog.setContentView(contentView);
 
        //Set the coordinator layout behavior
        CoordinatorLayout.LayoutParams params = (CoordinatorLayout.LayoutParams) ((View) contentView.getParent()).getLayoutParams();
        CoordinatorLayout.Behavior behavior = params.getBehavior();
 
        //Set callback
        if (behavior != null && behavior instanceof BottomSheetBehavior) {
            ((BottomSheetBehavior) behavior).setBottomSheetCallback(mBottomSheetBehaviorCallback);
        }
    }
 
}
```
and use it, 
```
BottomSheetDialogFragment bottomSheetDialogFragment = new BottomSheetFragment();
bottomSheetDialogFragment.show(getSupportFragmentManager(), "Bottom Sheet Dialog Fragment");
```

### Android Multi-threading

1. Using Handler 

* [Understanding Android Core: Looper, Handler, and HandlerThread](https://blog.mindorks.com/android-core-looper-handler-and-handlerthread-bd54d69fe91a)
* [Introduction to background processing in Android - Vogella Tutorial](http://www.vogella.com/tutorials/AndroidBackgroundProcessing/article.html)
* [Message](https://developer.android.com/reference/android/os/Message.html)
* [Handler](https://developer.android.com/reference/android/os/Handler.html)
* [Looper](https://developer.android.com/reference/android/os/Looper.html)

2. Using Service 

### ViewPager and its Transformers

* [Using ViewPager for Screen Slides](https://developer.android.com/training/animation/screen-slide.html)
* [ViewPager with vertical Swiping ability](https://medium.com/@jimitpatel/viewpager-with-vertical-swiping-ability-e40200094281)
* [ViewPager with previous and next page boundaries](http://deepshikhapuri.blogspot.in/2017/07/viewpager-with-previous-and-next-page.html)
* [android-viewpager-transformers](https://mobikul.com/android-viewpager-next-previous-visible-pages/)

## Coordinator Layout

* [Mastering the Coordinator Layout](http://saulmm.github.io/mastering-coordinator)

### Espresso UI Testing

* [Android user interface testing with Espresso](http://www.vogella.com/tutorials/AndroidTestingEspresso/article.html)
* [Test from the Command Line](https://stackoverflow.com/questions/38278676/android-espresso-running-test-from-command-line)
* [android espresso: running test from command line](https://stackoverflow.com/questions/38278676/android-espresso-running-test-from-command-line)

## References: 

* [Android Cheatsheet for Graphic Designers](http://petrnohejl.github.io/Android-Cheatsheet-For-Graphic-Designers/)
* [http://www.vogella.com](http://www.vogella.com/tutorials/android.html)
* [https://www.tutorialspoint.com](https://www.tutorialspoint.com/android/index.htm)
* [http://stacktips.com](http://stacktips.com/topics/tutorials/android)
* [https://www.raywenderlich.com](https://www.raywenderlich.com/category/android)
* [How to Start Android Development with an iOS Background](https://savvyapps.com/blog/how-to-start-android-development-with-an-ios-background)
* [Learning Android Development: an iOS Developer's Perspective](https://www.bignerdranch.com/blog/learning-android-development-ios-developers-perspective/)
* [Communication between Application and WebView with JavaScript](https://www.tanelikorri.com/tutorial/android/communication-between-application-and-webview/)
