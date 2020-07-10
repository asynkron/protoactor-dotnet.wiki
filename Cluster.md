Some more details:

## Scenario 1 - Handover + Join

//this is currently broken, but the theory is:
//no history is lost here, we just move IDs around

Node 1 is the owner of ID, actor lives on Node 2
Node 3 joins, now algorithmic owner of ID. 
Node 1 detects join event, calculate which of its own ID's should be transfered. clears those ID from PID cache and its own partition.
Node 3 detects handover event, adds IDs to partition

All done


## Scenario 2 - Cached PIDs + Join

//no history is lost, we just remove invalid entries from the PID cache

Node 1 has a cached address of ID and is not owner of ID, actor lives on Node 2
Node 3 joins, now algorithmic owner of ID. 
Node 1 still points to the correct address.
(Node X, the current algorithmic owner of ID hands over ownership according to scenario 1)

All done

## Scenario 3 - Cached PIDs + Leave

//no history is lost, we just remove invalid entries from the PID cache

Node 1 has a cached address of ID, actor lives on Node 2
Node 2 leaves
Node 1 detects leave event, purges node2 addresses from PID cache

All done

## Scenario 4 Handover + Leave

//we need to solve this one

Node 1 is the owner of ID, actor lives on Node 2
Node 1 leaves, crashes, and thus cannot hand over anything.
Node 2 now have an orphaned actor

Now what? 
Now there are actors living on other nodes, whos IDs were owned by node 1. they are now orphaned.

Solution?


