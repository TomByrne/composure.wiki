**composure.core.ComposeItem**
<p> ComposeItem forms is the base class of all conceptual items in Composure.
  It allows traits to be added and removed.<br/>
  ComposeItem should only be used for performance critical items, it is recommended
  that most items be represented by the subclass ComposeGroup, which adds the ability
  to add/remove child items.
</p>



> *Type:* **class**

> *Subclasses:* **composure.core.ComposeGroup**




##Static Methods:##


#####**getRealTrait** (trait : Dynamic) : <a href="../../composure/traits/ITrait.html" class="type">composure.traits.ITrait</a>#####



##Constructor:##
#####**new**(?initTraits : Array&lt;Dynamic&gt;)#####


> *Parameters:*  `initTraits` A list of traits to add to this ComposeItem initially.









##Instance Variables:##

##### **parentItem** (getParentItem,setParentItem) : <a href="../../composure/core/ComposeGroup.html" class="type">ComposeGroup</a>#####
<p> The ComposeGroup to which this item is added, if this is the root 'parentItem' will be a self-reference.
	  This value is set automatically and shouldn't be manually changed.
</p>



##### **root** (getRoot,null) : <a href="../../composure/core/ComposeRoot.html" class="type">ComposeRoot</a>#####
<p> The ComposeRoot which is the top-level parent, if this is the root 'root' will be a self-reference.
	  This value is set automatically and shouldn't be manually changed.
</p>



##Instance Methods:##


#####**addTrait** (trait : Dynamic) : Void#####
<p> Adds a trait to this item. Any type of object can be added, but if it implements ITrait
	  it will have access to more information about the item and it's other traits. If, for structural reasons,
	  it is inconvenient to implement ITrait, the object can expose a method called 'getProxiedTrait()' which should
	  return an ITrait object to operate as it's proxy regarding other traits etc.
</p>



> *Parameters:*  `trait` The trait to add to this item.









#####**addTraits** (traits : Array&lt;Dynamic&gt;) : Void#####
<p> Adds multiple traits to this item.
</p>



> *Parameters:*  `traits` The traits to add to this item.





> *See:*  `addTrait`





#####**callForTraits** &lt;TraitType&gt;(func : <a href="../../composure/core/ComposeItem.html" class="type">ComposeItem</a> -> callForTraits.TraitType -> Void, ?TraitType : Class&lt;callForTraits.TraitType&gt;) : Void#####
<p> Calls a function once for each trait that matches a certain type. The ComposeItem and
	  trait are passed through as arguments. A function should have a signature like:<br/>
	  <code>
	  function myTraitFunction(item:ComposeItem, trait:ITrait):Void;
	  </code>
</p>



> *Parameters:*
> * `func` The function to call.> * `TraitType` The type which the returned traits must implement. If no type is passed in, the function is called for all traits.








#####**getTrait** &lt;TraitType&gt;(TraitType : Class&lt;getTrait.TraitType&gt;) : getTrait.TraitType#####
<p> Gets the first trait of a certain type.
</p>



> *Parameters:*  `TraitType` The type which the returned trait must implement.


> *Returns:*  A trait object, returns null if no matching trait is found.








#####**getTraits** &lt;TraitType&gt;(?TraitType : Class&lt;getTraits.TraitType&gt;) : Iterable&lt;getTraits.TraitType&gt;#####
<p> Gets a list of traits of a certain type.
</p>



> *Parameters:*  `TraitType` The type which the returned traits must implement. If no type is passed in, all traits are returned.


> *Returns:*  An array of traits, returns null if no matching traits are found. CAUTION: Do not modify the returned Array, for performance reasons, it is passed out by reference and reused internally.








#####**removeAllTraits** () : Void#####
<p> Removes all traits from this item.
</p>











#####**removeTrait** (trait : Dynamic) : Void#####
<p> Removes a trait from this item.
</p>



> *Parameters:*  `trait` The trait to remove from this item.





> *See:*  `addTrait`





#####**removeTraits** (traits : Array&lt;Dynamic&gt;) : Void#####
<p> Removes a list of traits from this item.
</p>



> *Parameters:*  `trait` The list of traits to remove from this item.





> *See:*  `addTrait`





