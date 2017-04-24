# Labels Issues et Pull Requests
Cette page va expliquer le fonctionnement des differents labels mis en place pour gerer les Issues et les Pull Requests
## Explication des Issues et des Pull Requests
Dans ce projet, j'utilise les Issues non seulement pour les bugs et les améliorations donnés par les utilisateurs, mais aussi comme zone de projets. En effet, j'ajouterai ici les projets prévus pour le jeu.  
Normalement, a chaque Issue correspond un Pull Request (Depuis le 31 Mars), sauf les petits bugs, qui peuvent se résoudre en un seul commit. Si une Issue n'a pas encore un Pull Request, c'est parce que son traitement n'a pas encore débuté, ou que l'Issue est trop petite pour avoir un Pull Request. Toutes les Issues sont classés dans le projet <a href="https://github.com/jlppc/OpMon/projects/2">Corrections de bugs et ajouts</a>.  
Les Pull Request sont crées dès le début du traitement d'une Issue. Dès qu'un Pull Request sera crée pour une Issue, cette dernière aura le label "started". Si le Pull Request n'est pas prêt a être merge, il lui sera attribué le label "not ready". Si le Pull Request est prêt mais non testé ou non verifié par les reviewers, il lui sera attribué le label "to test".
## Liste des Labels généraux
Les labels généraux peuvent se mettre sur les Pull Request et les Issues.
<ul><li>duplicate : Quand une Issue ou un Pull Request est en double</li>
<li>canceled : Quand une Issue ou un Pull Request a été annulé</li>
<li>enhancement : Quand une Issue ou un Pull Request a un objectif d'amélioration ou d'ajout</li>
<li>fixed : Indique que l'Issue est complétée ou, dans un Pull request avec le label bugfix, que le bug est corrigé.</li>
<li>help wanted : Indique qu'une aide est demandée parmi tout le monde</li>
<li>incomplete : Quand le travail est considéré terminé mais qu'il reste quelques détails non faits, qui seront a faire plus tard.</li>
<li>Linux : Indique que l'élément ne concerne que Linux</li>
<li>paused : Indique que l'Issue ou le Pull Request est en pause</li>
<li>priorité maximum : Indique que l'élément est une priorité</li>
<li>priorité x/5 : Plus x est important, plus il sera urgent de résoudre l'issue ou le Pull Request. Priorité maximum est au dessus de 5/5</li>
<li>request : Quand une action d'un collaborateur est requise</li>
<li>Windows : Indique que l'élément ne concerne que Windows</li></ul>

## Liste des labels pour Issues
<ul><li>bug : Indique que l'Issue concerne un bug</li>
<li>invalid : Indique que l'Issue est invalide et ne sera pas traitée</li>
<li>need info : Indique que plus d'informations sont nécessaires afin de traiter l'Issue. Si aucune information n'est donnée au bout d'une semaine, l'Issue sera traitée invalid.</li>
<li>question : Indique que l'Issue est une question</li>
<li>started : Indique que le traitement de l'Issue a débuté</li>
<li>verification : Indique que l'Issue est une vérification a effectuer</li>
<li>wontfix : Indique que le bug ne sera pas réglé (Si l'Issue est un bug)</li></ul>

## Liste des Labels de Pull Requests
<ul>
<li>bugfix : Equivalent en pull requests de bug</li>
<li>conflicts : Indique qu'il y a des conflits a résoudre dans le pull request</li>
<li>merged : Indique que le Pull Request est fusionné et terminé</li>
<li>not ready : Indique que le Pull Request n'est pas pret a être fusionné</li>
<li>to test : Indique que le Pull Request doit être vérifié avant d'être fusionné</li></ul>