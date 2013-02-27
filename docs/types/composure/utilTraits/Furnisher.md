**composure.utilTraits.Furnisher**
<p> The Furnisher class is used to add traits to an item in response
  to a certain type of trait being added to the item.<br/>
  <br/>
  This is very useful when creating interchangable libraries. For example,
  when wanting to add a platform specific display trait to a items in the
  presence of another trait:
  <pre><code>
  var furnisher:Furnisher = new Furnisher(RectangleInfo, <code>TType(HtmlRectangleDisplay)</code>);
  stage.addTrait(furnisher);
  </code></pre>
  In this example, any item which has a RectangleInfo trait added to it (representing
  a rectangle's position and size) will also get a HtmlRectangleDisplay trait added to
  it. The HtmlRectangleDisplay object can then access the RectangleInfo's size and
  position properties using injection metadata. In this way, the display method for
  all rectangles could be quickly and easily be swapped out for another display trait.

</p>



> *Type:* **class**

> *Extends:* **[composure.traits.AbstractTrait](AbstractTrait)**

> *Implements:*
* **[composure.traits.ITrait](ITrait)**



##Constructor:##
#####**new**(?concernedTraitType : Dynamic, ?addTraits : Array&lt;<a href="../../composure/utilTraits/AddTrait.html" class="type">AddTrait</a>&gt;, ?addType : <a href="../../composure/utilTraits/AddType.html" class="type">AddType</a>, ?searchSiblings : Bool, ?searchDescendants : Bool, ?searchAscendants : Bool, ?checkEnumParams : Array&lt;Int&gt;)#####



##Instance Variables:##

##### **checkEnumParams** (get_checkEnumParams,set_checkEnumParams) : Array&lt;Int&gt;#####



##### **checkProps** (get_checkProps,set_checkProps) : Hash&lt;Dynamic&gt;#####



##### **concernedTraitType** (default,set_concernedTraitType) : Dynamic#####



##### **group** (default,null) : <a href="../../composure/core/ComposeGroup.html" class="type">composure.core.ComposeGroup</a>#####
<p> The group to which this item is added. This is a method of convenience,
	  and returns the 'item' property cast as a ComposeGroup.
</p>

> *Inherited from:* composure.traits.AbstractTrait

##### **item** (default,set_item) : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>#####
<p> The item which this trait is added to. Do not set this manually,
	  the ComposeItem class sets this property automatically when the
	  trait is added to it.
</p>

> *Inherited from:* composure.traits.AbstractTrait

##### **searchAscendants** (default,set_searchAscendants) : Bool#####



##### **searchDescendants** (default,set_searchDescendants) : Bool#####



##### **searchSiblings** (default,set_searchSiblings) : Bool#####



##Instance Methods:##


#####**add** (addTrait : <a href="../../composure/utilTraits/AddTrait.html" class="type">AddTrait</a>) : Void#####




#####**addFact** (factory : Dynamic -> Dynamic, ?unlessType : Class&lt;Dynamic&gt;) : Void#####




#####**addInjector** (injector : <a href="../../composure/injectors/IInjector.html" class="type">composure.injectors.IInjector</a>) : Void#####
<p> Adds an injector to this trait, each injector is a description of a certain other trait
	  that this trait would like access to.
</p>

> *Inherited from:* **composure.traits.AbstractTrait**

> *Parameters:*  `injector` The injector to add to this trait.









#####**addInst** (inst : Dynamic, ?unlessType : Class&lt;Dynamic&gt;) : Void#####




#####**addType** (type : Class&lt;Dynamic&gt;, ?unlessType : Class&lt;Dynamic&gt;) : Void#####




#####**getInjectors** () : Iterable&lt;<a href="../../composure/injectors/IInjector.html" class="type">composure.injectors.IInjector</a>&gt;#####
<p> This provides a way for this trait to gain access to other traits in the
	  application.
</p>

> *Inherited from:* **composure.traits.AbstractTrait**


> *Returns:*  A list of IInjectors, each one describing which traits it is concerned with.








#####**removeInjector** (injector : <a href="../../composure/injectors/IInjector.html" class="type">composure.injectors.IInjector</a>) : Void#####
<p> Removes an injector from this trait.
</p>

> *Inherited from:* **composure.traits.AbstractTrait**

> *Parameters:*  `injector` The injector to remove from this trait.





> *See:*  `addInjector`





#####**setCheckProps** (obj : Dynamic) : Void#####




