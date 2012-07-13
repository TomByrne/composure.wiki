*Classpath:* **org.tbyrne.composure.utils.GenerationChecker**



> *Type:* **class**


##Static Methods:##


#####**createTraitCheck** (?maxGenerations : Int, ?descending : Bool, ?relatedItem : <a href="../../../../org/tbyrne/composure/utils/ItemType.html" class="type">ItemType</a>) : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">org.tbyrne.composure.core.ComposeItem</a> -> <a href="../../../../org/tbyrne/composure/injectors/Injector.html" class="type">org.tbyrne.composure.injectors.Injector</a> -> Bool#####
<p>
	  The createTraitCheck method can be used to limit the scope of a certain Injector
	  to a certain amount of generations. It generates a function which can be assigned
	  to either the stopDescendingAt or stopAscendingAt properties of the Injector class.<br/>
	  <br/>
	  For example, if you wanted to get all position traits from child items (but not
	  grandchild items) you could do something like this:
	  <pre><code>
	  var injector:Injector = new Injector(IPositionTrait, childPosAdded, childPosRemoved, false, true, false);
	  injector.stopDescendingAt = GenerationChecker.createTraitCheck(1,true,ItemType.injectorItem);
	  addInjector(injector);
	  </code></pre>

</p>



> *Parameters:*
> * `maxGenerations` The maximum amount of generations that the injector should have scope over. Defaults to '1', meaning the parent or child generation (depending on descending). > * `descending` Whether the check should go up the hierarchy or down.> * `relatedItem` Which ComposeItem/ComposeGroup should the generations be relative to. Defaults to the item which the trait is added. 










