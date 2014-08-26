1. [A good step by step tutorial](http://bnbinfotech.com/crashlytics/)
2. Some of the build script code that may be helpful for more flexibility:

```
builduser="[build user name]"
if [ "$builduser" = "${USER}" ]; then

//read crashlytics key from a config file

./Crashlytics.framework/run $CrashlyticsKey
fi
```
3. Read crashlytics key from the same plist file and call `[Crashlytics startWithAPIKey:crashLyticsAPIKey]` in the app delegate. 

