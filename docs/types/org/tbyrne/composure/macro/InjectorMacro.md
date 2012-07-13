> Classpath: **org.tbyrne.composure.macro.InjectorMacro**



> Type: **class**






> ```hx 
  The InjectorMacro is used to convert inject metadata into IInjector objects.
  It gets run at compile-time using the build metadata:<br/>
  '@build(org.tbyrne.composure.macro.InjectorMacro.inject())'<br/>
  which should be added directly above your trait class definition.<br/>
  <br/>
  If your trait extends AbstractTrait, it needn't use the '@build' metadata
  as all subclasses of AbstractTrait automatically get processed by the
  InjectorMacro.

> ```





