**composure.traits.TraitCollection**
<p> The TraitCollection holds a collection of traits and has the
  ability to compare them to a collection of injectors. This is
  used internally in Composure.

</p>



> *Type:* **class**



##Constructor:##
#####**new**()#####



##Instance Variables:##

##### **testSignal** (get_testSignal,null) : msignal.Signal1&lt;Dynamic&gt;#####



##### **traitAdded** (get_traitAdded,null) : msignal.Signal1&lt;<a href="../../composure/traits/TraitPair.html" class="type">TraitPair</a>&lt;Dynamic&gt;&gt;#####



##### **traitPairs** (default,null) : org.tbyrne.collections.UniqueList&lt;<a href="../../composure/traits/TraitPair.html" class="type">TraitPair</a>&lt;Dynamic&gt;&gt;#####



##### **traitRemoved** (get_traitRemoved,null) : msignal.Signal1&lt;<a href="../../composure/traits/TraitPair.html" class="type">TraitPair</a>&lt;Dynamic&gt;&gt;#####



##Instance Methods:##


#####**addTrait** (traitPair : <a href="../../composure/traits/TraitPair.html" class="type">TraitPair</a>&lt;Dynamic&gt;) : Void#####




#####**callForTraits** &lt;TraitType&gt;(func : Dynamic, matchType : Class&lt;callForTraits.TraitType&gt;, thisObj : <a href="../../composure/core/ComposeItem.html" class="type">composure.core.ComposeItem</a>, ?params : Array&lt;Dynamic&gt;, ?collectReturns : Array&lt;Dynamic&gt;) : Void#####




#####**getTrait** &lt;TraitType&gt;(TraitType : Class&lt;getTrait.TraitType&gt;) : getTrait.TraitType#####




#####**getTraits** &lt;TraitType&gt;(?TraitType : Class&lt;getTraits.TraitType&gt;) : Iterable&lt;getTraits.TraitType&gt;#####




#####**removeTrait** (traitPair : <a href="../../composure/traits/TraitPair.html" class="type">TraitPair</a>&lt;Dynamic&gt;) : Void#####




#####**validateCache** &lt;TraitType&gt;(matchType : Class&lt;validateCache.TraitType&gt;) : <a href="../../composure/traits/_TraitCollection/TraitTypeCache.html" class="type">composure.traits._TraitCollection.TraitTypeCache</a>&lt;validateCache.TraitType&gt;#####




