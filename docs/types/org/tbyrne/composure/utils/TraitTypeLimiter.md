> Classpath: **org.tbyrne.composure.utils.TraitTypeLimiter**



> Type: **class**



> Extends: **[org.tbyrne.composure.traits.AbstractTrait](AbstractTrait)**




> Implements:
* **[org.tbyrne.composure.traits.ITrait](ITrait)**



> ```hx 
  TraitTypeLimiter is used to restrict the amount of a certain type of trait
  which can be added to a certain item. It could be used, for example, to limit the
  amount of IMatrixTransform traits on a certain item to 1.<br/>
  If the initially added trait (i.e. the last one added before maxCount was reached)
  implements ITransmittableTrait, then the removed trait will be passed into this
  trait using the transmitFrom method, this allows the existing trait to copy over
  information from the new trait.<br/>
  Typically this class is used when the end user has control over trait structures
  to enforce certain rules.
> ```


##Constructor:##
#####**new**(?traitType : Class&lt;Dynamic&gt;, ?policy : <a href="../../../../org/tbyrne/composure/utils/LimitPolicy.html" class="type">LimitPolicy</a>, ?maxCount : Int, ?siblings : Bool, ?descendants : Bool, ?ascendants : Bool)#####





##Instance Variables:##

##### **group** (default,null) : <a href="../../../../org/tbyrne/composure/core/ComposeGroup.html" class="type">org.tbyrne.composure.core.ComposeGroup</a>#####
> *Inherited from:* org.tbyrne.composure.traits.AbstractTrait

> ```hx 
	  The group to which this item is added. This is a method of convenience,
	  and returns the 'item' property cast as a ComposeGroup.

> ```

##### **item** (default,set_item) : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">org.tbyrne.composure.core.ComposeItem</a>#####
> *Inherited from:* org.tbyrne.composure.traits.AbstractTrait

> ```hx 
	  The item which this trait is added to. Do not set this manually,
	  the ComposeItem class sets this property automatically when the
	  trait is added to it.

> ```

##### **maxCount** (default,set_maxCount) : Int#####



##### **policy**  : <a href="../../../../org/tbyrne/composure/utils/LimitPolicy.html" class="type">LimitPolicy</a>#####



##Instance Methods:##


#####**addInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####
> *Inherited from:* **org.tbyrne.composure.traits.AbstractTrait**




> *Parameters:*  `injector` The injector to add to this trait.










> ```hx 
	  Adds an injector to this trait, each injector is a description of a certain other trait
	  that this trait would like access to.
> ```


#####**getInjectors** () : Array&lt;<a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>&gt;#####
> *Inherited from:* **org.tbyrne.composure.traits.AbstractTrait**





> *Returns:*  A list of IInjectors, each one describing which traits it is concerned with.









> ```hx 
	  This provides a way for this trait to gain access to other traits in the
	  application.
> ```


#####**removeInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####
> *Inherited from:* **org.tbyrne.composure.traits.AbstractTrait**




> *Parameters:*  `injector` The injector to remove from this trait.





> *See:*  `addInjector`






> ```hx 
	  Removes an injector from this trait.
> ```


#####**setConcern** (traitType : Class&lt;Dynamic&gt;, ?siblings : Bool, ?descendants : Bool, ?ascendants : Bool) : Void#####






