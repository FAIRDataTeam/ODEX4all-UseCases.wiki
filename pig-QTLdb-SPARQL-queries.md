### Query #1: Distribution of QTLs across pig chromosomes
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
SELECT
   REPLACE(str(?chr), '.+/', '') AS ?chr
   COUNT(DISTINCT ?qtl) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 .
   ?qtl obo:SO_part_of ?chr .
}
GROUP BY ?chr ORDER BY DESC(?n);
```
### Query #2: Distribution of trait-associated QTLs across pig chromosomes
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
SELECT
   REPLACE(str(?chr), '.+/', '') AS ?chr
   COUNT(DISTINCT ?qtl) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:SO_part_of ?chr ;
      obo:RO_0002610 ?trait .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
GROUP BY ?chr ORDER BY DESC(?n);
```