Properties are the element that contains the information to be bind with _Views_. They should hold data types that Views can understand out of the box. That is, for most of them, primitive types except in some binds like _Adapter_, _Intent _or _State_ where more complex types can be used.

##Simple properties
Simple properties are properties that holds only one value. They can be implemented by using the class ```Property<T>```, a class that extends from Observable that holds the value and notifies Observers when its value is changed through the ```setValue(T value)``` method.

If an Observer of a Property wants to modify it, it can use the method ```setValue(T newValue, Observer sender)```, so the property can omit the notification to that observer, preventing infinite update/notify calls between each other.

##Collection properties
This kind of property can hold a collection of values that can be bind with Adapters. It's implemented by the class ```CollectionProperty<T>```. This class implements the interfaces ```List<T>```, so you could use it as any other list collection, and ```AdapteeCollection<T>```, an interface used by the [Renderers library](https://github.com/pedrovgs/Renderers).
Every time that a new value is added or removed from the collection, all bind adapters are refreshed. This behavior can suffer of very bad performance when, for example, sorting the ```CollectionProperty```. For that reason, ```CollectionProperty``` supports transactions by calling ```R transact(Transaction<T> t)``` to let you do several changes to the collection without notifying every single change but only one when the transaction is finish.

## Custom value properties
Both ```Property<T>``` and ```CollectionProperty<T>``` are extensible, but if you want to modify the behavior drastically, you could extend from ```AbstractProperty<T>``` class, so you could do some custom stuff every time the property is modified, like change other property or launch whatever process.

In general, Baindo don't hide its classes or methods, so you could extend every single piece or create your owns from it without having to fork the library.