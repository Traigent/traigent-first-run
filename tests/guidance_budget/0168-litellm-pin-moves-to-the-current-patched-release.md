# 0168 - litellm pin moves to the current patched release

follows: 0167
follows-total-measured: 610_971
total-ceiling: 611_999
total-measured: 610_970

The pinned litellm client moves from 1.108.25 to 1.112.2, because the advisory behind the previous move is only fixed from 1.111.0. No guidance was added or reworded. The pin is quoted in the README, and the new version string is one character shorter, so the measured total falls by exactly one byte. The ledger reads any fall as a prune, so this entry lowers the total ceiling by the same single byte and keeps the rest of the headroom.
