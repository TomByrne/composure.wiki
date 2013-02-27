**composure.injectors.AbstractInjector**



> *Type:* **class**

> *Implements:*
* **[composure.injectors.IInjector](IInjector)**


> *Subclasses:*
> * **composure.injectors.Injector**> * **composure.injectors.PropInjector**



##Constructor:##
#####**new**(interestedTraitType : Dynamic, addHandler : Dynamic, removeHandler : Dynamic, ?siblings : Bool, ?descendants : Bool, ?ascendants : Bool, ?universal : Bool, ?passThroughItem : Bool, ?passThroughInjector : Bool)#####



##Instance Variables:##

##### **acceptOwnerTrait**  : Bool#####



##### **addHandler**  : Dynamic#####



##### **ascendants**  : Bool#####



##### **checkEnumParams**  : Array&lt;Int&gt;#####



##### **checkProps**  : Hash&lt;Dynamic&gt;#####



##### **descendants**  : Bool#####



##### **interestedTraitType** (default,set_interestedTraitType) : Dynamic#####



##### **matchTrait**  : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a> -> Dynamic -> <a href="../../composure/injectors/AbstractInjector.html" class="type">AbstractInjector</a> -> Bool#####



##### **maxMatches**  : Int#####



##### **ownerTrait**  : Dynamic#####



##### **ownerTraitTyped**  : <a href="../../composure/traits/ITrait.html" class="type">composure.traits.ITrait</a>#####



##### **passThroughInjector**  : Bool#####



##### **passThroughItem**  : Bool#####



##### **removeHandler**  : Dynamic#####



##### **siblings**  : Bool#####



##### **stopAscendingAt**  : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a> -> Dynamic -> <a href="../../composure/injectors/AbstractInjector.html" class="type">AbstractInjector</a> -> Bool#####



##### **stopDescendingAt**  : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a> -> Dynamic -> <a href="../../composure/injectors/AbstractInjector.html" class="type">AbstractInjector</a> -> Bool#####



##### **universal**  : Bool#####



##Instance Methods:##


#####**injectorAdded** (traitPair : <a href="../../composure/traits/TraitPair.html" class="type">composure.traits.TraitPair</a>&lt;Dynamic&gt;) : Void#####




#####**injectorRemoved** (traitPair : <a href="../../composure/traits/TraitPair.html" class="type">composure.traits.TraitPair</a>&lt;Dynamic&gt;) : Void#####




#####**isInterestedIn** (item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>, trait : Dynamic) : Bool#####




#####**shouldAscend** (item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>) : Bool#####




#####**shouldDescend** (item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>) : Bool#####




