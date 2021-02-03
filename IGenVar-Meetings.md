# iGenVar Meetings - Summary / memory log

## 13.09.2019
Großes Meeting mit

* Matin Vingron
* Knut Reinert
* Stefan Mundlos

* Verena Heinrich (Postdoc; Abt. Bioinformatik; Vingron Lab)
* Robert Schöpflin (Postdoc; FG Entwicklung & Krankheit; Mundlos/Vingron Lab)
* David Heller (Doktorand; Abt. Bioinformatik; IMPRS-BAC; Vingron Lab) - VC
* Hossein Moeinzadeh (Postdoc; Abt. Bioinformatik; Vingron lab) - VC
* Vera (Wetlab)
* Dr. Malte Spielmann (Gruppenleiter; FG Entwicklung & Krankheit; Spielmann Lab) – Mediziner
* Guiseppe Gallone
* Lydia Buntrock


## 26.10.2020

Zielgruppe: Mundlos-Gruppe (Domäne)
Fragen: Was braucht ihr? Was läuft gut? was läuft momentan nicht gut?

### Aktuelles Vorgehen

* Preiswerte Technologien wie ArrayCGH und Illumina auf allen Samples
* Variant Calling durch Core Facility (Manuel Holtgrewe)
* Filtering durch Core Facility (z.B. VarFish, knowledge filter)
* PacBio-Sequenzierung bei ungelösten Fällen

### Story

Unterschiedliche Sequenziertechnologien

-> Unterschiedliche Tools zum Variant Calling

->-> Großer Aufwand für Variant Calling, Merging und Filtering

-> keine / wenig geteilte Informationen zwischen Technologien/Variant Calling Tools

### Mehr zum Workflow
[[short and long term aims|Aims]]

- Das tool SVIM, entwickelt von David, verfolgt den Ansatz jede durch verschiedene Methoden* gefundene mögliche SV zu analysieren und einer Sorte (DEL, INS, ...) zuzuordnen und diese danach zu clustern.
Im Gegensatz dazu richten sich iGenVar, SVirl und Vaquita nach dem Ansatz, verschiedene mögliche SVs durch verschiedener Methoden* als Breakendpaare zu sammeln und diese `novel anjacencies` diese zu clustern und erst dann zu interpretieren.
- Illumina Reads eignen sich gut für sehr kurze Indels/SVs als auch für besonders lange. PacBio lon reads verwendet man vor allem für den Längenbereich dazwischen.

*)CIGAR string, read depth, read-pairs, split read, assembly

### ToDo:
- [x] Big Picture, zwei Jahres Ziel formulieren (Tool, Paper,...)
- [x] Ein Jahres Ziel formulieren (Protoyp, Paper)
- [x] 3 Monate Ziel formulieren
- [ ] Den Ablauf der Mediziner, ihre Wünsche, Problematiken abklären: Manuel Holtgrewe, Birte Kehr (SVirl), ...

## 5.11.2020
Absprache / Festsetung der ausformulierten [[Ziele|Aims]].

Für eine genauere Übersicht, wollen wir den Workflow mit allen möglichen Methoden etc als Diagramm darstellen.

Wir wollen die einzelnen Bausteine des Workflows möglichst so zusammenbasteln, dass man sie auch wie Bausteine ersetzen kann. Somit können wir auch verschiedene Methoden ausprobieren. Außerdem wollen wir damit versuchen bereits vorhandene Methoden mit möglichst wenig Aufand übernehmen zu können (zb von [Vaquita](https://github.com/seqan/vaquita), [Vaquita-LR](https://github.com/joshuak94/vaquita-LR) und  [SViper](https://github.com/smehringer/SViper)).

Zum Thema Formate:
- für uns ist ersteinmal nur VCF als Format interessant. 
- Evtl mal mit der Entscheidung zwischen VCF 4.3 und 4.2 auseinandersetzen (4.4 ist inzwischen auch in dern Entwicklung)

### ToDo:
- [ ] Meetings organisieren, um den Ablauf der Mediziner, ihre Wünsche, Problematiken abklären: Manuel Holtgrewe, Birte Kehr (SVirl), ...
- [ ] Fragen für diese Meetings vorbereiten
- [ ] Das Clustering von Vaquita nachlesen und vergleichen.
- [ ] Workflow grafisch darstellen, zb mit draw io

## 03.02.2021
Meeting mit Birte Kehr

Long Reads Hifi und Nanopoore, weniger PacBio?

Im Klinikalltag sind Long Reads momentan noch kein Thema.
Es existieren eher Trio Daten als Long Reads zu einem Patienten.
Wäre allerdings ein Tool verfügbar, dass alles kann (d.h. SNP, SV, CNV, Genotyping) dann könnte sich dadurch auch die Verwendung von Long Reads integrieren.
Größte Problematiken: Das einlesen der Daten dauert. D.h. muss man mehrere Tools verwenden für die Analyse von Patientendaten, gibt es einen enormen Zeitverbrauch. Würde ein Tool dies zusammenfassen und die BAM files auch nur einmal einlesen, wäre dies ein Gewinn.

Ohne Genotyping sind die Daten für den Klinikalltag nicht gut genug. Das Genotyping ist wichtiger als genauere Breakpoints. Im Forschungsalltag sind Breakpoints interessanter.

GATK hat ein Format entwickelt: GVCF

Um unser Tool zu vergleichen besser auf Genotype quality setzen (basiert auf einer Genotype likelihood, die von einem Alignmentscore berechnet wird).
Transmission Rate 50%...
Dazu PopIns, PopDel Methoden ansehen.

SNP Calling: GATK, Graphtyper, DeepVariant (Google)

SVirl wurde nicht weiterentwickelt, könnte noch kommen, aber unwahrscheinlich. Gerne in iGenVar einfließen lassen.

Ein guter SV Caller muss einen guten Aligner benutzen, da von dem Alignment das meiste abhängt. Neue Aligner: Dragon.

### ToDos:
- Modularisierung von dem was wir haben -> Schnittstellen festlegen, wie sehen die Daten an den Schnittstellen aus?
- Vaquita einbauen (möglichst modular), Josh fragen was schon SeqAn3 unterstützt.
- Clustering einbauen
- Benchmarking einbauen