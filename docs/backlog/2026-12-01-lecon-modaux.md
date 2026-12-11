# Leçon « Modal verbs » reprise — 01/12/2026

Demande du PO : « La leçon de grammaire sur les modaux est un peu trop simple et elle tourne toujours autour de can et
can't, alors qu'il y a une leçon dédiée. »

## Constat
- L'entraînement tire 10 questions **à tour de rôle par type**. Sur les 4 types de la banque, 2 ne contenaient que du
  can (« ___ your sister play chess? → Can », « can / cans / can to ») : environ la moitié des questions portait sur can.
- Le 3e type était mécanique (« She must ___ TV. : watch / watches / to watch »).
- Dans la leçon, les règles d'or et les pièges étaient illustrés avec can.

## Ce qui change
- **Banque d'exercices** (`js/data/lbank.js`, `modals`) : 51 questions en 7 types, à parts presque égales — obligation
  (must, have to, had to, will have to), interdit / pas obligé (mustn't, don't have to), conseil (should, shouldn't),
  possibilité et déduction (might, may, must be, can't be), politesse (could, may, would like, shall), passé et futur
  (could, couldn't, had to, will be able to), forme (pas de -s, pas de to, do avec have to). Can n'apparaît plus que
  dans 2 réponses (can't be, déduction).
- **Leçon** (`js/data/lessons.js`) : règles d'or et pièges sans can ; 2 sections nouvelles, « have to : questions et
  négations » (Do you have to…? / doesn't have to / Did you have to…?) et « Proposer et demander poliment » (Shall I…?,
  Shall we…?, Would you like…?, I'd like, Could you…?) ; shall ajouté au tableau ; renvoi vers la leçon Can / can't.
- Anglais britannique, niveau A2 (5e) avec une section B1 (déduction) déjà présente.
