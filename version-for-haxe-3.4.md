For the moment:
### on branch : https://github.com/pleclech/hacking-haxe/tree/dev-hacking-haxe-3.4

 * pseudo private with @:private
   * http://hacking-haxe.3.4.atouchofcode.com/#C54ee
 * object and class ala "scala"
   * http://hacking-haxe.3.4.atouchofcode.com/#d25ED
 * number format
   * http://hacking-haxe.3.4.atouchofcode.com/#513E6
 * implicit conversion
   * http://hacking-haxe.3.4.atouchofcode.com/#95Dd2  
     with flag -D implicit_conversion=normal | ifAsbtract | ifAny  
     or with meta @:implicitConversion(normal | ifAsbtract | ifAny)  
     * if mode = normal then implicit will work as in haxe  
     * if mode = ifAbstract then implicit conversion will be resolved only if one of the two expression left or right is an Abstract  
     * if mode = ifAny the implicit conversion will be resolved if it exist an abstract that can be used to convert from or to the two types 
 * (WIP) Union type
   * http://hacking-haxe.3.4.atouchofcode.com/#8ef4A
 * (WIP) implicit resolution
   * http://hacking-haxe.3.4.atouchofcode.com/#487E1