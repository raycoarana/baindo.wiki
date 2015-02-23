You can get started by following five simple steps.

###1. Add baindo to your project
The first thing to do is add Baindo in your classpath, for example if you use Maven:

```xml
<dependency>
  <groupId>com.raycoarana</groupId>
  <artifactId>baindo</artifactId>
  <version>0.0.1/version>
</dependency>
```
or Gradle:
```groovy
compile 'com.raycoarana:baindo:0.0.1'
```

###2. Create a layout

Let's create a layout for our view, for example a LinearLayout with a TextView and a Button.

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/message"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />

    <Button
        android:id="@+id/button"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Tap me!"/>

</LinearLayout>
```

###3. Create your ViewModel

Now we create a ViewModel for our view that will have a property _Message_ and a Command _SayHelloCommand_, so when the Command is executed, the text **"HelloWorld!"** is set to the property Message.

```java
public class ViewModel {

    public final Property<CharSequence> Message = new Property<>();

    public final Command SayHelloCommand = new Command() {
        @Override
        public void execute() {
            Message.setValue("HelloWorld!");
        }
    };

}
```

###4. Create your Activity extending BaindoActivity

Now create an Activity by extending BaindoActivity, create an instance of the ViewModel and set the layout we created previously.

```java
public class SampleActivity extends BaindoActivity {

    private final ViewModel mViewModel = new ViewModel();

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_sample);

        bindViews();
    }

    private void bindViews() {
        ...
    }

}
```

###5. Bind your view with your ViewModel

Finally fill the method _bindViews()_ creating two bindings. One to bind the TextView's text property with the ViewModel's Message property, in read only mode, so the value is only read from the ViewModel's property. The other will bind the Button's click action with the ViewModel's SayHelloCommand.  

```java
...
    private void bindViews() {
        bind().text().of(R.id.message).to(mViewModel.Message).readOnly();
        bind().click().of(R.id.button).to(mViewModel.SayHelloCommand);
    }
...
```

Compile and run the app and you can see the expected behavior, when you tap the Button, the message appears in the TextView.