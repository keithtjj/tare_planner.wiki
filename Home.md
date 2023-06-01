Welcome to the tare_planner wiki!

# Changes to TARE
## sensor_coverage_planner
### Published Topics
**/sensor_coverage_planner/Exploring_Subspace_Indices**: Exploring subspaces for this UGVs.  
**/sensor_coverage_planner/Covered_Subspace_Indices**: Covered subspaces for this UGVs.  
### Subscribed Topics
**/Combined_Exploring_Indices**: Exploring subspaces from other UGVs.  
**/Combined_Covered_Indices**: Coveerd subspaces from other UGVs.  
### Functions
**ExploringSubspacesCallback**: Callback for `/Combined_Exploring_Indices`, update subspaces to `EXPLORING`.  
**CoveredSubspacesCallback**: Callback for `/Combined_Covered_Indices`, update subspaces to `COVERED_BY_OTHERS`.  

## grid_world
### Published Topics
**/sensor_coverage_planner/tare_planner_node/tsp_next**: Next subspace to explore, based to TSP solver. (See lines 852-860)  
**/sensor_coverage_planner/tare_planner_node/unreachable**: Point of subspace that was force addded. (See lines 1038-1042)  

### Functions
**GetExploringCellIndices**: Get list of `EXPLORING` subspaces.  
**GetCoveredCellIndices**: Get list of `COVERED` subspaces.  
**SetExploringCells**: Update subspaces to `EXPLORING`.  
**SetCoveredByOthers**: Update subspaces to `COVERED_BY_OTHERS`.  