**composure.injectors.PropInjector**
<p>
  ...
</p>



> *Type:* **class**

> *Extends:* **[composure.injectors.AbstractInjector](AbstractInjector)**

> *Implements:*
* **[composure.injectors.IInjector](IInjector)**



##Constructor:##
#####**new**(interestedTraitType : Class&lt;Dynamic&gt;, subject : Dynamic, prop : String, ?siblings : Bool, ?descendants : Bool, ?ascendants : Bool, ?writeOnly : Bool)#####



##Instance Variables:##

##### **acceptOwnerTrait**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **addHandler**  : Dynamic#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **ascendants**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **descendants**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **interestedTraitType**  : Class&lt;Dynamic&gt;#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **matchTrait**  : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a> -> Dynamic -> <a href="../../composure/injectors/Injector.html" class="type">Injector</a> -> Bool#####

> *Inherited from:* composure.injectors.Injector

##### **maxMatches**  : Int#####

> *Inherited from:* composure.injectors.Injector

##### **ownerTrait**  : Dynamic#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **passThroughInjector**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **passThroughItem**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **removeHandler**  : Dynamic#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **siblings**  : Bool#####

> *Inherited from:* composure.injectors.AbstractInjector

##### **stopAscendingAt**  : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a> -> Dynamic -> <a href="../../composure/injectors/Injector.html" class="type">Injector</a> -> Bool#####

> *Inherited from:* composure.injectors.Injector

##### **stopDescendingAt**  : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a> -> Dynamic -> <a href="../../composure/injectors/Injector.html" class="type">Injector</a> -> Bool#####

> *Inherited from:* composure.injectors.Injector

##Instance Methods:##


#####**injectorAdded** (trait : Dynamic, item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>) : Void#####

> *Inherited from:* **composure.injectors.AbstractInjector**


#####**injectorRemoved** (trait : Dynamic, item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>) : Void#####

> *Inherited from:* **composure.injectors.AbstractInjector**


#####**isInterestedIn** (item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>, trait : Dynamic) : Bool#####

> *Inherited from:* **composure.injectors.Injector**


#####**shouldAscend** (item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>) : Bool#####

> *Inherited from:* **composure.injectors.Injector**


#####**shouldDescend** (item : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>) : Bool#####

> *Inherited from:* **composure.injectors.Injector**


