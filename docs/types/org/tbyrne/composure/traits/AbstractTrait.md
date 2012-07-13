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





##Instance Variables:##

##### **group** (default,null) : <a href="../../../../org/tbyrne/composure/core/ComposeGroup.html" class="type">org.tbyrne.composure.core.ComposeGroup</a>#####



##### **item** (default,set_item) : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">org.tbyrne.composure.core.ComposeItem</a>#####



##Instance Methods:##


#####**addInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####






#####**getInjectors** () : Array&lt;<a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>&gt;#####






#####**removeInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####






