# Ziel
## Big Picture
Fragestellung der Mediziner (Mundlos Gruppe):
Wir haben einen Patienten mit einer bestimmten genetischen Veränderung, die zB eine Krankheit oder eine Behinderung auslöst und wir suchen die SNPs, Indels & SVs, die diese hervorbringen.

Ablauf:
1. Wir suchen diese mit günstigen short Reads (Illumina) -> Tool: ???
2. Filtern allgemein bekannte genetische Variationen heraus und übrig bleiben die eventuellen interessanten Variationen -> Tool: VarFish
3. Falls uns das Ergebnis nicht genügend Informationen liefert, produzieren wir long reads (PacBio) und schicken diese zur Analyse ans MPI -> Manuel Holtgrewe???

Bekannte Probleme: VCF Formate sind nicht einheitlich, je nach Problematik müssen unterschiedliche Folgetools verwendet werden.

Unser Ziel:
Wir wollen ein Tool (iGenVar) erschaffen, dass Medizinern (zb aus der Mundlos Gruppe) die Arbeit erleichtert, indem es den oben beschriebenen Workflow vereinigt.

## Jahres Ziel
Wir wollen einen Prototypen für das obengenante Tool erschaffen und dies in einem Paper vorstellen und veröffentlichen.
ToDo: Was genau, soll dieser Prototyp können?

## 3 Monate Ziel
Unser iGenVar Tool soll einen kompletten Schnitt von Input zu Output bilden. Hierfür genügen die einfachsten Methoden:
- [x] Keine Inputdaten Unterscheidung
- [x] Methoden: CIGAR String analyse & SA tag
- [ ] Cluster: Finde eine einfache Methode um die gefundenen novel adjacencies zu clustern
- [x] Call: only deletions
- [ ] Output: schreibe ein VCF file (ohne exacte Formatierung) aber bereite damit das einführen eines VCF formatters aus SeqAn3 vor.


----
# geplanter Workflow von iGenVar
short / long Reads -> adjacencies list -> cluster (-> sViper) -> call -> VCF

## Input
* short / long Reads (BAM)
* BAI für (Genotyping,) Hyplotyper, SViper

## Methods to create the adjacencies list
* BAM record
    * CIGAR
* read depth: particularly high read depth -> duplication, low -> deletion
* read-pairs: Illumina paired-end reads (lenght between pairs)
* split read
* assembly

## Cluster
Gibt es hier bereits Methoden?

## Call
* Deletions (Prototype)
* Insertions
* ...

## VCF
Wo sich die VCF Formate unterscheiden: Info Feld, 