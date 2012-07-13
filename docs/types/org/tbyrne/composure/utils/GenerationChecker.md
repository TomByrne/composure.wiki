> Classpath: **org.tbyrne.composure.utils.GenerationChecker**



> Type: **class**






> ```hx 
  The GenerationChecker class can be used to limit the scope of a certain Injector
  to a certain amount of generations. It generates a function which can be assigned
  to either the stopDescendingAt or stopAscendingAt properties of the Injector class.<br/>
  <br/>
  For example, if you wanted to get all position traits from child items (but not
  grandchild items) you could do something like this:
  <code>
  var injector:Injector = new Injector(IPositionTrait, childPosAdded, childPosRemoved, false, true, false);
  injector.stopDescendingAt = GenerationChecker.createTraitCheck(1,ItemType.injectorItem);
  addInjector(injector);
  </code>

> ```

##Static Methods:##


#####**createTraitCheck** (?maxGenerations : Int, relatedItem : <a href="../../../../org/tbyrne/composure/utils/ItemType.html" class="type">ItemType</a>) : <a href="../../../../org/tbyrne/composure/core/ComposeItem.html" class="type">org.tbyrne.composure.core.ComposeItem</a> -> <a href="../../../../org/tbyrne/composure/injectors/Injector.html" class="type">org.tbyrne.composure.injectors.Injector</a> -> Bool#####








