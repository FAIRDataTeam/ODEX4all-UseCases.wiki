### Preliminary cross verification of Yeast Genes for Butanol tolerance to get a rough estimate on the number of genes present for this phenotype. Butanol tolerance is defined at various levels of sensitivity within SGD database !

#### Phenotype data file was downloaded from http://downloads.yeastgenome.org/curation/literature/phenotype_data.tab
### 

###### Step 1 : Downloaded data had 14 columns and 140611 rows (Please see the Readme file in the link above)

###### Step 2 : The word "butanol" was searched in all columns and was found only in columns Chemical (11), Condition (12), Details (13)

###### Step 3 : In total 122 rows were identified that had this word in them. This file is [Butanol Tolerance ](https://github.com/DTL-FAIRData/ODEX4all-UseCases/blob/master/scripts/EKP/DSM/phenotype_data_butanol_tolerance.csv) present in the code base of DSM folder.

###### Step 4 : Of this 122 rows: 
                118 had unique SGD_ID
                107 had unique Gene_names
                118 had unique Feature_names

###### Step 5 : Further checks from this paper where 35 genes were observed for specific strains of yeast
https://biotechnologyforbiofuels.biomedcentral.com/articles/10.1186/1754-6834-6-48.
These 35 genes are within the subset of these 107 gene list.


###### Summary : This is by no means a very thorough approach but a rough estimate on the numbers we may expect. It would be interesting to see how EKP behaves based on this crude observation. We do have other relevant information associated with this phenotype.


                
### Identifying concept id that are common in between terms "resistance to chemicals" and "butanol"

#### resistance to chemicals

                           Id EKP_Concept_Id                                      name
    1 resistance to chemicals          41742                         social resistance
    2 resistance to chemicals         640662                   tonga (geographic area)
    3 resistance to chemicals         702742                                      togo
    4 resistance to chemicals         831196 tryptophan 2,3-dioxygenase (homo sapiens)
    5 resistance to chemicals        1226570                          toxicity aspects
    6 resistance to chemicals        2862982                        resistance process
    7 resistance to chemicals        3079548                                  t0 stage
    8 resistance to chemicals        3449311            resistance (psychotherapeutic)
    9 resistance to chemicals        3461869                                 chemicals

#### butanol

           Id EKP_Concept_Id      name
    1 butanol         588040 1-butanol
    2 butanol        5225634  butanols
 