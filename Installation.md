# Windows

## Compilation depuis le code source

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