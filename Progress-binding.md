* **Applies to:** ProgressBar, AbsSeekBar, ContentLoadingProgressBar, RatingBar, SeekBar.
* **Type of binding:** Integer
* **Directions supported:** 
  * Read only
  * Write only and Read/Write. _This only applies if the view extends SeekBar._

####Extra considerations
A value of null will be interpreted as 0.

####Example

```xml
...
<SeekBar android:id="@+id/done_progress"
         android:max="100"
         android:layout_width="match_parent"
         android:layout_height="wrap_content" />
...
```

```java
public class ViewModel {

    public Property<Integer> PercentDone = new Property<>();

}
```

```java
public class SomeActivity extends Activity {

    public void onCreate(Bundle savedInstanceState) {
        ...
         
        bind().progress().of(R.id.done_progress).to(mViewModel.PercentDone).writeOnly();
    }

}
```