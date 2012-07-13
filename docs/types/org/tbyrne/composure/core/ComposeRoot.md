*Classpath:* **org.tbyrne.composure.core.ComposeRoot**
<p>
  ComposeRoot is the root item for the Composure library.
  When using Composure, one top-level ComposeRoot object should be
  created. All other objects should then be added to this object or one
  of it's descendants.<br/>
  It is recommended that you do not add traits directly to the root object.
  Adding them to some 'stage' or 'controller' item instead will allow your app
  to coexist and interrelate with other Composure apps in future.<br/>
  The only functional change ComposeRoot adds to ComposeGroup is that it's
  'root' property is a reference to itself.
</p>



> *Type:* **class**

> *Extends:* **[org.tbyrne.composure.core.ComposeItem](ComposeItem)**



##Constructor:##
#####**new**(?initTraits : Array&lt;<a href="../../../../org/tbyrne/composure/traits/ITrait.html" class="type">org.tbyrne.composure.traits.ITrait</a>&gt;)#####



##Instance Variables:##

##### **children** (get_children,null) : Array&lt;<a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">ComposeItem</a>&gt;#####

> *Inherited from:* org.tbyrne.composure.core.ComposeGroup

##### **parentItem** (getParentItem,setParentItem) : <a href="../../../../org/tbyrne/composure/core/ComposeGroup.html" class="type">ComposeGroup</a>#####
<p>
	  The ComposeGroup to which this item is added, if this is the root 'parentItem' will be a self-reference.
	  This value is set automatically and shouldn't be manually changed.

</p>

> *Inherited from:* org.tbyrne.composure.core.ComposeItem

##### **root** (getRoot,null) : <a href="../../../../org/tbyrne/composure/core/ComposeRoot.html" class="type">ComposeRoot</a>#####
<p>
	  The ComposeRoot which is the top-level parent, if this is the root 'root' will be a self-reference.
	  This value is set automatically and shouldn't be manually changed.

</p>

> *Inherited from:* org.tbyrne.composure.core.ComposeItem

##Instance Methods:##


#####**addAscendingInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####
<p>
	  This is an interal function of Composure. Do not call this method.

</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**









#####**addChildTrait** (trait : Dynamic) : Void#####
<p>
	  This is an interal function of Composure. Do not call this method.

</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**









#####**addItem** (item : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">ComposeItem</a>) : Void#####
<p>
	  Adds a child ComposeItem to this ComposeGroup.
</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**

> *Parameters:*  `item` A ComposeItem object to add as a child to this group.









#####**addTrait** (trait : Dynamic) : Void#####

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**









#####**addTraits** (traits : Array&lt;Dynamic&gt;) : Void#####

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**









#####**callForDescTraits** &lt;TraitType&gt;(func : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">ComposeItem</a> -> Dynamic -> Void, ?TraitType : Class&lt;callForDescTraits.TraitType&gt;) : Void#####
<p>
	  Calls a function once for each descendant trait that matches a certain type. This ComposeGroup and
	  the matched trait are passed through as arguments. A function should have a signature like:<br/>
	  <code>
	  function myTraitFunction(item:ComposeItem, trait:ITrait):Void;
	  </code>
</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**

> *Parameters:*
> * `func` The function to call.> * `TraitType` The type which the returned traits must implement. If no type is passed in, the function is called for all traits. 




> *See:*  `callForTraits`





#####**callForTraits** &lt;TraitType&gt;(func : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">ComposeItem</a> -> callForTraits.TraitType -> Void, ?TraitType : Class&lt;callForTraits.TraitType&gt;) : Void#####
<p>
	  Calls a function once for each trait that matches a certain type. The ComposeItem and
	  trait are passed through as arguments. A function should have a signature like:<br/>
	  <code>
	  function myTraitFunction(item:ComposeItem, trait:ITrait):Void;
	  </code>
</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeItem**

> *Parameters:*
> * `func` The function to call.> * `TraitType` The type which the returned traits must implement. If no type is passed in, the function is called for all traits. 








#####**getDescTrait** &lt;TraitType&gt;(TraitType : Class&lt;getDescTrait.TraitType&gt;) : getDescTrait.TraitType#####
<p>
	  Gets the first trait of a certain type from any of this groups descendant items.
</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**

> *Parameters:*  `TraitType` The type which the returned trait must implement.


> *Returns:*  A trait object, returns null if no matching trait is found.








#####**getDescTraits** &lt;TraitType&gt;(?TraitType : Class&lt;getDescTraits.TraitType&gt;) : Array&lt;getDescTraits.TraitType&gt;#####
<p>
	  Gets a list of traits of a certain type from any of this groups descendant items.
</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**

> *Parameters:*  `TraitType` The type which the returned trait must implement.


> *Returns:*  A trait object, returns null if no matching trait is found.








#####**getTrait** &lt;TraitType&gt;(TraitType : Class&lt;getTrait.TraitType&gt;) : getTrait.TraitType#####
<p>
	  Gets the first trait of a certain type.
</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeItem**

> *Parameters:*  `TraitType` The type which the returned trait must implement.


> *Returns:*  A trait object, returns null if no matching trait is found.








#####**getTraits** &lt;TraitType&gt;(?TraitType : Class&lt;getTraits.TraitType&gt;) : Array&lt;getTraits.TraitType&gt;#####
<p>
	  Gets a list of traits of a certain type.
</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeItem**

> *Parameters:*  `TraitType` The type which the returned traits must implement. If no type is passed in, all traits are returned.


> *Returns:*  An array of traits, returns null if no matching traits are found. CAUTION: Do not modify the returned Array, for performance reasons, it is passed out by reference and reused internally. 








#####**removeAllItem** () : Void#####
<p>
	  Removes all children from this ComposeGroup.

</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**









#####**removeAllTraits** () : Void#####

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**









#####**removeAscendingInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####
<p>
	  This is an interal function of Composure. Do not call this method.

</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**









#####**removeChildTrait** (trait : Dynamic) : Void#####
<p>
	  This is an interal function of Composure. Do not call this method.

</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**









#####**removeItem** (item : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">ComposeItem</a>) : Void#####
<p>
	  Removes a child ComposeItem from this ComposeGroup.
</p>

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**

> *Parameters:*  `item` A ComposeItem object to remove as a child from this group.









#####**removeTrait** (trait : Dynamic) : Void#####

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**









#####**removeTraits** (traits : Array&lt;Dynamic&gt;) : Void#####

> *Inherited from:* **org.tbyrne.composure.core.ComposeGroup**









