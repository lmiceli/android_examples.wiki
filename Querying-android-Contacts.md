* HOW TO GET THE ID
(TODO ...)
* Once you have the ID you need to query the contacts DB using:
    
```java
    public final @Nullable Cursor query(@NonNull Uri uri, @Nullable String[] projection,
            @Nullable String selection, @Nullable String[] selectionArgs,
            @Nullable String sortOrder) {
        return query(uri, projection, selection, selectionArgs, sortOrder, null);
    }
```

URI: 
```java
ContactsContract.Contacts.CONTENT_URI
```
projection: 
```java
String[] queryFields = new String[]{
   ContactsContract.Contacts.DISPLAY_NAME
};
```

selection:

```java
String selection = ContactsContract.Contacts._ID + " = ?";
```

selectionArgs:

```java
String[] selectionArgs = new String[]{
  mCrime.getSuspectId(),
};
```

full call:

```java
Cursor c = getActivity().getContentResolver()
                        .query(ContactsContract.Contacts.CONTENT_URI,
                                queryFields, selection, selectionArgs, null);
                try {
                    if (c.getCount() > 0) {
                        c.moveToFirst();
                        suspect = c.getString(0);
                    }

                } finally {
                    c.close();
                }
```



