## Invention

Pour créer un OpMon, il faut d'abord avoir une idée, un concept qui peut être intéressant à développer. Vous pouvez vous baser sur des animaux, des objets, des mythes ou des végétaux, ou n'importe quoi d'innovant.

Rappelez vous pendant tout le processus créatif d'une chose : **Est-ce que j'attraperai cette chose ? **

## Design

Le design doit être arrondi, des bords lisses. Le style ne doit pas être trop réaliste.
Pour créer le design, voici ma méthode : 
* J'esquisse mon invention au crayon à papier
* J'esquisse ses évolutions (s'il en a) pour faire coïncider le tout
* Je le créer au propre
* A ce stade 2 choix possibles : 
     * Je l'envoi à evandib@gmail.com pour que Navet56 créer son sprite
     * Je créer moi même le sprite
## Création du sprite (facultatif)

Les sprites d'OpMons font 100px/100px, il faut penser à la taille de son OpMon, s'il fait 0.5m , il ne faut pas qu'l prenne les 100 px.
* Exemple de sprite petit : ![Rosarin](https://raw.githubusercontent.com/OpMonTeam/OpMon/develop/data/sprites/opmons/1-1.png)
* Exemple de sprite grand :![Calcinours](https://raw.githubusercontent.com/OpMonTeam/OpMon/develop/data/sprites/opmons/6-1.png)

Les 2 respecte les 100px max.

## Stats

Pour les stats, il suffit de copier ce code :   
`
{
    "HP":33,
    "atk":136,
    "atkSpe":1,
    "captureRate":3,
    "curve":1250000,
    "def":0,
    "defSpe":1,
    "evolution":{
      "level":80,
      "species":-1,
      "type":"level"
    },
    "evs":[
      6
    ],
    "expGiven":0,
    "height":0.0,
    "opDex":0,
    "spe":29,
    "types":[
      9,
      17
    ],
    "weight":0.0
},  `
Et de remplacer les valeurs