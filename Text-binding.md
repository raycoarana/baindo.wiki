* **Applies to:** TextView, Button, CheckedTextView, Chronometer, DigitalClock, EditText, RowHeaderView, TextClock, AutoCompleteTextView, CheckBox, CompoundButton, ExtractEditText, MultiAutoCompleteTextView, RadioButton, SearchEditText, Switch, SwitchCompat, ToggleButton.
* **Type of binding:** CharSequence
* **Directions supported:** Read only, Write only and Read/Write

####Extra considerations
Properties will be notified only when the ```afterTextChanged()``` event of ```TextView``` ```TextWatcher``` listener is fired.

####Example

```xml
...
<TextView android:id="@+id/mytext"
          android:layout_width="match_parent"
          android:layout_height="wrap_content" />
...
```

```java
public class ViewModel {

    public Property<CharSequence> MyText = new Property<>("HelloWorld");

}
```

```java
public class SomeActivity extends Activity {

    public void onCreate(Bundle savedInstanceState) {
        ...
         
        bind().text().of(R.id.mytext).to(mViewModel.MyText).readOnly();
    }

}
```