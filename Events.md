Event types should extend/implement `Event` interface. Events in EventSys are commonly specified through interfaces, example:

```kotlin
interface BuyEvent : Event {
    val product: Product
    val amount: Int
}
```

# Implementation

Implementation of events is commonly separated from its declaration and are dynamically generated, also concrete implementations of event can be provided to EventSys. 

## Dynamic generation

### Factory interface

Using factory interface is the most easy and viable way of creating events instance:

```kotlin
interface MyFactory {
  fun createBuyEvent(@Name("product") product: Product, @Name("amount") amount: Int): BuyEvent
}
```

Now to get an instance of this factory you need to call `EventGenerator.createFactory` of `EventManager.eventGenerator`, example:

```kotlin
val factory = eventManager.eventGenerator.createFactory<MyFactory>()
```

And then finally:

```kotlin
val buyEvent = factory.createBuyEvent(...);
```

**Note:** In kotlin classes, you don't need to use `@Name` because EventSys can use `Kotlin-reflect` to get name of parameters, but this annotation speed-up the process a bit. Letting EventSys get names through kotlin reflect affects the performance, and it only does if `@Name` is not present.

### Hand-written

Generate implementation and create instance of an event is not hard, but requires a trick (in instance creation). The *Factory generator* uses concrete generated classes and invokes the constructor of them directly, without reflection, without method handle (unless annotated with `@LazyGeneration`). To do that without *Factory*, we need to use reflection to determine order of arguments and invoke constructor. Happily, EventSys has an utility function to do the hard-work for you:

```kotlin
val manager = ...
val eventClass = manager.eventGenerator.createEventClass<BuyEvent>()
```

This is the first process: *generate the event class*. This function returns `Class<out BuyEvent>`, in other words, generated implementation class. Now we will use the utility function of `EventFactoryHelper` (or `EventFactoryHelperKt` from Java context):

```kotlin
val event = create(eventClass, mapOf(
        "product" to Product("USB Adapter", 10.0),
        "amount" to 5
))
```

## Static implementation

You can also use static implementation of events, these implementations should be registered with `EventGenerator.registerEventImplementation`, example of static implementation of event:

```kotlin
fun staticEventsWiki() {
    val manager = DefaultEventManager()

    manager.eventGenerator.registerEventImplementation<BuyEvent>(
            EventClassSpecification(TypeInfo.of(BuyEvent::class.java), emptyList(), emptyList()),
            BuyEventImpl::class.java
    )
}

data class BuyEventImpl(override val product: Product, override val amount: Int) : BuyEvent {
    private val properties = Collections.unmodifiableMap(mapOf(
            "product" to GetterProperty.Impl(Product::class.java, Supplier {this.product}),
            "amount" to IntGetterProperty.Impl(IntSupplier {this.amount})
    ))

    override fun getProperties(): Map<String, Property<*>> =
            this.properties
}
```

If you're wondering why there is a `getProperties` function, see [Event Properties](https://github.com/ProjectSandstone/EventSys/wiki/Properties).

This is (currently) the right way to do that, but this does not means that every `BuyEvent` instance will be an instance of `BuyEventImpl`. EventSys may generate implementation if `extensions` or `additionalProperties` are provided during event request and there is no class registered for the combination. You can register concrete implementation with extensions and additional properties, and EventSys will use them, but there is no way to register one concrete class that matches all `EventSpecification`s. To understand why this is not possible, you need to read both [Event Properties](https://github.com/ProjectSandstone/EventSys/wiki/Properties) and [Event Extensions](https://github.com/ProjectSandstone/EventSys/wiki/Extensions).

You can still use *Event Factories* to create instances of these events, but make sure to create factory after the registration of concrete event implementation, if you create factory before registration, the factory will use generated classes rather than registered (because the factory uses static classes, unless you annotated factory function with [`@LazyGeneration`](https://github.com/ProjectSandstone/EventSys/wiki/Events/LazyGeneration)).