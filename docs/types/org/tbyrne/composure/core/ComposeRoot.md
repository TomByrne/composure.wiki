> Classpath: **org.tbyrne.composure.core.ComposeRoot**



> Type: **class**



> Extends: **[org.tbyrne.composure.core.ComposeItem](ComposeItem)**





> Comments:
> ```hx 
  ComposeRoot is the root item for the Composure library.
  When using Composure, one top-level ComposeRoot object should be
  created. All other objects should then be added to this object or one
  of it's descendants.<br/>
  It is recommended that you do not add traits directly to the root object.
  Adding them to some 'stage' or 'controller' item instead will allow your app
  to coexist and interrelate with other Composure apps in future.<br/>
  The only functional change ComposeRoot adds to ComposeGroup is that it's
  'root' property is a reference to itself.
> ```


##Constructor:##
#####**new**(?initTraits : Array&lt;<a href="../../../../org/tbyrne/composure/traits/ITrait.html" class="type">org.tbyrne.composure.traits.ITrait</a>&gt;)#####





##Instance Variables:##

##### **parentItem** (getParentItem,setParentItem) : <a href="../../../../org/tbyrne/composure/core/ComposeGroup.html" class="type">ComposeGroup</a>#####
> Inherited from (org.tbyrne.composure.core.ComposeItem)[org.tbyrne.composure.core.ComposeItem]


> ```hx 
	  The ComposeGroup to which this item is added, if this is the root 'parentItem' will be a self-reference.
	  This value is set automatically and shouldn't be manually changed.

> ```
##### **root** (getRoot,null) : <a href="../../../../org/tbyrne/composure/core/ComposeRoot.html" class="type">ComposeRoot</a>#####
> Inherited from (org.tbyrne.composure.core.ComposeItem)[org.tbyrne.composure.core.ComposeItem]


> ```hx 
	  The ComposeRoot which is the top-level parent, if this is the root 'root' will be a self-reference.
	  This value is set automatically and shouldn't be manually changed.

> ```
##Instance Methods:##


#####**addAscendingInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**













> Comments:
> ```hx 
	  This is an interal function of Composure. Do not call this method.

> ```

#####**addChildTrait** (trait : Dynamic) : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**













> Comments:
> ```hx 
	  This is an interal function of Composure. Do not call this method.

> ```

#####**addItem** (item : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">ComposeItem</a>) : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**




> Parameters:
> * `item` A ComposeItem object to add as a child to this group.











> Comments:
> ```hx 
	  Adds a child ComposeItem to this ComposeGroup.
> ```

#####**addTrait** (trait : Dynamic) : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**













> Comments:
> ```hx 
> ```

#####**addTraits** (traits : Array&lt;Dynamic&gt;) : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**













> Comments:
> ```hx 
> ```

#####**callForDescTraits** &lt;TraitType&gt;(func : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">ComposeItem</a> -> Dynamic -> Void, ?TraitType : Class&lt;callForDescTraits.TraitType&gt;) : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**




> Parameters:
> * `func` The function to call.
> * `TraitType` The type which the returned traits must implement. If no type is passed in, the function is called for all traits. 






> See:
> * callForTraits







> Comments:
> ```hx 
	  Calls a function once for each descendant trait that matches a certain type. This ComposeGroup and
	  the matched trait are passed through as arguments. A function should have a signature like:<br/>
	  <code>
	  function myTraitFunction(item:ComposeItem, trait:ITrait):Void;
	  </code>
> ```

#####**callForTraits** &lt;TraitType&gt;(func : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">ComposeItem</a> -> callForTraits.TraitType -> Void, ?TraitType : Class&lt;callForTraits.TraitType&gt;) : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeItem)[org.tbyrne.composure.core.ComposeItem]**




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

#####**getDescTrait** &lt;TraitType&gt;(TraitType : Class&lt;getDescTrait.TraitType&gt;) : getDescTrait.TraitType#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**




> Parameters:
> * `TraitType` The type which the returned trait must implement.



> Returns:
> * A trait object, returns null if no matching trait is found.










> Comments:
> ```hx 
	  Gets the first trait of a certain type from any of this groups descendant items.
> ```

#####**getDescTraits** &lt;TraitType&gt;(?TraitType : Class&lt;getDescTraits.TraitType&gt;) : Array&lt;getDescTraits.TraitType&gt;#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**




> Parameters:
> * `TraitType` The type which the returned trait must implement.



> Returns:
> * A trait object, returns null if no matching trait is found.










> Comments:
> ```hx 
	  Gets a list of traits of a certain type from any of this groups descendant items.
> ```

#####**getTrait** &lt;TraitType&gt;(TraitType : Class&lt;getTrait.TraitType&gt;) : getTrait.TraitType#####
> Inherited from: **(org.tbyrne.composure.core.ComposeItem)[org.tbyrne.composure.core.ComposeItem]**




> Parameters:
> * `TraitType` The type which the returned trait must implement.



> Returns:
> * A trait object, returns null if no matching trait is found.










> Comments:
> ```hx 
	  Gets the first trait of a certain type.
> ```

#####**getTraits** &lt;TraitType&gt;(?TraitType : Class&lt;getTraits.TraitType&gt;) : Array&lt;getTraits.TraitType&gt;#####
> Inherited from: **(org.tbyrne.composure.core.ComposeItem)[org.tbyrne.composure.core.ComposeItem]**




> Parameters:
> * `TraitType` The type which the returned traits must implement. If no type is passed in, all traits are returned.



> Returns:
> * An array of traits, returns null if no matching traits are found. CAUTION: Do not modify the returned Array, for performance reasons, it is passed out by reference and reused internally. 










> Comments:
> ```hx 
	  Gets a list of traits of a certain type.
> ```

#####**removeAllItem** () : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**













> Comments:
> ```hx 
	  Removes all children from this ComposeGroup.

> ```

#####**removeAllTraits** () : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**













> Comments:
> ```hx 
> ```

#####**removeAscendingInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**













> Comments:
> ```hx 
	  This is an interal function of Composure. Do not call this method.

> ```

#####**removeChildTrait** (trait : Dynamic) : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**













> Comments:
> ```hx 
	  This is an interal function of Composure. Do not call this method.

> ```

#####**removeItem** (item : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">ComposeItem</a>) : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**




> Parameters:
> * `item` A ComposeItem object to remove as a child from this group.











> Comments:
> ```hx 
	  Removes a child ComposeItem from this ComposeGroup.
> ```

#####**removeTrait** (trait : Dynamic) : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**













> Comments:
> ```hx 
> ```

#####**removeTraits** (traits : Array&lt;Dynamic&gt;) : Void#####
> Inherited from: **(org.tbyrne.composure.core.ComposeGroup)[org.tbyrne.composure.core.ComposeGroup]**













> Comments:
> ```hx 
> ```

