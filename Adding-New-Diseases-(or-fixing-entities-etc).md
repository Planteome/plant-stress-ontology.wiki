# Find the correct TSV: 
- path: ~GitHub/plant-stress-ontology/src/patterns/data/default/

## For plant diseases:
* disease.tsv - for upper level categorical classes
* cassava_disease.tsv
* disease_grape.tsv
* disease_maize.tsv
* disease_potato.tsv
* disease_rice.tsv
* disease_wheat.tsv

## For animal damage:
* animaldamage.tsv - for upper level categorical classes
* animaldamage_cassava.tsv
* animaldamage_grape.tsv
* animaldamage_maize.tsv
* animaldamage_potato.tsv
* animaldamage_rice.tsv
* animaldamage_wheat.tsv



# To add diseases/damage, following the tsv template:
- Can have more than one pathogen, plant structure and synonym, add pipe to separate
* defined_class	(assigned PSO:ID- see PSO Numberspaces)
* disease (name)
* pathogen (e.g. NCBITaxon:ID|NCBITaxon:ID)
* host (NCBITaxon:ID)
* plantstructure (PO:ID from plant structure branch, >1 separate with pipe eg. PO:ID|PO:ID)
* synonyms (separate with a pipe character) 
* altid (PDO ID?)
* orcid	(of curator or name)
* source (dbxref to PubMed, DOI, APSNet, etc)
* comment (free text)

# To add animal damages, follow the tsv template:
- Can have more than one pathogen, plant structure and synonym, add pipe to separate
* defined_class	(assigned PSO:ID- see PSO Numberspaces)
* disease (name)
* pathogen (e.g. NCBITaxon:ID|NCBITaxon:ID)
* host (NCBITaxon:ID)
* plantstructure (PO:ID from plant structure branch, >1 separate with pipe eg. PO:ID|PO:ID)