*Classpath:* **org.tbyrne.composure.traits.ITrait**
<p>
  ITrait can be implemented by traits to give them access to the item
  to which they are added. It also allows traits to return a list of
  injectors, which describe other traits (sibling, ascendant or descendant)
  which this trait should gain access to.

</p>



> *Type:* **interface**




##Instance Variables:##

##### **group** (default,null) : <a href="../../../../org/tbyrne/composure/core/ComposeGroup.html" class="type">org.tbyrne.composure.core.ComposeGroup</a>#####
<p>
	  The group to which this item is added. This is a method of convenience,
	  and should return the 'item' property cast as a ComposeGroup.

</p>



##### **item** (default,set_item) : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">org.tbyrne.composure.core.ComposeItem</a>#####
<p>
	  The item which this trait is added to. Do not set this manually,
	  the ComposeItem class sets this property automatically when the
	  trait is added to it.

</p>



##Instance Methods:##


#####**getInjectors** () : Array&lt;<a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>&gt;#####
<p>
	  This provides a way for this trait to gain access to other traits in the
	  application.
</p>




> *Returns:*  A list of IInjectors, each one describing which traits it is concerned with.








