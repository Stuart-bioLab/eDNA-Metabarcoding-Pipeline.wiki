This page details how we built the 12S reference database used for the first two steps of taxonomic assignment.  
  
We started with the database built by Picq et al. 2024 which included a great number of sequences for species extant in the Kankakee River basin and the broader Illinois area.  
  
The database also included some species not extant in Illinois.  
  
We collected a list of all vertebrate species extant in Illinois from the Illinois Natural History Survey's (INHS) website. We excluded any species that were labelled at extirpated, extinct, or rare vagrants.  
  
Then, sequences for any species that were not present on this list were dropped from the database. This was done to minimize misassignments to species that were most likely not present in the Fox River. We retained some species that were not explicitly native to Illinois if they were common contaminants (*Bos taurus*, *Felis catus*, *Canis lupus familiaris*, *Sus scrofa*, *Gallus gallus*, *Homo sapiens*, *Capra hircus*). Additionally, some species in the database had outdated taxonomy, but we retained those taxa alongside the updated taxonomy that would be added at a later step (e.g., Silverjaw minnow was present in the database as *Notropis buccata* but listed by INHS as *Ericymba buccata*. The final database includes both taxonomies.)  
  
We then looked at species present on the INHS website that were missing from the database. For our positive controls, we included DNA from the Shedd Aquarium positive community (*Negaprion brevirostris*, *Squatina squatina*, *Neocirrhites armatus*, *Centropyge flavissima*, *Cetoscarus bicolor*, *Chaetodon auriga*, *Chaetodon vagabundus*, *Cryptocentrus cinctus*, *Heniochus varius*, *Kuhlia mugil*, *Naso vlamingii*, *Parupeneus chrysonemus*, *Pholidichthys leucotaenia*, *Plectorhinchus chaetodonoides*, *Rhinecanthus aculeatus*, *Scolopi bilineata*, *Signs unimaculatus*, *Sparisoma viride*, *Thalassoma jansenii*, *Zanclus cornutus*, *Atelomycterus marmoratus*, *Bairdiella chrysoura*, *Chiloscyllium plagiosum*, *Menidia beryllina*, *Monodactylus argenteus*, *Novaculichthys taeniourus*, *Scatophagus argus*, *Toxotes microlepis*), so sequences for these species were also included.  
  
We then added the sequences from this list to the database using the following protocol. Exact commands run can be found in the `build_database.md` file.  
  
Of the 286 species we wished to add, only 97 were able to be found by CRABS.  
  
I'm running the pipeline three more times today:
1. With the unedited Picq database
2. With the database that only includes species recorded by INHS (i.e., the new database)
3. With the new database minus historical taxonomy that does not match INHS
  
Then, run each with just fishes