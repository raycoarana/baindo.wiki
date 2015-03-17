* **Applies to:** View.
* **Type of binding:** N/A
* **Directions supported:** N/A

####Extra considerations
Fires the Command every time a long tap is made in the view.

####Example

```xml
...
<TextView android:id="@+id/some_item"
          android:layout_width="match_parent"
          android:layout_height="wrap_content" />
...
```

```java
public class ViewModel {

    public Command SayHelloCommand = new Command() {

        public void execute() {
             Log.i("MYTAG", "HelloWorld!");
        }

    }

}
```

```java
public class SomeActivity extends Activity {

    public void onCreate(Bundle savedInstanceState) {
        ...
         
        bind().longClick().of(R.id.some_item).to(mViewModel.SayHelloCommand);
    }

}
```