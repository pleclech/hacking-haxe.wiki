Welcome to my experiments i make hacking with the [Haxe compiler](https://github.com/HaxeFoundation/haxe).

**I made no guaranty that this version is/will be stable use it at your own risks!**

- add type _ for class field that allow a field to be created with a type that will be assigned at first assignement
Ex.: http://hacking-haxe.atouchofcode.com/index.html#9D766

- add a metadata @:allowWrite(type_path) that allow a class or function to write into a field declared as (.., never)
Ex.: http://hacking-haxe.atouchofcode.com/index.html#876Ee

- add quote identifier so we can use reserved keyword \`ID will result in Const(Ident ID).
 For example one can't call @:alloWrite(new) but now you can do @:allowWrite(\`new)

- add c style loop for (pre;cond;post){} (available in file with .ehx extension)
Ex.: http://hacking-haxe.atouchofcode.com/#Bb118

- add some short lambda (available in file with .ehx extension):
 - x => x+1
 - x:String => if (x=="") then "foo" else x
 - (x y z) => x+y+z
 - instead of one line expression you can use a block {} but you have to add an explicit return
 Ex.: http://hacking-haxe.atouchofcode.com/#f7599

- add binary number : 0b10011
- add octal number : 0o1273
- add _ as a separator of digit in decimal,hexadecimal,octal an binary
 Ex.: http://hacking-haxe.atouchofcode.com/#513E6

 