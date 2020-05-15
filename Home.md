Welcome to the PirateOcean wiki!


New .conf options (thank you Forge)

`consolidation` - Enable auto Sapling note consolidation (set to 1 to enable)

`consolidatesaplingaddress=<zaddr>`

`consolidationtxfee` - Fee amount in Satoshis used send consolidation transactions. (default 0)


`deletetx` - Enable Old Transaction Deletion (set to 1 to enable)

`deleteinterval` - Delete transaction every blocks during inital block download (default: 1000)

`keeptxnum` - Keep the last transactions (default: 200)

`keeptxfornblocks` - Keep transactions for at least blocks (default: 10000)


The first set will enable the node to create automatic 0 fee transactions that will sweep all of the notes and send them to the same address they were found in.

This reduces the number of notes the node has to track, but all balances will remain the same

This is for sapling transactions only.


The second set is for the tx pruning.