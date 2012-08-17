Here is a simple example of several Traits, added to a ComposeGroup interacting with each other. 

In this example, a single ComposeGroup is added to the root. It has two simple Traits attached to it, and using the @inject metadata, the LogTrait gets a reference to the MessageTrait.
```hx
    class Main{
	    static function main(){
	        var root:ComposeRoot = new ComposeRoot();
		
	        var item:ComposeGroup = new ComposeGroup();
	        item.addTrait(new MessageTrait("Hello World"));
	        item.addTrait(new LogTrait());
	
	        root.addChild(item);
	    }
    }

	class MessageTrait{
	
		public var msg:String;
	
		public function new(msg:String){
			this.msg = msg;
		}
	}


	class LogTrait extends AbstractTrait{
	
		@inject
		public var msgProvider(default, set_msgProvider):MessageTrait;
		private function set_msgProvider(value:MessageTrait):MessageTrait{
			this.msgProvider = value;
			trace(value.msg);
			return value;
		}
	
		public function new(){
            super();
        }
	}
```
Notice that LogTrait extends AbstractTrait, this isn't necessary for Traits but adds some additional functionality to your Traits. In this case the functionality used is the `@inject` metadata dependency injection.