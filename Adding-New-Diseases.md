# Find the correct TSV: 
- path: ~GitHub/plant-stress-ontology/src/patterns/data/default/
## For plant diseases:
* disease.tsv - for upper level categorical classes
* disease_cassava.tsv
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
* defined_class	(assigned PSO:ID- see PSO Numberspaces)
* disease (name)
* pathogen (e.g. NCBI TaxonID|NCBI TaxonID )
* host (NCBI TaxonID)
* plantstructure (PO ID, can be more than 1, add pipe)
* synonyms (separate with a pipe character) 
* altid (PDO ID?)
* orcid	(of curator)
* source (PubMed, DOI etc)
* comment (free text)


