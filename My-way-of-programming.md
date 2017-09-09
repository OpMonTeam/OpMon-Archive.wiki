<h2>My way of programming</h2>

I don't force you to follow it, but I write here my way to program, so you will be able to understand some things in my code. If you want to participate to the game, it's better for me that you follow theses rules, but I don't force you. It is just for me. Because I don't know the way of programming of other programmers, I could have written some generalities. I hope you won't hold it against me.<br/><ul>
<li>Sorry for the purists, but I mix C and C++. It allows me to have more features, and some other things. I use the C++ more like a improvement of the C than a real new language (Even if I know that the C++ is a real new language)</li>
<li>The strings that appears on the screen are saved in a files that will be read by the namespace StringKeys, this allows a translation of the game.</li>
<li>The getters returning a boolean are called more ofter isVarName and not getVarName.</li>
<li>I practically never use boolean setters. If I need to modify a boolean, I put in in public, because, in my opinions, the booleans don't need to be verified. For all other types of variables, I use setters if I need to modify them.</li>
<li>Obviously, if a boolean is public, I will not create a getter for it.</li>
<li>I use the convention "camelCase". I never use underscores, except for defines or constants.</li>
<li>Some of the variables are in french, or a mix of french and english. I try to not create french-named variables since the internationalization of this project. If there is a french variable that you can't understand, I could have put a english commentary translating this variable, or else, <b>warn me<b> and search on the internet (Sorry).</li>
<li>All the objects-related comments are in the headers, and all the code-related comments are in the sources.</li>
<li>Sometime, you can see commentaries in this format in my code //->Word. It allows me to have some information in my code, to specify something to the element pointed. Here is the list of the words I use :<ul>
    <li>NoDoc : Nothing in this bloc will be documented.</li>
    <li>PureVirtual : Indicate that the method or the class is pure virtual.</li>
    <li>Enum : Indicate that the namespace is an enumeration.</li>
    <li>EnumClass->namespace : Indicate that the class is used in an enumeration. "namespace" is the name of the enumeration.</li>
    <li>WaitEnum->namespace : Indicate that the variable wait for an enumeration. "namepsace" is the name of the enumeration.</li>
    <li>DontUse : Indicate that the pointed object must not be used.</li>
    <li>JustUse->Class : Indicate that the pure virtual method is used only by one or several of daughter classes, but not for all. "Class" indicates the classes that use it.</li>
    <li>Useless : Indicate that the object is totally useless.</li>
    <li>Deprecated->Use : Indicate that the object is deprecated and it is better to use "Use"</li>
    <li>Final : Indicate that the class or the method must not be inherited or redefined.</li>
</ul>
<li>I don't use C++ enumerations, that I don't find them very convenient, so I use constants on a namespace.</li>
<li>Sometimes I need methods or variables in each element of an enumerations. In this case, I create a class wich will be the type of the enumeration and there will be "//->EnumClass->namespace" before the enumeration, indicating this is the class of which enumeration.</li>
<li>All my variables in an enumeration class are public, but constants.</li>
<li>when I want to create a string which is the string for an another variable, I often name it "varNameS".</li>
<li>I try to create macros for the repetitive creation of objects, like attacks or OpMons. It allows me to do it much more quickly. So I create A LOT of macros (Maybe too much).</li>
<li>I use the .h files for C headers, .hpp for C++ headers and .hxx for headers which only contains preprocessor instructions.</li>
<li>I comment constructors in the code only if it is really useful. I try to make the parameters' names explicits.</li>
</ul>

