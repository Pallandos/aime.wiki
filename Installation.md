# Windows

## Exécutable (méthode simple)

La manière la plus simple d'utiliser AIME sous windows est depuis un `.exe`. 

Pour cela, téléchargez l'archive : [download](https://mega.nz/file/LHYhSZBT#y8YH8YRFjiexmq0iAcDiBrx2uUxuQwM8uFshfpkDboM)

Ensuite décompressez la. Dans le nouveau dossier doivent se trouver les éléments suivants : 

![image](https://github.com/user-attachments/assets/b28adf0b-a559-4358-8a7b-a6f8470f86fb)

> **Ne touchez ni au dossier `AIME` et ni au dossier `lib`**

Ensuite il faut créer un raccourci pour pouvoir lancer l'application. Pour cela, double cliquez sur `install.bat` : une commande va se lancer pour générer le raccourci. Une fois le raccourci généré, vous pouvez le placer où vous voulez.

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