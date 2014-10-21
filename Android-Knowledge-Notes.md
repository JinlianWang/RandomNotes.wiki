Hard to remember many technical details, if you are not working on Android every day. So it is worth to put down some notes so that it is easier to pick up. 

1) [Pass object from one activity to another through intent](http://stackoverflow.com/questions/2139134/how-to-send-an-object-from-one-android-activity-to-another-using-intents)

A good note: If you're just passing objects around then Parcelable was designed for this. It requires a little more effort to use than using Java's native serialization, but it's way faster (and I mean way, WAY faster). Also explain very well over how Parcel interface can be implemented. 

2) [Start another activity for result or no result](http://stackoverflow.com/questions/10407159/how-to-manage-start-activity-for-result-on-android)

A very good explanation over the process of how to start an activity through Activity.startActivityForResult, and handle either the second activity returns a result or in cases that the second activity is canceled (no result is returned), through the usage of request code, result code and Activity.onActivityResult. 

3) [Using lists in Android (ListView) - Tutorial](http://www.vogella.com/tutorials/AndroidListView/article.html)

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

4) [How to install a apk to device from PC](http://stackoverflow.com/questions/9718104/how-to-install-apk-from-pc)

Couple ways: a) Through `adb install path-to-apk` command; b) Sent to gmail android client; c) Host it on web server and links to apk file; d) File manager app + copy to SD card. 

5) [Android Service](http://www.vogella.com/tutorials/AndroidServices/article.html)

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

6) Android emulator keeps spinning new instances

This is one of most common emulator bugs - emulator is acting up. You can use the following command to reset the emulator:

```
adb kill-server
sudo adb devices
```

7) Use this command `adb shell input text 'my string'` to copy and paste text to Android emulator. 

8) [Parsing XML Data](http://developer.android.com/training/basics/network-ops/xml.html). In Android, the xml can be parsed using XmlPullParser. It works just like going through a string of information in serial,looking for the information that is needed. It probably does in this way to save the memory. To parse JSON though, it does differently, everything is loaded in memory, by creating a [JSONObject](http://developer.android.com/reference/org/json/JSONObject.html), and then the values can be queried anytime when needed. 
