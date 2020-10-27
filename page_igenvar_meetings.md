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

Story: unterschiedl. sequencen -> unterschiedl. Tools -> unterschiedl. Analysen -> unterschiedl. Aufwand

                              |-> keine / wenig geteilte Infos


### Workflow
short / long Reads -> adjacencies list -> cluster (-> sViper) -> call -> VCF

#### Input
* short / long Reads (BAM)
* BAI für (Genotyping,) Hyplotyper, SViper

#### Methods to create the adjacencies list
* BAM record
    * CIGAR
* read depth: particularly high read depth -> duplication, low -> deletion
* read-pairs: Illumina paired-end reads (lenght between pairs)
* split read
* assembly

#### Cluster
Gibt es hier bereits Methoden?

#### Call
* Deletions (Prototype)
* Insertions
* ...

#### VCF
Wo sich die VCF Formate unterscheiden: Info Feld, 

### ToDo:
- [ ] Big Picture, zwei Jahres Ziel formulieren (Tool, Paper,...)
- [ ] Ein Jahres Ziel formulieren (Protoyp, Paper)
- [ ] 3 Monate Ziel formulieren
- [ ] Meeting für nächste Woche organisieren: Ziele Knut vorstellen
- [ ] Den Ablauf der Mediziner, ihre Wünsche, Problematiken abklären: Manuel Holtgrewe, Birte Kehr (SVirl), ...

### Ziel
#### Big Picture
Fragestellung der Mediziner (Mundlos Gruppe):
Wir haben einen Patienten mit einer bestimmten genetischen Veränderung, die zB eine Krankheit oder eine Behinderung auslöst und wir suchen die SNPs, Indels & SVs, die diese hervorbringen.

Ablauf:
1. Wir suchen diese mit günstigen short Reads (Illumina) -> Tool: ???
2. Filtern allgemein bekannte genetische Variationen heraus und übrig bleiben die eventuellen interessanten Variationen -> Tool: VarFish
3. Falls uns das Ergebnis nicht genügend Informationen liefert, produzieren wir long reads (PacBio) und schicken diese zur Analyse ans MPI -> Manuel Holtgrewe???

Bekannte Probleme: VCF Formate sind nicht einheitlich, je nach Problematik müssen unterschiedliche Folgetools verwendet werden.

Unser Ziel:
Wir wollen ein Tool (iGenVar) erschaffen, dass Medizinern (zb aus der Mundlos Gruppe) die Arbeit erleichtert, indem es den oben beschriebenen Workflow vereinigt.

#### Jahres Ziel
Wir wollen einen Prototypen für das obengenante Tool erschaffen und dies in einem Paper vorstellen und veröffentlichen.
ToDo: Was genau, soll dieser Prototyp können?

#### 3 Monate Ziel
Unser iGenVar Tool soll einen kompletten Schnitt von Input zu Output bilden. Hierfür genügen die einfachsten Methoden:
- [x] Keine Inputdaten Unterscheidung
- [x] Methoden: CIGAR String analyse & SA tag
- [ ] Cluster: Finde eine einfache Methode um die gefundenen novel adjacencies zu clustern
- [x] Call: only deletions
- [ ] Output: schreibe ein VCF file (ohne exacte Formatierung) aber bereite damit das einführen eines VCF formatters aus SeqAn3 vor.