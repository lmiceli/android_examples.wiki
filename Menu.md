###Defining a menu in XML

Menus are a type of resource similar to layouts. You create an XML description of a menu and place
the file in the  res/menu directory of your project. 
res directory and select  New →  Android resource file .
Change the  Resource type to  Menu 

###on the activity/fragment that gets the menu:

```java
@Override
public void onCreate(Bundle savedInstanceState) {
  super.onCreate(savedInstanceState);
  setHasOptionsMenu(true);
}

@Override
public void onCreateOptionsMenu(Menu menu, MenuInflater inflater) {
  super.onCreateOptionsMenu(menu, inflater);
  inflater.inflate(R.menu.app_menu, menu);
}

@Override
public boolean onOptionsItemSelected(MenuItem item) {
  switch (item.getItemId()) {
    case R.id.menu_item_1:
      Intent intent = NewActivity
          .newIntent(getActivity(), "optional data");
      startActivity(intent);
      return true;
    default:
      return super.onOptionsItemSelected(item);
  }
}
```