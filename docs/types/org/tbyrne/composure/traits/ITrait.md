> Classpath: **org.tbyrne.composure.traits.ITrait**



> Type: **interface**






> ```hx 
  ITrait can be implemented by traits to give them access to the item
  to which they are added. It also allows traits to return a list of
  injectors, which describe other traits (sibling, ascendant or descendant)
  which this trait should gain access to.

> ```



##Instance Variables:##

##### **group** (default,null) : <a href="../../../../org/tbyrne/composure/core/ComposeGroup.html" class="type">org.tbyrne.composure.core.ComposeGroup</a>#####


> ```hx 
	  The group to which this item is added. This is a method of convenience,
	  and should return the 'item' property cast as a ComposeGroup.

> ```

##### **item** (default,set_item) : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">org.tbyrne.composure.core.ComposeItem</a>#####


> ```hx 
	  The item which this trait is added to. Do not set this manually,
	  the ComposeItem class sets this property automatically when the
	  trait is added to it.

> ```

##Instance Methods:##


#####**getInjectors** () : Array&lt;<a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>&gt;#####





> *Returns:*  A list of IInjectors, each one describing which traits it is concerned with.









> ```hx 
	  This provides a way for this trait to gain access to other traits in the
	  application.
> ```


