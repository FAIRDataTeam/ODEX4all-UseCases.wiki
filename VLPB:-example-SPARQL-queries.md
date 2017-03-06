**Namespace prefixes**
* some boilerplate (e.g. check [prefix.cc](http://prefix.cc/) lookup service)
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
```

* domain-specific
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX pubmed: <http://identifiers.org/pubmed/>
PREFIX faldo: <http://biohackathon.org/resource/faldo#>
PREFIX prosite: <http://purl.uniprot.org/prosite/>
PREFIX prints: <http://purl.uniprot.org/prints/>
PREFIX pirsf: <http://purl.uniprot.org/pirsf/>
PREFIX superfamily: <http://purl.uniprot.org/supfam/>
PREFIX tigrfam: <http://purl.uniprot.org/tigrfams/>
PREFIX pfam: <http://purl.uniprot.org/pfam/>
PREFIX smart: <http://purl.uniprot.org/smart/>
PREFIX ensembl: <http://rdf.ebi.ac.uk/resource/ensembl/>
PREFIX transcript: <http://rdf.ebi.ac.uk/resource/ensembl.transcript/>
PREFIX protein: <http://rdf.ebi.ac.uk/resource/ensembl.protein/>
PREFIX exon: <http://rdf.ebi.ac.uk/resource/ensembl.exon/>
PREFIX term: <http://rdf.ebi.ac.uk/terms/ensembl/>
PREFIX taxon: <http://identifiers.org/taxonomy/>
```

**1. Count genomic features in the (wild) tomato genome from the SGN and EnsemblPlants databases.**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
SELECT
   str(?feature_name) AS ?feature_name
   ?feature_id
   COUNT(*) AS ?n
WHERE {
   GRAPH <http://solgenomics.net/genome/Solanum_lycopersicum> {
   # http://solgenomics.net/genome/Solanum_pennellii
   # http://plants.ensembl.org/Solanum_lycopersicum                             
      ?ft a ?feature_type .
      FILTER regex(?feature_type, obo:SO_) .
      BIND(concat('[', replace(replace(str(?feature_type), '.+\\/', ''), '_', ':'), '](', ?feature_type, ')') AS ?feature_id)
   }
   GRAPH <http://purl.obolibrary.org/obo/so.owl> {
      ?feature_type rdfs:label ?feature_name
   }
}
GROUP BY ?feature_name ?feature_id
ORDER BY DESC(?n)
```

_Solanum lycopersicum_ (SGN)

|feature_name|feature_id|n
|------------|----------|---
|exon|[SO:0000147](http://purl.obolibrary.org/obo/SO_0000147)|160001
|CDS|[SO:0000316](http://purl.obolibrary.org/obo/SO_0000316)|157233
|intron|[SO:0000188](http://purl.obolibrary.org/obo/SO_0000188)|125276
|protein_coding_gene|[SO:0001217](http://purl.obolibrary.org/obo/SO_0001217)|34725
|protein_coding_primary_transcript|[SO:0000120](http://purl.obolibrary.org/obo/SO_0000120)|34725
|genetic_marker|[SO:0001645](http://purl.obolibrary.org/obo/SO_0001645)|30718
|three_prime_UTR|[SO:0000205](http://purl.obolibrary.org/obo/SO_0000205)|15343
|five_prime_UTR|[SO:0000204](http://purl.obolibrary.org/obo/SO_0000204)|13548
|chromosome|[SO:0000340](http://purl.obolibrary.org/obo/SO_0000340)|13
|genome|[SO:0001026](http://purl.obolibrary.org/obo/SO_0001026)|1

***

_Solanum pennellii_ (SGN)

|feature_name|feature_id|n
|------------|----------|---
|exon|[SO:0000147](http://purl.obolibrary.org/obo/SO_0000147)|278874
|CDS|[SO:0000316](http://purl.obolibrary.org/obo/SO_0000316)|252950
|intron|[SO:0000188](http://purl.obolibrary.org/obo/SO_0000188)|204027
|protein_coding_primary_transcript|[SO:0000120](http://purl.obolibrary.org/obo/SO_0000120)|48923
|protein_coding_gene|[SO:0001217](http://purl.obolibrary.org/obo/SO_0001217)|44965
|genetic_marker|[SO:0001645](http://purl.obolibrary.org/obo/SO_0001645)|2225
|chromosome|[SO:0000340](http://purl.obolibrary.org/obo/SO_0000340)|13
|genome|[SO:0001026](http://purl.obolibrary.org/obo/SO_0001026)|1

***

_Solanum lycopersicum_ (EnsemblPlants)

|feature_name|feature_id|n
|------------|----------|---
|exon|[SO:0000147](http://purl.obolibrary.org/obo/SO_0000147)|162535
|protein_coding_primary_transcript|[SO:0000120](http://purl.obolibrary.org/obo/SO_0000120)|34725
|protein_coding_gene|[SO:0001217](http://purl.obolibrary.org/obo/SO_0001217)|33785
|miRNA|[SO:0000276](http://purl.obolibrary.org/obo/SO_0000276)|3153
|miRNA_gene|[SO:0001265](http://purl.obolibrary.org/obo/SO_0001265)|3153
|tRNA_gene|[SO:0001272](http://purl.obolibrary.org/obo/SO_0001272)|908
|snoRNA|[SO:0000275](http://purl.obolibrary.org/obo/SO_0000275)|390
|snoRNA_gene|[SO:0001267](http://purl.obolibrary.org/obo/SO_0001267)|390
|snRNA_gene|[SO:0001268](http://purl.obolibrary.org/obo/SO_0001268)|255
|snRNA|[SO:0000274](http://purl.obolibrary.org/obo/SO_0000274)|255
|rRNA|[SO:0000252](http://purl.obolibrary.org/obo/SO_0000252)|94
|rRNA_gene|[SO:0001637](http://purl.obolibrary.org/obo/SO_0001637)|94
|pseudogenic_tRNA|[SO:0000778](http://purl.obolibrary.org/obo/SO_0000778)|76
|chromosome|[SO:0000340](http://purl.obolibrary.org/obo/SO_0000340)|13
|RNA|[SO:0000356](http://purl.obolibrary.org/obo/SO_0000356)|2

Note: Chromosome counts include chr.00 (pseudomolecule).

**2. Count protein accessions in the tomato proteome from the UniProt database.**
```
PREFIX uniprot: <http://purl.uniprot.org/core/>
SELECT
   COUNT(*) AS ?n
FROM <http://www.uniprot.org/proteomes/Solanum_lycopersicum>
WHERE { ?s a uniprot:Protein }
```

|n
|---
|33952

**3. Count triples using the i) search phrase `fruit ripening`, ii) bag-of-words `fruit AND ripening` or iii) term `fruit*` across all RDF graphs in SGN-LD.**
```
SELECT COUNT(*)
WHERE {
   graph ?g {
      ?s ?p ?o .
      ?o bif:contains '"fruit ripening"'
      # '( fruit AND ripening )'
      # '"fruit ripening"'
   }
}
```

|n
|---
|72

|n
|---
|97

|n
|---
|738

**4. List UniProt accessions/IDs annotated with GO terms containing bag-of-words `fruit AND ripening`**
```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX uniprot: <http://purl.uniprot.org/core/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX go: <http://www.geneontology.org/formats/oboInOwl#>

SELECT
   concat('[', ?uniprot_acc, '](', ?prot, ')') AS ?uniprot_acc
   concat('[', ?uniprot_id, '](', ?prot, ')') AS ?uniprot_id
   concat('[', ?go_id, '](', ?go, ')') AS ?go_id
   str(?go_term) AS ?go_term
   str(?go_cat) AS ?go_cat
WHERE {
   GRAPH <http://www.uniprot.org/proteomes/Solanum_lycopersicum> {
      ?prot uniprot:classifiedWith ?go
   }
   GRAPH <http://plants.ensembl.org/Solanum_lycopersicum> {
      ?prot dc:identifier ?uniprot_acc ;
          rdfs:label ?uniprot_id
   }
   GRAPH <http://purl.obolibrary.org/obo/go.owl> {
      ?go ?p ?o ;
         rdfs:label ?go_term ;
         go:id ?go_id ;
         go:hasOBONamespace ?go_cat .
      ?o bif:contains '( fruit AND ripening )' .
      FILTER regex(?go, obo:GO_)
   }
}
```

|uniprot_acc|uniprot_id|go_id|go_term|go_cat
|-----------|----------|-----|-------|---
|[P09607](http://purl.uniprot.org/uniprot/P09607)|[PME21_SOLLC](http://purl.uniprot.org/uniprot/P09607)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[P09607](http://purl.uniprot.org/uniprot/P09607)|[PME21_SOLLC](http://purl.uniprot.org/uniprot/P09607)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[K4B7V4](http://purl.uniprot.org/uniprot/K4B7V4)|[K4B7V4_SOLLC](http://purl.uniprot.org/uniprot/K4B7V4)|[GO:0010602](http://purl.obolibrary.org/obo/GO_0010602)|regulation of 1-aminocyclopropane-1-carboxylate metabolic process|biological_process
|[P14280](http://purl.uniprot.org/uniprot/P14280)|[PME1_SOLLC](http://purl.uniprot.org/uniprot/P14280)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[P14280](http://purl.uniprot.org/uniprot/P14280)|[PME1_SOLLC](http://purl.uniprot.org/uniprot/P14280)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[P18485](http://purl.uniprot.org/uniprot/P18485)|[1A12_SOLLC](http://purl.uniprot.org/uniprot/P18485)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[P18485](http://purl.uniprot.org/uniprot/P18485)|[1A12_SOLLC](http://purl.uniprot.org/uniprot/P18485)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[P24157](http://purl.uniprot.org/uniprot/P24157)|[ACCO4_SOLLC](http://purl.uniprot.org/uniprot/P24157)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[P24157](http://purl.uniprot.org/uniprot/P24157)|[ACCO4_SOLLC](http://purl.uniprot.org/uniprot/P24157)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[P05116](http://purl.uniprot.org/uniprot/P05116)|[ACCO1_SOLLC](http://purl.uniprot.org/uniprot/P05116)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[P05116](http://purl.uniprot.org/uniprot/P05116)|[ACCO1_SOLLC](http://purl.uniprot.org/uniprot/P05116)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[P05117](http://purl.uniprot.org/uniprot/P05117)|[PGLR_SOLLC](http://purl.uniprot.org/uniprot/P05117)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[P05117](http://purl.uniprot.org/uniprot/P05117)|[PGLR_SOLLC](http://purl.uniprot.org/uniprot/P05117)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[Q40161](http://purl.uniprot.org/uniprot/Q40161)|[GP1_SOLLC](http://purl.uniprot.org/uniprot/Q40161)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[Q40161](http://purl.uniprot.org/uniprot/Q40161)|[GP1_SOLLC](http://purl.uniprot.org/uniprot/Q40161)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[P10967](http://purl.uniprot.org/uniprot/P10967)|[ACCH3_SOLLC](http://purl.uniprot.org/uniprot/P10967)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[P10967](http://purl.uniprot.org/uniprot/P10967)|[ACCH3_SOLLC](http://purl.uniprot.org/uniprot/P10967)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[Q42881](http://purl.uniprot.org/uniprot/Q42881)|[1A13_SOLLC](http://purl.uniprot.org/uniprot/Q42881)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process
|[Q42881](http://purl.uniprot.org/uniprot/Q42881)|[1A13_SOLLC](http://purl.uniprot.org/uniprot/Q42881)|[GO:0009835](http://purl.obolibrary.org/obo/GO_0009835)|fruit ripening|biological_process