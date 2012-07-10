> Classpath: **org.tbyrne.composure.utils.TraitTypeLimiter**



> Type: **class**



> Extends: **[org.tbyrne.composure.traits.AbstractTrait](AbstractTrait)**




> Implements:
* **[org.tbyrne.composure.traits.ITrait](ITrait)**



> Comments:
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
> Inherited from (org.tbyrne.composure.traits.AbstractTrait)[org.tbyrne.composure.traits.AbstractTrait]


##### **item** (default,set_item) : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">org.tbyrne.composure.core.ComposeItem</a>#####
> Inherited from (org.tbyrne.composure.traits.AbstractTrait)[org.tbyrne.composure.traits.AbstractTrait]


##### **maxCount** (default,set_maxCount) : Int#####



##### **policy**  : <a href="../../../../org/tbyrne/composure/utils/LimitPolicy.html" class="type">LimitPolicy</a>#####



##Instance Methods:##


#####**addInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####
> *Inherited from:* **(org.tbyrne.composure.traits.AbstractTrait)[org.tbyrne.composure.traits.AbstractTrait]**






#####**getInjectors** () : Array&lt;<a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>&gt;#####
> *Inherited from:* **(org.tbyrne.composure.traits.AbstractTrait)[org.tbyrne.composure.traits.AbstractTrait]**






#####**removeInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####
> *Inherited from:* **(org.tbyrne.composure.traits.AbstractTrait)[org.tbyrne.composure.traits.AbstractTrait]**






#####**setConcern** (traitType : Class&lt;Dynamic&gt;, ?siblings : Bool, ?descendants : Bool, ?ascendants : Bool) : Void#####






