* HOW TO GET THE ID
* Once you have the ID you need to query the contacts DB using:

    `public final @Nullable Cursor query(@NonNull Uri uri, @Nullable String[] projection,`
    `    @Nullable String selection, @Nullable String[] selectionArgs,`
    `    @Nullable String sortOrder) {`
    `  return query(uri, projection, selection, selectionArgs, sortOrder, null);`
    `}`


