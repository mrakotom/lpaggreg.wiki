## Création d'une nouvelle configuration

Dans _Project explorer_, clique-droit sur _lpaggreg_ puis aller dans _Properties_. 

![](https://cloud.githubusercontent.com/assets/12256649/8328664/ec1a263c-1a72-11e5-9811-d129926a316d.png)

Dans _C/C++ Build_, cliquer sur _Manage Configurations…_.

![](https://cloud.githubusercontent.com/assets/12256649/8328702/4e365e44-1a73-11e5-8249-3bcfd45224a7.png)

Dans la nouvelle fenêtre, cliquer sur le bouton _New…_ .

![](https://cloud.githubusercontent.com/assets/12256649/8328748/b4777fc6-1a73-11e5-9e41-5fe795f33c15.png)

Dans la nouvelle fenêtre _Create New Configuration_, ajouter le nom **openmp** dans la partie _Name_ et ce qu'elle fait dans la partie _Description_. Dans _Copy setting form_, selectionner _Existing configuration_ en prenant **bench-linux**. Pour finir, cliquer sur _OK_.

Selectionner ensuite **openmp** dans la fenêtre précédente puis cliquer sur _Set Active_. Pour finir, cliquer sur _OK_.

![](https://cloud.githubusercontent.com/assets/12256649/8328820/58ad0692-1a74-11e5-8474-615276758351.png)

A nouveau, dans _C/C++ Build_, mettre _Configuration_ sur **openmp**. Ensuite, aller dans le sous-menu à gauche _Settings_ puis dans la partie _Tool Settings_, selectionner _Miscellanous_ dans _GCC C++ Compiler_. Dans _Other flags_, ajouter les flags **-DOPENMP**, **-fopenmp** et **-lm** à la liste. Aller suite dans l'onglet _Build Artifact_ et remplacer **bench** par **openmp** dans _Artifact name_. Pour finir, cliquer sur _OK_.

Dans _Project explorer_, clique-droit sur _lpaggreg_ et cliquer sur _Build Project_ pour compiler.

## Modification du makefile

On modifie ensuite le makefile se trouvant le répertoire _lpaggreg_.
Ajout des lignes :

    openmp:
    	(cd openmp; make)
    
    install-openmp: openmp
    	./install.sh openmp "${LIB}" "${INCLUDE}" ldconfig

A la suite des autres configurations.

Dans _.PHONY_, ajout des règles **openmp** et **install-openmp**.

Dans la cible _clean_, ajout de la ligne :

    (cd openmp; rm *.so*; make clean)

## Mise à jour de l'installation

On modifie ensuite le fichier d'installation _install.sh_ se trouvant le répertoire _lpaggreg_.
Ajout des lignes :

    elif [[ "$1" =~ "openmp" ]] 
    then 
    OBJ=openmplpaggreg 
    LIB=lib${OBJ}.so

pour pouvoir lancer l'installation à partir du terminal dans le répertoire avec la commande :

    cd lpaggreg
    sudo make install-openmp




