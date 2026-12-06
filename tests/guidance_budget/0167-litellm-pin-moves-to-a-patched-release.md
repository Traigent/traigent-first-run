# 0167 - litellm pin moves to a patched release

follows: 0166
follows-total-measured: 610_970
total-ceiling: 612_000
total-measured: 610_971

The pinned litellm client moves from 1.108.6 to 1.108.25, the patched release on the same minor line, because a dependency scanner reports a high severity advisory against the older one. No guidance was added or reworded. The pin is quoted in the README, and the version string is one character longer, so the measured total rises by exactly one byte and the existing ceiling keeps its headroom.
