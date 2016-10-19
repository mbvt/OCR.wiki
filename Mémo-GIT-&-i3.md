## Commandes i3

	Régler le son :
		i3-dmenu-desktop  ==> PulseAudio Volume Control

	Nouveau terminal :
		[mod] + h + ENTREE ==> Horizontale
		[mod] + v + ENTREE ==> Verticale



## Commandes GIT

	(Initialisation d'un dépôt GIT)
		git init

	Configuration
		git config --global user.name [username]
		git config --global user.email [email git]
		git remote add origin [chemin repository]

	Voir les changements effectués :
		git status

	Ajouter les fichiers :
		git add [nom_fichier]
		git add .	==> ajouter tous

	Changements effectués depuis le dernier commit :
		git diff

	Créer une nouvelle branche :
		git branch [nom_branche]
		git branch ==> voir les branches courantes

	On souhaite travailler sur une branche :
		git checkout [nom_branche]

	Merger branche :
		git merge [nom_branche_to_merge]

	Commiter :
		git commit -m "[texte message]"

	Push vers le repository :
		git push

	Pull ("MAJ")
		git pull