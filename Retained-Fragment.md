Retained Fragments are kept on rotation while the activity, fragment manager and views are destroyed.
onCreate is not called, but onCreateView does.

Useful to avoid loading expensive data and to allow uninterrumpted execution (sound)

```java
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setRetainInstance(true);
        mBeatBox = new BeatBox(getActivity());
    }
```