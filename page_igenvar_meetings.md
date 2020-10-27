# iGenVar Meetings - Summary / memory log

## 13.09.2019
Großes Meeting mit

* Matin Vingron
* Knut Reinert
* Stefan Mundlos

* Dr. Verena Heinrich (Postdoc; Abt. Bioinformatik; Vingron Lab)
* Robert Schöpflin (FG Entwicklung & Krankheit; Mundlos Lab)
* David Heller (Doktorand; Abt. Bioinformatik; IMPRS-BAC; Vingron Lab) - VC
* Hossein Moeinzadeh (PhD student; Dept. of Computational Molecular Biology; Vingron lab) - VC
* Vera (Wetlab)
* Dr. Malte Spielmann (Gruppenleiter; FG Entwicklung & Krankheit; Spielmann Lab) – Mediziner
* Guiseppes
* Lydia Buntrock


## 26.10.2020

Zielgruppe: Mundlos Gruppe (Domäne) Was bracuht ihr? Was läuft gut, was läuft momentan nicht gut?
* VarFish: knowlege filter
* PacBio -> samples fehlender Varianten

Story:

unterschiedl. sequencen -> unterschiedl. Tools -> unterschiedl. Analysen -> unterschiedl. Aufwand

unterschiedl. sequencen -> keine / wenig geteilte Infos

Mehr zum Workflow: [[short and long term aims|page_aims]]

- Das tool SVim, entwickelt von David, verfolgt den Ansatz jede durch verschiedene Methoden* gefundene mögliche SV zu analysieren und einer Sorte (DEL, INS, ...) zuzuordnen und diese danach zu clustern.
Im Gegensatz dazu richten sich iGenVar, SVirl und Vaquita nach dem Ansatz, verschiedene mögliche SVs durch verschiedener Methoden* als Breakendpaare zu sammeln und diese `novel anjacencies` diese zu clustern und erst dann zu interpretieren.
- Illumina Reads eignen sich gut für sehr kurze Indels/SVs als auch für besonders lange. PacBio lon reads verwendet man vor allem für den Längenbereich dazwischen.

*)CIGAR string, read depth, read-pairs, split read, assembly

### ToDo:
- [ ] Big Picture, zwei Jahres Ziel formulieren (Tool, Paper,...)
- [ ] Ein Jahres Ziel formulieren (Protoyp, Paper)
- [ ] 3 Monate Ziel formulieren
- [ ] Den Ablauf der Mediziner, ihre Wünsche, Problematiken abklären: Manuel Holtgrewe, Birte Kehr (SVirl), ...