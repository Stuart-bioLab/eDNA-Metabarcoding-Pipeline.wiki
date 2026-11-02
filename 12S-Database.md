This page details how we built the 12S reference database used for the first two steps of taxonomic assignment.  
  
We started with the database built by Picq et al. 2024 which included a great number of sequences for species extant in the Kankakee River basin and the broader Illinois area.  
  
The database also included some species not extant in Illinois.  
  
We collected a list of all vertebrate species extant in Illinois from the IDNR's "Wild About" web pages.  
  
Then, sequences for any species that were not present on this list were dropped from the database. This was done to minimize misassignments to species that were most likely not present in the Fox River. We retained some species that were not explicitly native to Illinois if they were common contaminants (*Bos taurus*, *Felis catus*, *Canis lupus familiaris*, *Sus scrofa*, *Gallus gallus*, *Homo sapiens*).  
  
In the previous step, I missed that goat (*Capra hircus*) sequences were included as a common contaminant. Those were manually re-added to the pruned database. Horse was included in a list of contaminants on Picq et al. 2024, so we sought to include it. However, including *Equus caballus* added > 170 sequences, so we decided to skip it.  
  
We then looked at species present on the INDR website that were missing from the database. We corrected typos and updated taxonomy where applicable. Reads from lemon shark (*Negaprion brevirostris*) and angelshark (*Squatina squatina*) were spiked in as a positive control for PCR, so they were also added to the list.  
  
We then added the sequences from this list to the database using the following protocol. Exact commands run are in the `build_database.md` file.  
  
Of the 260 species we wished to add, only 74 were able to be found by CRABS.  
  
