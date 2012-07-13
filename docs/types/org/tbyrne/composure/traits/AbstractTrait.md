*Classpath:* **org.tbyrne.composure.traits.AbstractTrait**
<p>
  The AbstractTrait class can be extended by any trait to gain access
  to the trait to which it is added. It also allows traits to access
  other traits in the application either via the injection metadata
  or via manually adding injectors via the addInjector method.<br/>
  <br/>
  If, for whatever reason, it is not possible or convenient to extend
  AbstractTrait, it is also possible to instantiate it within your trait
  (passing <code>this</code> in as the constructor argument) and returning this
  instance via a <code>getProxiedTrait</code> method. To use injection metadata in
  this situation you must also add the <code>@build(org.tbyrne.composure.macro.InjectorMacro.inject())</code>
  metadata to your class.

</p>



> *Type:* **class**

> *Implements:*
* **[org.tbyrne.composure.traits.ITrait](ITrait)**


> *Subclasses:*
> * **org.tbyrne.composure.utils.TraitFurnisher**> * **org.tbyrne.composure.utils.TraitTypeLimiter**



##Constructor:##
#####**new**(?ownerTrait : Dynamic)#####


> *Parameters:*  `ownerTrait` When using this Class as a Proxied Trait, pass through the actual trait object as the first parameter. 









##Instance Variables:##

##### **group** (default,null) : <a href="../../../../org/tbyrne/composure/core/ComposeGroup.html" class="type">org.tbyrne.composure.core.ComposeGroup</a>#####
<p>
	  The group to which this item is added. This is a method of convenience,
	  and returns the 'item' property cast as a ComposeGroup.

</p>



##### **item** (default,set_item) : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">org.tbyrne.composure.core.ComposeItem</a>#####
<p>
	  The item which this trait is added to. Do not set this manually,
	  the ComposeItem class sets this property automatically when the
	  trait is added to it.

</p>



##Instance Methods:##


#####**addInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####
<p>
	  Adds an injector to this trait, each injector is a description of a certain other trait
	  that this trait would like access to.
</p>



> *Parameters:*  `injector` The injector to add to this trait.









#####**getInjectors** () : Array&lt;<a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>&gt;#####
<p>
	  This provides a way for this trait to gain access to other traits in the
	  application.
</p>




> *Returns:*  A list of IInjectors, each one describing which traits it is concerned with.








#####**removeInjector** (injector : <a href="../../../../org/tbyrne/composure/injectors/IInjector.html" class="type">org.tbyrne.composure.injectors.IInjector</a>) : Void#####
<p>
	  Removes an injector from this trait.
</p>



> *Parameters:*  `injector` The injector to remove from this trait.





> *See:*  `addInjector`





