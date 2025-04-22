# Windows

## Exécutable (méthode simple)

La manière la plus simple d'utiliser AIME sous windows est depuis un `.exe`. 

Pour cela, téléchargez l'archive : [download](https://mega.nz/file/fbpRQZiJ#mUhmf5yCcIgbsCtG-CRqLto6WQlA4aarQ6tRkSCNXtI)

Ensuite décompressez la. Dans le nouveau dossier doivent se trouver les éléments suivants : 

![image](https://github.com/user-attachments/assets/5ce87275-7d25-413c-9733-c331ba1fa89d)

> **Ne touchez pas au dossier `AIME` et au dossier `lib`**

Vous pouvez placer le raccourci n'importe où sur votre machine, et lancer le programme depuis ce raccourci.

## Depuis le code source (méthode complexe)

Si vous souhaitez compiler vous-même le programme à partir du code source, c'est tout à fait possible bien que **non recommandé**. Pour se faire, téléchargez la dernière *release* Windows disponible sous la forme d'un `.zip`.

Releases Windows [ici](https://github.com/Pallandos/aime/releases).

Utilisez votre votre logiciel favoris pour dézipper l'archive où bon vous semble. Ensuite il est nécessaire d'exécuter le fichier `main.py` dans un environnement virtuel unique au projet (sous VS Code voir le [tuto officiel](https://code.visualstudio.com/docs/python/environments#_types-of-python-environments))

Les dépendances en bibliothèques sont définies dans `/py/requirements` : 

```txt
medkit-lib
PyQt5
transformers
torch
numpy
sentence-transformers
```

Tout peut être installé avec la commande : 

```bash
    pip install -r /py/requirements
```

A partir de là, vous pouvez normalement utiliser l'application en lançant le programme `main.py`. 


## Docker

*A VENIR* 