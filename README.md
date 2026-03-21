# LAB-5-Reverse-Engineering-de-UnCrackable-Level-2
Étape 1 — Installer et lancer l’APK
<img width="1344" height="339" alt="image" src="https://github.com/user-attachments/assets/1c4219b8-5ad2-4057-a339-6205138e8ee5" />
L’objectif est de me forcer à adopter une méthodologie de boîte noire. Avant d’ouvrir le capot (le code), je dois identifier précisément le comportement attendu. Cette observation visuelle constitue la base de ma future stratégie d’attaque : je sais maintenant quel élément intercepter (le texte saisi) et quel événement surveiller (le clic sur le bouton).
Étape 2 — Tester quelques valeurs incorrectes
<img width="345" height="734" alt="image" src="https://github.com/user-attachments/assets/43b75502-6f7b-4fa6-bcba-9edb1b381fd9" />
Étape 3 — Décompiler l’APK avec JADX
L'objectif de cette étape est d'analyser le code source Java de l'application (via JADX) pour identifier les mécanismes de protection et localiser précisément où la vérification du secret est effectuée.
1. Identification du Point d'Entrée (MainActivity)
En ouvrant l'APK dans JADX, j'ai localisé la classe principale sg.vantagepoint.uncrackable2.MainActivity.
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/e62c6a6e-f3a9-4216-ae07-9b38ac911ba6" />
Étape 4 — Repérer l’appel de validation dans MainActivity
La vérification ne se fait pas directement dans MainActivity.
Elle est déléguée à une autre classe.
Cela montre que :
-l’interface récupère seulement la donnée
-la logique de validation se trouve ailleurs
Étape 5 — Identifier la classe qui effectue la vérification
on a la bibliothèque native : System.loadLibrary("foo");
et la méthode native : private native boolean bar(String s);
Cette classe sert de pont entre le code Java et le code natif :
-Java appelle la méthode a()
-a() appelle la méthode native bar()
-bar() exécute du code dans la bibliothèque foo
<img width="820" height="491" alt="image" src="https://github.com/user-attachments/assets/cb8343ab-6f8e-46e0-851c-1e2c4a393630" />
Étape 6 — Extraire le contenu de l’APK
apres l'extraction du contenue de l'apk :
<img width="1663" height="564" alt="image" src="https://github.com/user-attachments/assets/dbcbd258-e602-4168-b7d5-42d7c9495a47" />
<img width="1677" height="382" alt="image" src="https://github.com/user-attachments/assets/0efcf36c-c4f7-45cc-b887-083e79ae9798" />
Étape 7 — Importer libfoo.so dans Ghidra :
<img width="1214" height="760" alt="image" src="https://github.com/user-attachments/assets/7cea5280-7b7c-4229-b39d-c86581c09ff9" />





