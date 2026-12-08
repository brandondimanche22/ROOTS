# Consignes pour chaque passage automatique

Ce dépôt contient l'application ROOTS : une application, entièrement à l'écrit, pour apprendre les langues d'Afrique, du Maghreb et les créoles. Elle est publiée automatiquement sur Vercel à chaque commit sur `main`.

## Structure
- `index.html` : l'application. Ne pas la modifier pendant un passage de contenu, sauf bug bloquant.
- `content/langues.json` : liste des langues. `fichier` vaut `null` tant qu'une langue n'a pas de leçons, sinon le nom de son fichier, par exemple `"lingala.json"`.
- `content/<langue>.json` : la langue et ses 4 niveaux (Découverte, Débutant, Intermédiaire, Avancé), sur le modèle de `content/lingala.json`. `fichier` vaut `null` pour un niveau sans leçon, sinon par exemple `"lingala/decouverte.json"`. Noms de fichiers : minuscules, sans accents ni espaces (ex. `arabe-marocain.json`, `creole-haitien.json`).
- Anecdotes du jour : dans `content/<langue>.json`, un champ `"anecdotes": [["Pays", "Une phrase vérifiée sur le pays, sa culture ou la langue"], ...]` (3 à 6 anecdotes, sources fiables, une idée par anecdote). Le wolof et le lingala ont déjà les leurs dans `index.html`.
- `content/<langue>/<niveau>.json` : `{ "niveau": "...", "lecons": [ ... ] }`.
- `PROGRAMME.md` : le programme des 120 leçons, l'avancement et l'ordre de production.
- `JOURNAL.md` : le compte rendu de chaque passage, le plus récent en haut.

## Format d'une leçon
```json
{
 "id": 16,
 "title": "L'alphabet et la prononciation",
 "goal": "Ce qu'on saura faire à la fin, en une ligne",
 "note": "Un « bon à savoir » culturel ou grammatical, 1 à 2 phrases",
 "words": [["mot ou phrase dans la langue", "prononciation en syllabes françaises", "traduction française"]],
 "ex": [ "... 3 à 5 exercices rédigés ..." ]
}
```
- 6 à 10 entrées dans `words`. L'application génère seule 5 questions de vocabulaire et un exercice « associer » à partir de `words`.
- Exercices possibles dans `ex` :
  - `{"t":"qcm","q":"…","o":["A","B","C"],"a":0,"why":"…"}` (ajouter `"case":1` pour un cas pratique de la vie réelle) ;
  - `{"t":"fill","q":"… ___ …","a":["réponse"],"why":"…"}` ;
  - `{"t":"order","q":"Écris « … »","w":["mots","mélangés"],"a":"phrase dans l'ordre","why":"…"}` (les mots de `w` doivent être exactement ceux de `a`) ;
  - `{"t":"write","q":"Traduis : « … »","a":["réponse"],"why":"…"}`.
- Chaque leçon contient au moins un cas pratique (`"case":1`).
- Un bilan s'écrit `{"id":15,"title":"Bilan…","goal":"…","review":true,"note":"","words":[],"ex":[]}` : l'application le génère à partir des leçons précédentes.
- Les `id` se suivent dans une langue : 1 à 30 Découverte, 31 à 60 Débutant, etc.
- Pour une langue qui s'écrit dans un autre alphabet (arabe littéraire, amharique) : mettre l'écriture d'origine et la translittération dans le premier champ, par exemple `"مرحبا (marhaban)"`.

## Règle de fiabilité (non négociable)
- Chaque mot ou phrase doit être confirmé par au moins deux sources indépendantes trouvées sur le web. Privilégier les universités (Boston University African Language Program, Inalco, universités africaines), les dictionnaires reconnus, les organismes officiels de la langue et le Wiktionnaire.
- Utiliser l'orthographe officielle de la langue quand elle existe.
- En cas de doute ou de désaccord entre sources : ne pas mettre le mot.
- Pas de paroles de chansons, pas de textes protégés.
- Noter les sources principales de chaque passage dans `JOURNAL.md`.

## Déroulé d'un passage
1. Lire `PROGRAMME.md`, le haut de `JOURNAL.md` et les fichiers de la langue en cours pour savoir où on en est.
2. Écrire les 10 leçons suivantes de l'ordre de production, avec recherche et vérification.
3. Vérifier que chaque JSON est valide, que chaque `qcm` a un indice `a` qui existe dans `o`, et que chaque `order` contient exactement les mots de sa réponse.
4. Mettre à jour `content/langues.json`, `content/<langue>.json` et l'avancement de `PROGRAMME.md`.
5. Ajouter en haut de `JOURNAL.md` : la date, les leçons ajoutées, le nombre total de leçons par langue, les sources.
6. Tout publier en un seul commit sur `main`.
