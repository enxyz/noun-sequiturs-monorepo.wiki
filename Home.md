Based on Nouns DAO.

# Differences

## Tokens

- NounsToken will have ownership set to [something other than Nouns DAO]. ?should be other than project creators, to not appear that rug is capable?
- pfp is not used so not using `NounsSeeder` or `NounsDescriptor`
- Not using the 3 DAO contracts since there is not a public DAO.

### Thoughts
- in place of ownership by DAO, need a way for it to be managed by no one, so to run automatically.
- could make a pfp / thumbnail from some kind of analysis of the data...

## Packages

### Differences

- bots: use twitter only


### Research

- `webapp`. 

### Not using

- `api` since we plan to host metadata on IPFS. potentially, handling that could be a contract.
- `assets` since images are not generated.
- `sdk` as related to svgs and web queries
- `subgraph` is related to indexing events
