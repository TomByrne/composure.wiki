> Classpath: **org.tbyrne.composure.core.ComposeItem**



> Type: **class**






> Subclasses: **org.tbyrne.composure.core.ComposeGroup**



> Comments:
> ```hx 
  ComposeItem forms is the base class of all conceptual items in Composure.
  It allows traits to be added and removed.<br/>
  ComposeItem should only be used for performance critical items, it is recommended
  that most items be represented by the subclass ComposeGroup, which adds the ability
  to add/remove child items.
> ```


##Constructor:##
#####**new**(?initTraits : Array&lt;Dynamic&gt;)#####



> Parameters:
> * `initTraits` A list of traits to add to this ComposeItem initially.











> Comments:
> ```hx 
> ```

##Instance Variables:##

##### **parentItem** (getParentItem,setParentItem) : <a href="../../../../org/tbyrne/composure/core/ComposeGroup.html" class="type">ComposeGroup</a>#####



> ```hx 
	  The ComposeGroup to which this item is added, if this is the root 'parentItem' will be a self-reference.
	  This value is set automatically and shouldn't be manually changed.

> ```
##### **root** (getRoot,null) : <a href="../../../../org/tbyrne/composure/core/ComposeRoot.html" class="type">ComposeRoot</a>#####



> ```hx 
	  The ComposeRoot which is the top-level parent, if this is the root 'root' will be a self-reference.
	  This value is set automatically and shouldn't be manually changed.

> ```
##Instance Methods:##


#####**addTrait** (trait : Dynamic) : Void#####




> Parameters:
> * `trait` The trait to add to this item.











> Comments:
> ```hx 
	  Adds a trait to this item. Any type of object can be added, but if it implements ITrait
	  it will have access to more information about the item and it's other traits. If, for structural reasons,
	  it is inconvenient to implement ITrait, the object can expose a method called 'getProxiedTrait()' which should
	  return an ITrait object to operate as it's proxy regarding other traits etc.
> ```

#####**addTraits** (traits : Array&lt;Dynamic&gt;) : Void#####




> Parameters:
> * `traits` The traits to add to this item.






> See:
> * addTrait







> Comments:
> ```hx 
	  Adds multiple traits to this item.
> ```

#####**callForTraits** &lt;TraitType&gt;(func : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">ComposeItem</a> -> callForTraits.TraitType -> Void, ?TraitType : Class&lt;callForTraits.TraitType&gt;) : Void#####




> Parameters:
> * `func` The function to call.
> * `TraitType` The type which the returned traits must implement. If no type is passed in, the function is called for all traits. 











> Comments:
> ```hx 
	  Calls a function once for each trait that matches a certain type. The ComposeItem and
	  trait are passed through as arguments. A function should have a signature like:<br/>
	  <code>
	  function myTraitFunction(item:ComposeItem, trait:ITrait):Void;
	  </code>
> ```

#####**getTrait** &lt;TraitType&gt;(TraitType : Class&lt;getTrait.TraitType&gt;) : getTrait.TraitType#####




> Parameters:
> * `TraitType` The type which the returned trait must implement.



> Returns:
> * A trait object, returns null if no matching trait is found.










> Comments:
> ```hx 
	  Gets the first trait of a certain type.
> ```

#####**getTraits** &lt;TraitType&gt;(?TraitType : Class&lt;getTraits.TraitType&gt;) : Array&lt;getTraits.TraitType&gt;#####




> Parameters:
> * `TraitType` The type which the returned traits must implement. If no type is passed in, all traits are returned.



> Returns:
> * An array of traits, returns null if no matching traits are found. CAUTION: Do not modify the returned Array, for performance reasons, it is passed out by reference and reused internally. 










> Comments:
> ```hx 
	  Gets a list of traits of a certain type.
> ```

#####**removeAllTraits** () : Void#####













> Comments:
> ```hx 
	  Removes all traits from this item.

> ```

#####**removeTrait** (trait : Dynamic) : Void#####




> Parameters:
> * `trait` The trait to remove from this item.






> See:
> * addTrait







> Comments:
> ```hx 
	  Removes a trait from this item.
> ```

#####**removeTraits** (traits : Array&lt;Dynamic&gt;) : Void#####




> Parameters:
> * `trait` The list of traits to remove from this item.






> See:
> * addTrait







> Comments:
> ```hx 
	  Removes a list of traits from this item.
> ```

