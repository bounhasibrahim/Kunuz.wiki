Cette page décrits les étapes nécessaires pour extraire le contenu des articles Wikipédia à partir des dumps. Par exemple, le dump arabe est archivé [ici](https://archive.org/download/arwiki-20190201): 
1-	Installer Python 2.7 : dépend de Windows :
* [Download Windows x86-64 MSI installer](https://www.python.org/ftp/python/2.7.14/python-2.7.14.amd64.msi)
* [Download Windows x86 MSI installer](https://www.python.org/ftp/python/2.7.14/python-2.7.14.msi)

Soit **[Racine]** le chemin du dossier d’installation. Il contient le fichier « python.exe »

2-	Télécharger les fichiers suivants du Dump Wikipédia :
* arwiki-20190201-pages-articles1.xml-p7p186248.bz2
* arwiki-20190201-pages-articles2.xml-p186250p630706.bz2
* arwiki-20190201-pages-articles3.xml-p630707p1428626.bz2
* arwiki-20190201-pages-articles4.xml-p1428634p2417163.bz2
* arwiki-20190201-pages-articles5.xml-p2417165p3759343.bz2
* arwiki-20190201-pages-articles6.xml-p3759345p5259345.bz2
* arwiki-20190201-pages-articles6.xml-p5259345p5272577.bz2

3-	Créer un dossier nommé **output **sous **[Racine]**

4-	Télécharger le script W**ikiExtractor.py** à partir de [cette page](https://github.com/attardi/wikiextractor)

5-	Copier le script **WikiExtractor.py** et un fichier bz2 (nommé t**est.bz2** dans la suite) dans le dossier **racine**

6-	En utilisant l’invite de commande, lancer les commandes suivantes

cd **Racine**

//**Extraction du contenu textuel uniquement (XML)**
python.exe WikiExtractor.py -o output --processes 8 test.bz2

//**Extraction du contenu textuel + les sections (XML)**: les titres des sections seront précédés par « Section:::: » dans les fichiers résultats

python.exe WikiExtractor.py -o output -s --processes 8 test.bz2

//E**xtraction du contenu textuel + les liens (XML)**:

python.exe WikiExtractor.py -o output -l --processes 8 test.bz2

//**Extraction au format json**

Ajouter l’option --json à la fin.

7-	Les fichiers au format texte sont stockés dan le dossier **output**
