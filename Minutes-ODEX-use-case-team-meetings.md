##Minutes meeting on 26-10-2016 
Arnold, Anand, Wytze, and Anneke at DTL

####Agenda
Agenda points in **bold** need thorough discussion

Start 10.30 am

Announcements (15')  
1. IOS Press  
2. SPOT visualization  
3. Data integration (status, documentation)  
4. Planning December  
5. ORKA  

Updates use cases we work on:  
1. Roche (15')  
2. NIZO (15')  
3. B4F (15')  
4. VLPB (15')  
**5. DSM (25')**  
**6. Limagrain (25')**  
**7. Text-mining plan (VLPB? Bayer?) (25')**  

Other points related to workflows (40')  
**1. Workflow refinement**  
2. New concepts: final guideline  
**3. Updating scheme: proposal**  
4. Documenting/Reporting Github  
5. Partner contact (content team, partner meeting, planning)  
6. Data output/visualization  

Other?   

We aim to finish the meeting around 13.30  
15.30 - 17.00 Telco with Bayer (unfortunately the only time slot possible)  


__________________________________________________________________________________________________________________________

##Minutes meeting on 05-10-2016
Anand, Anneke and Wytze by Skype

####Agenda  
[11:14:07 AM] Wytze Vlietstra: Butanol tolerance concept  
[11:14:16 AM] Anneke Sijbers: how to communicate with DSM  
[11:14:23 AM] Wytze Vlietstra: Text mining  
[11:14:28 AM] Wytze Vlietstra: Euretos meeting next week  
[11:14:32 AM] Wytze Vlietstra: NIZO use case  
[11:14:37 AM] Wytze Vlietstra: IOS press use case  
[11:14:44 AM] Anneke Sijbers: partner access to wiki?  
[11:14:46 AM] Wytze Vlietstra: Roche use case?  
[11:15:12 AM] Anneke Sijbers: Limagrain use case  
[11:16:55 AM] Wytze Vlietstra: Data integration overall  

####Text-mining
**Anand** will do the patent/text-mining for Limagrain.  
**Wytze** will cancel text-mining session at ErasmusMC.

####Data integration overall
Regular Skype updates with Aram. Communication improved.

- Discussed new planning  
Sept: ChEBI, B4F  
Oct: B4F, DSM, NIZO  
Nov: VLPB, Bayer  
Dec: Text-mined data  
	
- Status 
![](https://cloud.githubusercontent.com/assets/22056309/19120322/b8895d70-8b22-11e6-993d-9602e099fccf.png)
Of note, Euretos is updating the data integration street. Integration of our data sources will be done next week. 
	
- Received first documentation on data sources to be integrated (needs to be checked with Arnold/Egon?)  
- VLPB and Bayer use cases to be discussed with Aram this month  

####Euretos meeting next week
Most important point on the agenda is to discuss our way of working. *Would be useful if Anand and/or Arnold could join this meeting.*  
Anneke has sent links to documentation to Egon. Tomorrow, Wytze, Anneke, Luiz and Egon will have a first Skype meeting to prepare our meeting with Euretos.
 
####DSM use case
Anand generated a workflow in EKP (see wiki)  
Short list of genes (16) → map to concepts  
Fetch all concepts for resistence to chemicals and sub categories (9)  
Issue here is the composite concept 'resistance to chemicals' and 'butanol-1' → indirect paths only  
How to include indirect concepts. Aram was going to send a scheme how to circumvent this issue in a workflow (via pubs?). Anand and Wytze: preferably merge the two concepts, but in that case all resistance to chemicals - chemical should be merged. Euretos thesaurus not consistent anyway, indexing no argument, more convenient for adding data later.

Anand proposed to collect info on GO etc outside EKP and merge it with the output data for Priscilla. But DSM is more interested in the possibilities of EKP rather than the actual data.

Output workflow  
	1. Graph visualisation triple viewer (Java)  
	2. SPOT (eScience Center tool)  
Visualization SPOT and integration of graphical viewer can be done at eScience Center for DSM use case  
**Anand** will generate a docker with code, output and visualisations for DSM  
**Anneke** will set up a meeting for Anand to show and discuss these preliminary data (Wytze or Anneke joining?)  

####IOS Press use case
No reply from IOS Press to reminders  
Wytze wrote code (like migraine case)  
Parkinson's - genes/proteins/ - genes (all)  
	1. relation all species  
	2. relation only human  
→ thousands of indirect relations

Suggestion Anand: check out HMDB PD info metabolite - gene - bodyfluid etc.  
**Wytze** will send triples to Anand for first analysis with SPOT  
Look at IOS Press data together on Oct 12 or plan a meeting later if needed (**Anneke**).  

####Roche use case
Use case changed a bit. A list of non-effective drugs is hard to find to solve the original research question. For the new approach, Aram will produce data using the target identification workflow for Wytze. Wytze will apply machine learning algorithms to improve ranking of candidate targets. 

####Limagrain use case
**Anand** will read documentation  
Introduce Anand to Nicolas Heslot  
Literature-mining needed? Pubmed and/or Elsevier (abstracts/full articles?).  
Check out 290 abstracts from TR    
- title terms not separated
- which abstracts to mine?  
- Which date to use?  
- Include distance of words?  
**Wytze** will check availability of Elsevier API

####Bayer Cropscience use case
Introduce Arnold and Anand to Jens Hollunder  
Discuss QTL table mining tool, define text-mining and workflow design requirements 

####NIZO use case
Wytze has rewritten the scripts for the new API and produced the first output. At first sight:
- It found more direct relations than last time  
- Table of indirect relations needs some adjustments  
- **Anneke** will use SPOT to look at the output data  
- **Wytze** will link names to the semantic type identifiers to allow for filtering  
- Amount of data is not a problem at this stage  

####ODEX Github
Partners can have access to the ODEX Github (it is open anyway)

__________________________________________________________________________________________________________________________

Based on the meeting on 07-09-2016, we have agreed upon the following: 
- Weekly meeting for the next few months. These will be through Skype or face-to-face at 10:00 at the DTL offices. 
- use case comes first, do not dependent only on the Euretos Knowledge Platform (EKP) particularly in the prototyping phase, which requires flexibility and agility 
- create/update Wiki pages within the repo to document the progress on the use cases
- keep track of [issues](https://github.com/DTL-FAIRData/ODEX4all-UseCases/issues) and original tickets/URLs  from the [Euretos Support System](https://euretos.freshdesk.com/support/login)
- use primary data sources as much as possible and document e.g., download URL, format, version or release number and license (if provided)
- evaluate the data sets (and their distributions) to be integrated in terms of quality, consistency, completeness or conformance to community-agreed specifications or standards