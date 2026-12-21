# 0169 - python floor moves to 3.12

follows: 0168
follows-total-measured: 610_970
total-ceiling: 611_979
total-measured: 610_950

The supported Python range narrows from 3.11-3.13 to 3.12-3.13, so the numpy pin can resolve to the fixed 2.5 series on every platform. No guidance was added or reworded beyond the range itself: the install-order and Windows probe lines lose their 3.11 entries. The measured total falls by 20 bytes. The ledger reads any fall as a prune, so this entry lowers the total ceiling by the same 20 bytes and keeps the rest of the headroom.
