Since Lollipop, the implicit intent chooser creates a separate task for SEND actions.

Similarly you can have concurrent documents explicitly for your app by either
adding the `Intent.FLAG_ACTIVITY_NEW_DOCUMENT` flag to an intent before calling  startActivity(…)
or by setting the  documentLaunchMode on the activity in the manifest like so:

```xml
<activity
  android:name=".CrimePagerActivity"
  android:label="@string/app_name"
  android:parentActivityName=".CrimeListActivity"
  android:documentLaunchMode="intoExisting" 
/>
```

This way you end up having one task per document.
To have more than one task per document also add the flag `Intent.FLAG_ACTIVITY_NEW_DOCUMENT`, or by using  always as the value for `documentLaunchMode` in your manifest.

[More Info](https://developer.android.com/guide/components/recents.html)