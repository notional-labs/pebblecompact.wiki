Welcome to the pebblecompact wiki!

Use the `https://github.com/notional-labs/cosmosia/blob/main/snapshot/scripts/pebblecompact_data.sh` script to compact tendermint/cosmos based data folder.

Log:
```
# Before:
[root@8ad845f59f53 data]# du -h
20K	./evidence.db
604K	./cs.wal
5.2M	./state.db
21M	./blockstore.db
19M	./tx_index.db
436M	./application.db
4.0K	./snapshots
480M	.
...
# Compact
[root@8ad845f59f53 ~]# sh pebblecompact_data.sh $HOME/.osmosisd/data
compacting /root/.osmosisd/data/application.db
compacting /root/.osmosisd/data/blockstore.db
compacting /root/.osmosisd/data/evidence.db
compacting /root/.osmosisd/data/state.db
compacting /root/.osmosisd/data/tx_index.db
# After
[root@8ad845f59f53 ~]# cd ~/.osmosisd/data/
[root@8ad845f59f53 data]# du -h
28K	./evidence.db
1019M	./cs.wal
61G	./state.db
39G	./blockstore.db
37G	./tx_index.db
180G	./application.db
20K	./snapshots/metadata.db
24K	./snapshots
316G	.
```

