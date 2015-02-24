* **Applies to:** View.
* **Type of binding:** N/A
* **Directions supported:** N/A

####Extra considerations
Fires the Command every time the view is tapped.

####Example

```xml
...
<Button android:id="@+id/mybutton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />
...
```

```java
public class ViewModel {

    public Command SayHello = new Command() {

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
         
        bind().click().of(R.id.mybutton).to(mViewModel.SayHello);
    }

}
```