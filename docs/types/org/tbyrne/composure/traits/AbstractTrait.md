> Classpath: **org.tbyrne.composure.traits.AbstractTrait**



> Type: **class**





> Implements:
* **[org.tbyrne.composure.traits.ITrait](ITrait)**




> Subclasses:
> * **org.tbyrne.composure.utils.TraitFurnisher**
> * **org.tbyrne.composure.utils.TraitTypeLimiter**



> ```hx 
  The AbstractTrait class can be extended by any trait to gain access
  to the trait to which it is added. It also allows traits to access
  other traits in the application either via the injection metadata
  or via manually adding injectors via the addInjector method.
  <br/>
  If, for whatever reason, it is not possible or convenient to extend
  AbstractTrait, it is also possible to instantiate it within your trait
  (passing 'this' in as the constructor argument) and returning this
  instance via a 'getProxiedTrait' method. To use injection metadata in
  this situation you must also add the '@build(org.tbyrne.composure.macro.InjectorMacro.inject())'
  metadata to your class.

> ```


##Constructor:##
#####**new**(?ownerTrait : Dynamic)#####



> *Parameters:*  `ownerTrait` When using this Class as a Proxied Trait, pass through the actual trait object as the first parameter. 












##Instance Variables:##

##### **group** (default,null) : <a href="../../../../org/tbyrne/composure/core/ComposeGroup.html" class="type">org.tbyrne.composure.core.ComposeGroup</a>#####


> ```hx 
	  The group to which this item is added. This is a method of convenience,
	  and returns the 'item' property cast as a ComposeGroup.

> ```

##### **item** (default,set_item) : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">org.tbyrne.composure.core.ComposeItem</a>#####


> ```hx 
	  The item which this trait is added to. Do not set this manually,
	  the ComposeItem class sets this property automatically when the
	  trait is added to it.

> ```

##Instance Methods:##


#####**addInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####




> *Parameters:*  `injector` The injector to add to this trait.










> ```hx 
	  Adds an injector to this trait, each injector is a description of a certain other trait
	  that this trait would like access to.
> ```


#####**getInjectors** () : Array&lt;<a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>&gt;#####





> *Returns:*  A list of IInjectors, each one describing which traits it is concerned with.









> ```hx 
	  This provides a way for this trait to gain access to other traits in the
	  application.
> ```


#####**removeInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####




> *Parameters:*  `injector` The injector to remove from this trait.





> *See:*  `addInjector`






> ```hx 
	  Removes an injector from this trait.
> ```


