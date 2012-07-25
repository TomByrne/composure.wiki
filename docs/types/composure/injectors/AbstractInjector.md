**composure.injectors.AbstractInjector**



> *Type:* **class**

> *Implements:*
* **[composure.injectors.IInjector](IInjector)**

> *Subclasses:* **composure.injectors.Injector**





##Constructor:##
#####**new**(interestedTraitType : Class&lt;Dynamic&gt;, addHandler : Dynamic, removeHandler : Dynamic, ?siblings : Bool, ?descendants : Bool, ?ascendants : Bool)#####



##Instance Variables:##

##### **acceptOwnerTrait**  : Bool#####



##### **addHandler**  : Dynamic#####



##### **ascendants**  : Bool#####



##### **descendants**  : Bool#####



##### **interestedTraitType**  : Class&lt;Dynamic&gt;#####



##### **ownerTrait**  : Dynamic#####



##### **passThroughInjector**  : Bool#####



##### **passThroughItem**  : Bool#####



##### **removeHandler**  : Dynamic#####



##### **siblings**  : Bool#####



##Instance Methods:##


#####**injectorAdded** (trait : Dynamic, item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>) : Void#####




#####**injectorRemoved** (trait : Dynamic, item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>) : Void#####




#####**isInterestedIn** (item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>, trait : Dynamic) : Bool#####




#####**shouldAscend** (item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>) : Bool#####




#####**shouldDescend** (item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>) : Bool#####




