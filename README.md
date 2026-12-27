# Prototype: many actors on a few threads

Two designs under the same loads, for decision 7 in the wiki on `main`. Not part of pulse, and not meant to be merged.

`blood build pulse.main -o /tmp/many && /tmp/many`

`lib.blood` is pulse as it was. In `main.blood`, names starting with `a_` are pinned actors, and those with `s_` are scheduled ones.
