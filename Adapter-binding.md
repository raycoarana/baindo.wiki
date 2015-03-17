* **Applies to:** AdapterView, AbsListView, AbsSpinner, AdapterViewAnimator, AdapterViewFlipper, ExpandableListView, Gallery, GridView, ListView, Spinner, StackView.
* **Type of binding:** Renderer
* **Directions supported:** N/A




####Extra considerarions
A value of null will be interpreted as an invalid selection, the view may no select anything.

####Example

We first create a ViewModel that will contain the collection of items.

```java

public class ViewModel {

    public CollectionProperty<String> Countries = new CollectionProperty<>(new CountryViewModel[] { 
        new CountryViewModel("Spain"), 
        new CountryViewModel("France"), 
        new CountryViewModel("Portugal")
    });

}
```

Then create the ViewModel of the items.

```java

public class CountryViewModel {

    public CountryViewModel(String name) {
         Name.setValue(name);
    }

    public Property<String> Name = new Property<>();

}
```

We create a new Renderer for every type of ViewModel in our Collection.

```java
public class CountryRenderer extends BinderRenderer<CountryViewModel> {

    @Override
    protected View inflate(LayoutInflater inflater, ViewGroup parent) {
        return inflater.inflate(android.R.layout.simple_list_item_1, parent, false);
    }

    @Override
    public void bindViews() {
        CountryViewModel viewModel = getContent();
        bind().click().of(android.R.id.text1).to(viewModel.ShowCommand);
        bind().text().of(android.R.id.text1).to(viewModel.Name).readOnly();
    }

}
```

Now we create a RendererBuilder that maps ViewModels to a Renderer prototype.

```java
public class CountryRendererBuilder extends BinderRendererBuilder<CountryViewModel> {

    public CountryRendererBuilder() {
        super(new HashMap<Class<? extends CountryViewModel>, BinderRenderer<CountryViewModel>>(){{
            put(CountryViewModel.class, new CountryRenderer());
        }});
    }

}
```

And finally we create an AdapterFactory.

```java
public class CountriesAdapterFactory extends AdapterFactory<CountryViewModel> {

    public CountriesAdapterFactory(LayoutInflater layoutInflater) {
        super(layoutInflater, new CountryRendererBuilder());
    }

}
```

The only things we have to do now is bind the AdapterFactory with the ListView and the collection of items.

```java
public class CountriesActivity extends BaindoListActivity {

    private CountriesAdapterFactory mCountriesAdapterFactory;
    private ViewModel mViewModel = new ViewModel();

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_countries);

        initialize();
        bindViews();
    }

    private void initialize() {
        mCountriesAdapterFactory = new CountriesAdapterFactory(getLayoutInflater());
    }

    private void bindViews() {
        bind().adapterWithFactory(mCountriesAdapterFactory).of(getListView()).to(mViewModel.Countries);
    }

}
```
