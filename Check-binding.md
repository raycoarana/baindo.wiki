* **Applies to:** Checkable, CheckBox, CheckedTextView, CompoundButton, RadioButton, Switch, SwitchCompat, ToggleButton.
* **Type of binding:** Boolean
* **Directions supported:** 
  * Read only
  * Write only and Read/Write. _This only apply if the view extends CompoundButton._

####Extra considerations
A value of null will be interpreted as false.

####Example

```xml
...
<CheckBox android:id="@+id/mycheck"
          android:layout_width="match_parent"
          android:layout_height="wrap_content" />
...
```

```java
public class ViewModel {

    public Property<Boolean> MyCheck = new Property<>();

}
```

```java
public class SomeActivity extends Activity {

    public void onCreate(Bundle savedInstanceState) {
        ...
         
        bind().check().of(R.id.mycheck).to(mViewModel.MyCheck).readWrite();
    }

}
```