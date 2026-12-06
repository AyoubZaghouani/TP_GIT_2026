# TP Git – TP_GIT_2026

## Note de l'étudiant

Ce dépôt correspond à ma **troisième tentative** de réalisation du TP. Lors des deux premières, j'ai rencontré des problèmes (authentification GitHub avec token, erreur sur le nom du dépôt). Comme je disposais de peu de temps, j'ai regroupé **toutes les commandes dans un seul bloc**, exécuté d'un coup dans le terminal, en suivant l'ordre exact des étapes 1 à 43 du sujet.

Cela explique que les commits aient été créés à quelques minutes d'intervalle. 
Pour repartir d'un historique propre, j'ai utilisé `git push --force` uniquement sur le premier push de chaque branche (des commits des tentatives précédentes étaient encore présents sur GitHub).

## Résultat

- Dépôt : `TP_GIT_2026` (public)
- Branches : `devel_hello`, `devel_new_hello`, `devel_goodbye`
- Un merge avec conflit résolu manuellement (`devel_new_hello` dans `devel_hello`)
- Un merge sans conflit (`devel_goodbye` dans `devel_hello`)
- `./main.sh` affiche `Hello World!` puis `Goodbye World!`

## Commandes exécutées

```bash
# Préparation
cd ~/Desktop/tpgit
git config --global credential.helper store

# Étapes 2-3 : dépôt local relié à GitHub
mkdir TP_GIT_2026
cd TP_GIT_2026
git init
git remote add origin https://github.com/AyoubZaghouani/TP_GIT_2026.git

# Étapes 4-10
git checkout -b devel_hello
cat > hello.sh << 'EOF'
#!/bin/bash
echo "Hello World"
exit
EOF
chmod u+x hello.sh
./hello.sh
git add hello.sh
git commit -m "Codage du Hello World"
git push --force --set-upstream origin devel_hello

# Étapes 11-12
git checkout -b devel_new_hello
git push --force --set-upstream origin devel_new_hello

# Étapes 13-18
git checkout devel_hello
cat > hello.sh << 'EOF'
#!/bin/bash
# Debut du script
echo "Hello World"
# Fin du script
exit
EOF
./hello.sh
git add hello.sh
git commit -m "Ajout de commentaires"
git push

# Étapes 19-24
git checkout devel_new_hello
cat hello.sh
cat > hello.sh << 'EOF'
#!/bin/bash
val_to_print=$1
echo $val_to_print
exit
EOF
./hello.sh Coucou
git add hello.sh
git commit -m "Passage de la valeur a afficher par argument"
git push

# Étapes 25-30 (conflit signalé par Git, puis résolu)
git checkout devel_hello
git merge devel_new_hello
cat > hello.sh << 'EOF'
#!/bin/bash
# Debut du script
val_to_print=$1
echo $val_to_print
# Fin du script
exit
EOF
git add hello.sh
git commit -m "Merge de devel_new_hello dans devel_hello"
git push

# Étapes 31-39
git checkout -b devel_goodbye
git push --force --set-upstream origin devel_goodbye
cat > main.sh << 'EOF'
#!/bin/bash
./hello.sh "Hello World!"
./hello.sh "Goodbye World!"
exit
EOF
chmod u+x main.sh
cat > hello.sh << 'EOF'
#!/bin/bash
# Debut du script
val_to_print=$1 #get the first argument
echo $val_to_print
# Fin du script
exit
EOF
./main.sh
git add hello.sh main.sh
git commit -m "Ajout du main"
git push

# Étapes 40-42 (merge sans conflit)
git checkout devel_hello
git merge devel_goodbye --no-edit
./main.sh
git push

# Vérification
git log --oneline --graph --all
git status

# Étape 43
cd ..
zip -r TP_GIT_2026.zip TP_GIT_2026
```
