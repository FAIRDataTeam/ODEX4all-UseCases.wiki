
# Concept search to fetch unique identifiers
# We used the following Yeast genes to check for their existance in EKP
query example (POST /external/concepts/search) : { "queryString": "term:'snx4'", "searchType": "STRING" } 

* snx4 (saccharomyces cerevisiae s288c) -- Found for humans
* pro2 (saccharomyces cerevisiae s288c) -- Not found
* ylr224w (saccharomyces cerevisiae s288c) :+1:  
* mse1 (saccharomyces cerevisiae s288c) -- Found for humans
* mpc1 (saccharomyces cerevisiae s288c) -- Found for humans
* fum1 (saccharomyces cerevisiae s288c) -- Not found
* vma22 (saccharomyces cerevisiae s288c) -- Not found 
* msn2 (saccharomyces cerevisiae s288c) -- Not found
* dog1 (saccharomyces cerevisiae s288c) -- Found for humans
* ino1 (saccharomyces cerevisiae s288c) -- Found for humans
* rtg1 (saccharomyces cerevisiae s288c) -- Not found
* adp1 (saccharomyces cerevisiae s288c) -- Not found
* ump1 (saccharomyces cerevisiae s288c) -- Found for humans
* rpn4 (saccharomyces cerevisiae s288c) -- Found for humans
* hsp60 (saccharomyces cerevisiae s288c) -- Found for humans and rats
* hal1 (saccharomyces cerevisiae s288c) -- Not found


# Test for another set of identifiers

* s000004214 👍 
* s000005850 👍 
* s000003573 👍 
* s000004640 👍 
* s000001086 👍 
* s000005393 👍 
* s000003048 👍 
* s000001102 👍 
* s000003689 👍 
* s000005428 👍 
* s000000604 👍 
* s000000377 👍 
* s000002178 👍 
* s000004249 👍 
* s000006209 👍 

# Test for queries
 { "queryString": "term:'egfr'", "searchType": "STRING" } 

"term:'egfr'" where 'egfr' is a concept works well within the Swagger GUI however while writing an algorithm passing this argument without single quotes is necessary for example 

{ "queryString": "term:egfr", "searchType": "STRING" } 
 
