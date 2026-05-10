# Paramètre du workflow du méthode 2 (MatchMS Similarity+ MatchMS Networking) 

## Workflow Description: 

Input : fichier .mgf
Step 1 : matchms similarity (output : score.json) 
Step 2 : matchms networking (output : similarity_network.xml) 


## Test avec les paramètres par défaut 

### matchms similarity : 
Symmetric : TRUE
Scores array type : dense
Similarity metric : ModifiedCosine
tolerance [Da] : 0.1
mz_power : 0
intensity_power : 1
Apply RI filtering : false

### matchms Networking : 
Score Layer : ModifiedCosine
Identifier key : scans
Network-graph format : graphml
Number of top edges to keep : 20
Maximum number of links per node : 10
Score cutoff : 0.7
Link method : Single
Keep unconnected nodes : true 


## Test 1 : optimisation des paramètres
### matchms similarity : 
Symmetric : TRUE
Scores array type : dense
Similarity metric : ModifiedCosine
tolerance [Da] : 0.02
mz_power : 0
intensity_power : 1
Apply RI filtering : false

### matchms Networking : 
Score Layer : ModifiedCosine
Identifier key : scans
Network-graph format : graphml
Number of top edges to keep : 10
Maximum number of links per node : 3
Score cutoff : 0.7
Link method : Single
Keep unconnected nodes : true 
  

## Test2 : optimisation des paramètres

### matchms similarity : 
Symmetric : TRUE
Scores array type : dense
Similarity metric : ModifiedCosine
tolerance [Da] : 0.02
mz_power : 0
intensity_power : 1
Apply RI filtering : false

### matchms Networking : 
Score Layer : ModifiedCosine
Identifier key : scans
Network-graph format : graphml
Number of top edges to keep : 5
Maximum number of links per node : 3
Score cutoff : 0.7
Link method : Mutual 
Keep unconnected nodes : true 
  

## Test3 : optimisation des paramètres

### matchms similarity : 
Symmetric : TRUE
Scores array type : dense
Similarity metric : ModifiedCosine
tolerance [Da] : 0.02
mz_power : 0
intensity_power : 1
Apply RI filtering : false

### matchms Networking : 
Score Layer : ModifiedCosine
Identifier key : scans
Network-graph format : graphml
Number of top edges to keep : 10
Maximum number of links per node : 5
Score cutoff : 0.7
Link method : Mutual 
Keep unconnected nodes : true 
  
## Test4: optimisation des paramètres

### matchms similarity : 
Symmetric : TRUE
Scores array type : dense
Similarity metric : ModifiedCosine
tolerance [Da] : 0.02
mz_power : 0
intensity_power : 1
Apply RI filtering : false

### matchms Networking : 
Score Layer : ModifiedCosine
Identifier key : scans
Network-graph format : graphml
Number of top edges to keep : 8
Maximum number of links per node : 5
Score cutoff : 0.7
Link method : Mutual 
Keep unconnected nodes : true 
 
## Test5: optimisation des paramètres

### matchms similarity : 
Symmetric : TRUE
Scores array type : dense
Similarity metric : ModifiedCosine
tolerance [Da] : 0.02
mz_power : 0
intensity_power : 1
Apply RI filtering : false

### matchms Networking : 
Score Layer : ModifiedCosine
Identifier key : scans
Network-graph format : graphml
Number of top edges to keep : 8
Maximum number of links per node : 3
Score cutoff : 0.7
Link method : Mutual 
Keep unconnected nodes : true 
  

## Test6: optimisation des paramètres

### matchms similarity : 
Symmetric : TRUE
Scores array type : dense
Similarity metric : ModifiedCosine
tolerance [Da] : 0.02
mz_power : 0
intensity_power : 1
Apply RI filtering : false

### matchms Networking : 
Score Layer : ModifiedCosine
Identifier key : scans
Network-graph format : graphml
Number of top edges to keep : 15
Maximum number of links per node : 3
Score cutoff : 0.7
Link method : Mutual 
Keep unconnected nodes : true 
  

## Test7: optimisation des paramètres

### matchms similarity : 
Symmetric : TRUE
Scores array type : dense
Similarity metric : ModifiedCosine
tolerance [Da] : 0.02
mz_power : 0
intensity_power : 0.5
Apply RI filtering : false

### matchms Networking : 
Score Layer : ModifiedCosine
Identifier key : scans
Network-graph format : graphml
Number of top edges to keep : 5
Maximum number of links per node : 3
Score cutoff : 0.7
Link method : Mutual 
Keep unconnected nodes : true 
 

## Test8: optimisation des paramètres

### matchms similarity : 
Symmetric : TRUE
Scores array type : dense
Similarity metric : ModifiedCosine
tolerance [Da] : 0.02
mz_power : 0.5
intensity_power : 1
Apply RI filtering : false

### matchms Networking : 
Score Layer : ModifiedCosine
Identifier key : scans
Network-graph format : graphml
Number of top edges to keep : 5
Maximum number of links per node : 3
Score cutoff : 0.7
Link method : Mutual 
Keep unconnected nodes : true 
  

## Test9: optimisation des paramètres

### matchms similarity : 
Symmetric : TRUE
Scores array type : dense
Similarity metric : ModifiedCosine
tolerance [Da] : 0.02
mz_power : 0.5
intensity_power : 1
Apply RI filtering : false

### matchms Networking : 
Score Layer : ModifiedCosine
Identifier key : scans
Network-graph format : graphml
Number of top edges to keep : 10
Maximum number of links per node : 5
Score cutoff : 0.7
Link method : Mutual 
Keep unconnected nodes : true 
  

