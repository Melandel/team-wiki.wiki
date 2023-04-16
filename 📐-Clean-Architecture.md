Presentation of Minh-Tâm's personal vision of Clean Architecture

## Vision
* **Fearless programming**: when modifying, adding or removing code, zero fear
* Some **consistency** in how software entropy grows

## Significant Abstractions
![crap_guide_to_clean_architecture.png](https://user-images.githubusercontent.com/48007894/232287346-d670f5ac-5dfc-404b-a3ad-e45212f47911.png)

##  Test Strategy
* **API contract & error handling** should be well-designed instead of **skipped or postponed**
* There should be tests for **instant feedback** while **programming** (_Fearless Programming_)
* There should be tests that give **confidence** before it's **time to deploy** (_Fearless Deployment_)
&nbsp;
* The following actions should be **non-events**:
  * upgrading `Automapper` to the next minor version
  * using the latest `C#` syntaxes
  * switching from hand-made `Client` to `NSwag`-generated client
  * `adding a layer` of datastructures in order to decouple concerns
  * adding a new value in an `enum`
&nbsp;
* The following actions should be **painless**:
  * updating the domain modelization with another paradigm
  * updating service provider clients (infrastructure layer) for ones with a different API

### Fearless Programming - instant feedback while programming
![CleanArchitecture.FearlessProgramming.png](https://user-images.githubusercontent.com/48007894/232287399-92bc3d7e-cfc0-4608-b7ce-0cd3e619e6c9.png)


### Fearless Deployment - confidence before it's time to deploy
![CleanArchitecture.FearlessDeployment.png](https://user-images.githubusercontent.com/48007894/232287426-a2849023-ff0a-4b81-8c64-e6c8c8a06213.png)

## Error Handling
### When processing data
![CleanArchitecture.ErrorHandling/png](https://user-images.githubusercontent.com/48007894/232287463-e80d1d29-c0fa-4a3b-ad59-e11c1bdf5729.png)


### When instanciating an object
```cs
// Note: in C#,
//   classes and records are internal by default
//   members are private by default
//   so the _only_ access modifier keyword needed most of the time is `public`
record MyObject
{
  ////////////
  // fields //
  ////////////
  readonly int? _someProperty;

  /////////////////////////////////////////////////////////////////////
  // private constructor that mutualizes object integrity validation //
  /////////////////////////////////////////////////////////////////////
  MyObject(int? i)
  {
    _someProperty = i switch
    {
      < 0 => throw DomainModelIntegrityException.FromInvalidPropertyValue(GetType(), nameof(_someProperty), i),
      _   => i
    };
  }

  ////////////////////////////////////////////////////////
  // public factory methods for constructing the object //
  ////////////////////////////////////////////////////////
  public static MyObject FromInteger        (int  someInteger)         => new(someInteger);
  public static MyObject FromNullableInteger(int? someNullableInteger) => new(someNullableInteger);
  public static MyObject FromSomeRecord(SomeRecord someRecord)
  {
    try
    {
      return new MyObject(someRecord.SomeNestedRecord.SomeNullableInteger);
    }
    catch (DomainModelIntegrityException ex)
    {
      ex.Data.Add(nameof(someRecord), someRecord);
      throw;
    }
    catch (Exception developerMistake)
    {
      var ex = DomainModelIntegrityException.FromException(developerMistake);
      ex.Data.Add(nameof(someRecord), someRecord);
      throw ex;
    }

  ///////////////////////////////////////////////////////////////////////////////////////////////////////
  // implicit conversion operators to prevent boilerplate code such as `.ToString()` or `Guid.Parse()` //
  ///////////////////////////////////////////////////////////////////////////////////////////////////////
  public static implicit operator int?(MyObject obj) => obj._someProperty;
  public static implicit operator string(MyObject obj) => obj._someProperty?.ToString();
}


record SomeRecord(SomeNestedRecord SomeNestedRecord);
record SomeNestedRecord(int? SomeNullableInteger);
```


## Domain modelization
_SomeDiagram_

## Application layer
SomeDiagram describing:
1. Application Behavior (instructions such as `Fetch SomeDomain object`, `Run SomeDomainObject method`, `Format & Validate output`, `Persist a trace`)
1. Application Notions (classes such as IDs used for logs, ErrorHandlingDecorators, ApplicationExceptions: `BadUseCaseInputException`, `DataFetchingException`, `DataPersistenceException`, `ServiceProviderInstantiationException`, `UseCaseOutputIntegrityException`)

## Infrastructure stuff
* because there might be two co-existing implementations of the same `ServiceProvider` depending on the `runtimeContext` (ex: legacy data flow vs target data flow), a `ServiceProviderFactory` can make sense in the infrastructure layer
* two implementations may take two different sets of parameters in input, and the parameters have to be passed by the `Application` to the interface, so there might be complexity in fetching the right parameters for the right implementation, making parameter-fetching potentially an `Infrastructure`-side job... See how the Application layer is impacted and if it is a big problem or not depending on the context.

## Additional infos
* [First Class Collections](https://williamdurand.fr/2013/06/03/object-calisthenics/#4-first-class-collections) are nice for defining how to map collections (what happens when `null` or `Any(x => x is null)`?)
* `SmartEnum` sucks so hard with pattern matching, because pattern matching is done on `const` values (such as `enum` and `string`), but `SmartEnum` is `static`-based... I'm so freaking sad.
  * Maybe we can use `enum` with extension methods!