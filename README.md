## Source Code

You will find the **commented source code** as well as execution examples directly in the **notebook** provided with this project.  
The integrated comments make it easier to understand each step and to reuse the code.  

You will also find the **prompts written using this workflow**, which helps follow the underlying logic and easily reproduce the results.  

### Fig1: Workflow for prompt improvements guided by indicators
<img src="img/Benchmark.png" alt="hmark" width="50%">

### Quality indicators and criteria

#### Taux de conformité au "Facile A Lire et à Comprendre" (FALC, cf. [Wikipedia](https://fr.wikipedia.org/wiki/Facile_%C3%A0_lire_et_%C3%A0_comprendre)) adapté au téléphone

| **Indicateurs de qualité** | **Critères** |
|-----------------------------|--------------|
| Connaissance du public « cible » | Qui utilisera les informations ? Quels sont ses besoins pour la comprendre ? |
| Langage approprié | Correspondant le mieux au public-cible (ex. pas de langage enfantin pour des adultes et inversement). |
| Clarté du sujet | S’assurer que le public-cible comprenne bien le sujet (⇒ expliquer clairement le sujet et les concepts ou mots difficiles). |
| Implication des personnes handicapées intellectuelles | Qu’en dire ? Où et quand publier l’information et de quelle manière ? Vérifier que les informations soient réellement faciles à comprendre. |
| Mots simples et précis | Attention aux pronoms (« je », « lui », « il »). En cas de doute, remplacer par le nom de la personne ou de la chose en question. |
| **Éviter les concepts difficiles** | Ou les expliquer clairement dans la conversation. |
| Exemples du quotidien | Donner des exemples pris dans la vie de tous les jours. |
| Vocabulaire constant | Utiliser le même mot pour parler de la même chose tout au long de la conversation. |
| Pas de métaphores | Car difficiles à comprendre (elles ne signifient pas littéralement ce qui est dit/écrit). |
| Mots familiers | Pas de mots d’une langue étrangère (sauf si très connus). |
| Pas d’initiales, ni acronymes | Préférer le mot en entier ou expliquer les initiales si elles sont utiles. |
| Nombres simplifiés | Éviter pourcentages ou grands nombres difficiles à comprendre → préférer des mots communs (« beaucoup », « 2 » par exemple). |
| **Phrases courtes** | Idéalement une phrase par ligne. Si deux lignes, couper là où l’on prendrait une respiration à l’oral. |
| Adresse directe | Utiliser « vous » (ou « tu » pour les enfants). |
| Formulations positives | Préférer « Vous devriez rester jusqu’à la fin » plutôt que « Vous devez rester sinon... ». |
| **1 à 2 phrases maximum** | Dans la réponse de l’assistant par prise de parole. |
| Informations ordonnées | Dans un ordre facile à comprendre et suivre. |
| Groupe d’informations | Réunir les éléments sur le même sujet. |
| Répétitions utiles | Répéter les infos importantes (et expliquer plusieurs fois les mots difficiles). |
| **Seulement informations utiles** | Ne donner que les infos utiles ou importantes. |

---

#### CSAT (Customer Satisfaction Score)

- Le citoyen donne une note sur une échelle de **1 à 10**.

---

#### Nombre de conversations surprenantes

- **« Oui »** si :  
  - Non-respect du prompt  
  - Changement brusque ou injustifié de langue  
  - Réponse pas en rapport avec la question  
  - Réponse absurde, illogique, bizarre ou étrange  

- **« Non »** sinon


### Acknowledgment

We thank **[AFD - Agence Française de Développement](https://www.afd.fr/fr/accueil)** for their generous sponsorship.

![AFD Logo](img/logo_AFD.png)

If you'd like to sponsor us, please get in **[touch](mailto:jude.kaisens.data@gmail.com)**.

