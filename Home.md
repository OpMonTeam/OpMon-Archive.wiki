
<h1>Bienvenue sur le OPMon</h1>
OPMon est un projet qui vise à proposer gratuitement et librement un clone de la célébre license de Nintendo, ce projet dérive d'un fan-game débuté en septembre 2016 et imaginé en 2012. OPMon est totalement open-source, ce qui permet aux plus grands fans de venir réaliser leurs rêves les plus fous! Vous pouvez ajouter des OPMon, des attaques, des talents, et autres! Vous n'avez qu'a nous proposer vos modifications et nous les ajouterons peut-être au programme. Et si vous me proposez beaucoup de bonnes modifications, et qu'elles sont acceptées, vous deviendrez peut-être collaborateur! Les fichiers du projet Eclipse sont dans le dépôt, vous pourrez donc utiliser Eclipse très facilement. Si vous cherchez la documentation, elle est la : <a href="http://opmon-game.ga/pages/doc/">ICI</a> (Elle n'est pas encore dispo, désolé :'-( ). Ce wiki sert d'information sur l'avancement du projet et non d'un guide du jeu. Sur ce, bonne visite!<br/>
<br/>
Jlppc, créateur du projet OpMon. <br/>
<br/>

<strong>La suite de cette page contient des questions que vous pourriez vous poser, et leurs réponses.</strong>

<h1>Le mot du programmeur : Infos sur le jeu</h1>
<strong>Le projet n'en n'est qu'a ses débuts. Pour l'instant, le jeu permet l'introduction, les menus, le depclacement du personnage et c'est tout, mais ça va s'ameliorer</strong><br/></br>

<h1>Le mot du graphiste</h1>
Salut ! En ce qui me concerne, j'ai aidé Jlppc sur le projet depuis ses débuts, en 2012.
Aujourd'hui, j'aide Jlppc sur le projet depuis Octobre, je m'occupe de toute la partie Graphisme, vous pouvez voir mon avancement <a href="https://github.com/jlppc/OpMon/tree/master/Ressources">ici</a>.
Si vous voulez m'aider sur le projet ou plus généralement nous aider, n’hésitez pas a me contacter : evandib@gmail.com
ET SURTOUT N’HÉSITEZ PAS A CRÉER DE NOUVEAUX OPMONS!

<h2>A quoi sert ce wiki ?</h2>

Le wiki sert a expliquer quelques petites choses, comme ma manière de gérer les versions, de programmer ou autre, ou de donner des actualités sur le développement du jeu.

<h2>Ma façon de programmer</h2>

Je ne vous oblige pas à la suivre, mais c'est surtout pour que vous compreniez ma manière de programmer et vous permettre de lire mon code plus facilement. Il est possible que je dise des banalités, puisque je ne connais pas trop toutes les manirères de programmer, mais ce n'est pas grave.<br/><ul>
<li>Les chaînes de caractères récurrentes du jeu sont enregistrées dans la classe StringKeys, cela permet aussi une traduction du jeu.</li>
<li>Les getters retournant un booléen s'appellent le plus souvent isNomDeLaVariable et non pas getNomDeLaVariable</li>
<li>Je n'utilise pas de setters de booléens. Si j'ai besoin de modifier un booléen, je le met public, car les booléens n'ont que très peu besoin d'être vérifies (Je ne met des setters uniquement si c'est vraiment nécessaire dans le cas des booléens UNIQUEMENT, les autres types ont bien des setters tout le temps (sauf flemme temporaire))</li>
<li>Pour être en accord avec les deux règles précédentes, les boolean n'ont de getters que si ils ne doivent pas être modifiés.</li>
<li>Je trie rarement mes méthodes (Je devrais)</li>
<li>J'utilise la convention camelCase (Je ne mets pas d'underscore, excepté dans les variables déclarées const (et encore), je crois savoir que ça se fait beaucoup en C++ pourtant, mais c'est pas grave 👅 )</li>
<li>J'ai un format de commentaire dérivé des annotations et de la Javadoc en Java (Pas très utile en C++ mais cela me permet de me repérer). Les commentaires /** */ sont réserves a la doc de méthodes, de classes ou de variables (voire même de macros). Les commentaires /* */ peuvent être partout sinon. Les commentaires //-> sont les équivalents des annotations en Java, juste pour me repérer.</li>
<li>Les "annotations" que j'utilise sont :<ul>
    <li>Static : Indique qu'une classe ne contient que des éléments statiques (rare puisque dans ce cas, en général, les namespace sont de meilleure utilitée)
    <li>NoDoc : Indique que tous les éléments de ce bloc de seront pas documentés</li>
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
<li>Toutes mes variables dans des énumérations sont public, mais sont final. (Donc pas de getters)</li>
<li>D'ailleurs, je n'utilise pas les énumérations en C++, que je trouve peu pratiques, j'utilise donc la bonne vieille méthode, je mets des const int dans un namespace</li>
<li>Parfois j'ai besoin de methodes ou de variables dans chaque élément d'une énumération, dans ce cas je crée une classe qui sera le type de l'énumération. Dans ce cas, il y aura une annotation EnumClass devant la classe.</li>
<li>Quand je veux créer une chaine de caractère par rapport a une variable déjà crée, cette chaine s'appelle souvent "nomDeLaVariableS".</li>
<li>J'essaie de créer des macros pour les créations d'objets répétitifs, pour permettre de le faire plus vite</li>
<li>J'utilise l'extention .h pour les headers en C, l'extention .hpp pour les headers en C++ et l'extention .hxx pour les headers qui ne contiennent que des directives de préprocesseur.</li>
<li>Je ne documente les constructeurs dans le code que lorsque c'est vraiment utile. J'essaye de les rendre explicites. Je ne documente pas non plus dans le code les noms de variables explicites</li>
</ul>

