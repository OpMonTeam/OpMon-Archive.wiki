<h2>Ma façon de programmer</h2>

Je ne vous oblige pas à la suivre, mais c'est surtout pour que vous compreniez ma manière de programmer et vous permettre de lire mon code plus facilement. Il serait quand même pratique pour moi que vous la suiviez pour que je comprenne mieux votre code, mais je ne vous oblige a rien. Il est possible que je dise des chose qu'en fait tout le monde fait, puisque je ne connais pas trop la manière de programmer d'autres personnes, j'espère que vous ne m'en tiendrez pas rigueur.<br/><ul>
<li>Les chaînes de caractères récurrentes du jeu sont enregistrées dans un fichier qui sera lu par le namespace StringKeys, cela permet aussi une traduction du jeu.</li>
<li>Les getters retournant un booléen s'appellent le plus souvent isNomDeLaVariable et non pas getNomDeLaVariable</li>
<li>Je n'utilise pas de setters de booléens. Si j'ai besoin de modifier un booléen, je le met public, car les booléens n'ont que très peu besoin d'être vérifies (Je ne met des setters uniquement si c'est vraiment nécessaire dans le cas des booléens UNIQUEMENT, les autres types ont bien des setters tout le temps (sauf flemme temporaire))</li>
<li>Pour être en accord avec les deux règles précédentes, les boolean ont des getteurs dès qu'ils ne doivent pas être modifiés, mais n'en ont pas si ils doivent l'être.</li>
<li>J'utilise la convention camelCase (Je ne mets pas d'underscore ( _ ), excepté dans les variables déclarées const et les defines, je crois savoir que ça se fait beaucoup en C++ pourtant, mais c'est pas grave)</li>
<li>J'ai un format de commentaire dérivé des annotations et de la Javadoc en Java (Pas très utile en C++ mais cela me permet de me repérer). Les commentaires /** */ sont réserves a la doc de méthodes, de classes ou de variables (voire même de macros). Les commentaires /* */ peuvent être partout sinon. Les commentaires //-> sont les équivalents des annotations en Java, juste pour me repérer.</li>
<li>Les "annotations" que j'utilise sont :<ul>
    <!--<li>Static : Indique qu'une classe ne contient que des éléments de classe, aucun d'instance (rare puisque dans ce cas, en général, les namespace sont de meilleure utilitée)</li>-->
    <li>NoDoc : Indique qu'aucun élément de ce bloc ne sera documenté</li>
    <li>PureVirtual : Indique une methode ou une classe virtuelle pure</li>
    <li>Enum : Indique que le namespace est une énumération</li>
    <li>EnumClass->namespace : Indique que la classe est une classe utilisée dans une énumération, namespace est le nom de celle ci</li>
    <li>WaitEnum->namespace : Indique que la variable attend une énumération, namespace étant le nom de cette énumération</li>
    <li>DontUse : Indique que l'objet ne doit pas etre utilisé</li>
    <li>JustUse->Class : Indique que la methode virtuelle pure visée ne sert pas pour toutes les classes filles, Class étant le nom de celles l'utilisant</li>
    <li>Useless : Indique que l'élément est inutile</li>
    <li>Deprecated->Use : Indique que l'élément est déprécié et qu'il faut plutot utiliser "Use"</li>
    <li>Final : Indique que la classe ne doit pas être héritée ou que la methode ne doit pas être redéfinie</li>
</ul>
<li>D'ailleurs, je n'utilise pas les énumérations en C++, que je trouve peu pratiques, j'utilise donc la bonne vieille méthode, je mets des const int dans un namespace</li>
<li>Parfois j'ai besoin de methodes ou de variables dans chaque élément d'une énumération, dans ce cas je crée une classe qui sera le type de l'énumération. Dans ce cas, il y aura une annotation EnumClass devant la classe.</li>
<li>Toutes mes variables dans des classes d'énumérations sont public, mais sont constantes. (Donc pas de getters)</li>
<li>Quand je veux créer une chaine de caractère par rapport a une variable déjà crée, cette chaine s'appelle souvent "nomDeLaVariableS".</li>
<li>J'essaie de créer des macros pour les créations d'objets répétitifs, pour permettre de le faire plus vite. Je crée BEAUCOUP de macros (peut-être même un peu trop)</li>
<li>J'utilise l'extention .h pour les headers en C, l'extention .hpp pour les headers en C++ et l'extention .hxx pour les headers qui ne contiennent que des directives de préprocesseur.</li>
<li>Je ne documente les constructeurs dans le code que lorsque c'est vraiment utile. J'essaye de les rendre explicites. Je ne documente pas non plus dans le code les noms de variables ou de methodes/fonctions explicites</li>
</ul>

