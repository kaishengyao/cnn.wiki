# Speed-up
### operator new/delete of Nodes 
The operators are overwritten to use a pre-allocated memory chunk. Without this, 30% of computational cost is on delete nodes. 
