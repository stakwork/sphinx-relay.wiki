Sometimes a new node is unable to pay invoices, always returning NO_ROUTE. In that case, here's a trick you can try:

`lncli updatechanstatus --chan_point CHAN_POINT --action enable`