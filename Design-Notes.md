# Guiding Decisions

I wanted to challenge myself a bit when I designed SCRAP. It is the norm for the team to use very small passive components when designing flight hardware, like 0603s and 0402s, but this always comes back to bite us when the need arises to do any sort of bodges/rework/replacements. So, the first challenge I set for myself was to use all 0805 or larger passives. While this made layout in such a space-constrained board difficult, the benefits in the event of needing to bodge something are well worth it. I continued this ease-of-rework trend where possible by using components that are larger, easier to solder, and/or had exposed leads. The main exception to this was the sensors, since they usually come in packages intended for wearable devices, but otherwise, I tried to hold every part to this rule. 

The second challenge I set for myself was to make SCRAP a 2-layer, single-sided board. This would reduce manufacturing costs and time, as well as giving the team more versatility in choosing a board house to handle assembly. 

The second major guiding decision