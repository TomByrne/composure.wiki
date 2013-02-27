**composure.injectors.Injector**



> *Type:* **class**

> *Extends:* **[composure.injectors.AbstractInjector](AbstractInjector)**

> *Implements:*
* **[composure.injectors.IInjector](IInjector)**



##Constructor:##
#####**new**(traitType : Dynamic, addHandler : Dynamic, removeHandler : Dynamic, ?siblings : Bool, ?descendants : Bool, ?ascendants : Bool, ?universal : Bool, ?passThroughItem : Bool, ?passThroughInjector : Bool)#####



##Instance Variables:##

##### **acceptOwnerTrait**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **addHandler**  : Dynamic#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **ascendants**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **checkEnumParams**  : Array&lt;Int&gt;#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **checkProps**  : Hash&lt;Dynamic&gt;#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **descendants**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **interestedTraitType** (default,set_interestedTraitType) : Dynamic#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **matchTrait**  : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a> -> Dynamic -> <a href="../../composure/injectors/AbstractInjector.html" class="type">AbstractInjector</a> -> Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **maxMatches**  : Int#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **ownerTrait**  : Dynamic#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **ownerTraitTyped**  : <a href="../../composure/traits/ITrait.html" class="type">composure.traits.ITrait</a>#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **passThroughInjector**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **passThroughItem**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **removeHandler**  : Dynamic#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **siblings**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **stopAscendingAt**  : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a> -> Dynamic -> <a href="../../composure/injectors/AbstractInjector.html" class="type">AbstractInjector</a> -> Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **stopDescendingAt**  : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a> -> Dynamic -> <a href="../../composure/injectors/AbstractInjector.html" class="type">AbstractInjector</a> -> Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **universal**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##Instance Methods:##


#####**injectorAdded** (traitPair : <a href="../../composure/traits/TraitPair.html" class="type">composure.traits.TraitPair</a>&lt;Dynamic&gt;) : Void#####

> *Inherited from:* **composure.injectors.AbstractInjector**


#####**injectorRemoved** (traitPair : <a href="../../composure/traits/TraitPair.html" class="type">composure.traits.TraitPair</a>&lt;Dynamic&gt;) : Void#####

> *Inherited from:* **composure.injectors.AbstractInjector**


#####**isInterestedIn** (item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>, trait : Dynamic) : Bool#####

> *Inherited from:* **composure.injectors.AbstractInjector**


#####**shouldAscend** (item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>) : Bool#####

> *Inherited from:* **composure.injectors.AbstractInjector**


#####**shouldDescend** (item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>) : Bool#####

> *Inherited from:* **composure.injectors.AbstractInjector**


