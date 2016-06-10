###Defining a menu in XML

Menus are a type of resource similar to layouts. You create an XML description of a menu and place
the file in the  res/menu directory of your project. Android generates a resource ID for the menu file
that you then use to inflate the menu in code.
In the project tool window, right-click on the  res directory and select  New →  Android resource file .
Change the  Resource type to  Menu , name the menu resource  fragment_crime_list , and click  OK .
Android Studio will generate  res/menu/fragment_crime_list.xml (Figure 13.4).

(pg 239 BNR)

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
  inflater.inflate(R.menu.fragment_crime_list, menu);
}
```