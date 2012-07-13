> Classpath: **org.tbyrne.composure.utils.TraitFurnisher**



> Type: **class**



> Extends: **[org.tbyrne.composure.traits.AbstractTrait](AbstractTrait)**




> Implements:
* **[org.tbyrne.composure.traits.ITrait](ITrait)**



> hx 
  The TraitFurnisher class is used to add traits to an item in response
  to a certain type of trait being added to the item.

  This is very useful when creating interchangable libraries. For example,
  when wanting to add a platform specific display trait to a items in the
  presence of another trait:

  var traitFurnisher:TraitFurnisher = new TraitFurnisher(AddType.traitItem, RectangleInfo, <code>HtmlRectangleDisplay</code>);
  stage.addTrait(traitFurnisher);

  In this example, any item which has a RectangleInfo trait added to it (representing
  a rectangle's position and size) will also get a HtmlRectangleDisplay trait added to
  it. The HtmlRectangleDisplay object can then access the RectangleInfo's size and
  position properties using injection metadata. In this way, the display method for
  all rectangles could be quickly and easily be swapped out for another display trait.



##Constructor:##
#####**new**(addType : <a href="../../../../org/tbyrne/composure/utils/AddType.html" class="type">AddType</a>, ?concernedTraitType : Class&lt;Dynamic&gt;, ?traitTypes : Array&lt;Dynamic&gt;, ?traitFactories : Array&lt;Void -> Dynamic&gt;, ?searchSiblings : Bool, ?searchDescendants : Bool, ?searchAscendants : Bool, ?adoptTrait : Bool)#####





##Instance Variables:##

##### **adoptTrait** (default,set_adoptTrait) : Bool#####



##### **concernedTraitType** (default,set_concernedTraitType) : Class&lt;Dynamic&gt;#####



##### **group** (default,null) : <a href="../../../../org/tbyrne/composure/core/ComposeGroup.html" class="type">org.tbyrne.composure.core.ComposeGroup</a>#####
> *Inherited from:* org.tbyrne.composure.traits.AbstractTrait



> hx 
	  The group to which this item is added. This is a method of convenience,
	  and returns the 'item' property cast as a ComposeGroup.


##### **item** (default,set_item) : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">org.tbyrne.composure.core.ComposeItem</a>#####
> *Inherited from:* org.tbyrne.composure.traits.AbstractTrait



> hx 
	  The item which this trait is added to. Do not set this manually,
	  the ComposeItem class sets this property automatically when the
	  trait is added to it.


##### **searchAscendants** (default,set_searchAscendants) : Bool#####



##### **searchDescendants** (default,set_searchDescendants) : Bool#####



##### **searchSiblings** (default,set_searchSiblings) : Bool#####



##Instance Methods:##


#####**addInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####
> *Inherited from:* **org.tbyrne.composure.traits.AbstractTrait**




> *Parameters:*  `injector` The injector to add to this trait.












> hx 
	  Adds an injector to this trait, each injector is a description of a certain other trait
	  that this trait would like access to.


#####**addTrait** (trait : Dynamic) : Void#####






#####**addTraitFactory** (traitFactory : Void -> Dynamic) : Void#####






#####**addTraitType** (traitType : Class&lt;Dynamic&gt;) : Void#####






#####**getInjectors** () : Array&lt;<a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>&gt;#####
> *Inherited from:* **org.tbyrne.composure.traits.AbstractTrait**





> *Returns:*  A list of IInjectors, each one describing which traits it is concerned with.











> hx 
	  This provides a way for this trait to gain access to other traits in the
	  application.


#####**removeInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####
> *Inherited from:* **org.tbyrne.composure.traits.AbstractTrait**




> *Parameters:*  `injector` The injector to remove from this trait.





> *See:*  `addInjector`








> hx 
	  Removes an injector from this trait.


