# Welcome to the gen-iii-event-patcher wiki!

Here you'll find information about how the Generation III Pokémon games handle events, save files, and more. The wiki will also double as the advanced documentation for the program itself.

## Game Version Support List
| Version | DOM ID | Current Support | Issue(s) Preventing Support | Feature Support List (See Below)
| :-:     | :-:    | :-:             | :-- | :-: |
| Japanese Ruby v1.0 | [0744](https://datomatic.no-intro.org/?page=show_record&s=23&n=0744) | :x: | Complete Save File Structure |
| Japanese Ruby for Box | [x327](https://datomatic.no-intro.org/?page=show_record&s=23&n=x327) | :x: | Internal Game Code <br> Internal Revision Number <br> Complete Save File Structure |
| Japanese Sapphire v1.0 | [0741](https://datomatic.no-intro.org/?page=show_record&s=23&n=0741) | :x: | Complete Save File Structure |
| Japanese Sapphire for Box | [x328](https://datomatic.no-intro.org/?page=show_record&s=23&n=x327) | :x: | Internal Game Code <br> Internal Revision Number <br> Complete Save File Structure |
| Japanese FireRed v1.0 | [1341](https://datomatic.no-intro.org/?page=show_record&s=23&n=1341) | :x: | Complete Save File Structure <br> Location of `ValidateMEventClientHeader` |
| Japanese FireRed v1.1 | [2641](https://datomatic.no-intro.org/?page=show_record&s=23&n=2641) | :x: | Complete Save File Structure <br> Location of `ValidateMEventClientHeader` |
| Japanese LeafGreen v1.0 | [1343](https://datomatic.no-intro.org/?page=show_record&s=23&n=1343) | :x: | Complete Save File Structure <br> Location of `ValidateMEventClientHeader` |
| Japanese LeafGreen v1.1 | [2877](https://datomatic.no-intro.org/?page=show_record&s=23&n=2877) | :x: | Complete Save File Structure <br> Location of `ValidateMEventClientHeader` |
| Japanese Emerald | [1629](https://datomatic.no-intro.org/?page=show_record&s=23&n=1629) | :x: | Complete Save File Structure <br> Location of `ValidateMEventClientHeader` |
| English Ruby v1.0 | [0891](https://datomatic.no-intro.org/?page=show_record&s=23&n=0891) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| English Ruby v1.1 | [1223](https://datomatic.no-intro.org/?page=show_record&s=23&n=1223) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| English Ruby v1.2 | [1981](https://datomatic.no-intro.org/?page=show_record&s=23&n=1981) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| English Sapphire v1.0 | [0882](https://datomatic.no-intro.org/?page=show_record&s=23&n=0882) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| English Sapphire v1.1 | [1218](https://datomatic.no-intro.org/?page=show_record&s=23&n=1218) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| English Sapphire v1.2 | [1986](https://datomatic.no-intro.org/?page=show_record&s=23&n=1986) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| English FireRed v1.0 | [1616](https://datomatic.no-intro.org/?page=show_record&s=23&n=1616) | :x: | Location of `ValidateMEventClientHeader` | INTL_FRLG |
| English FireRed v1.1 | [1672](https://datomatic.no-intro.org/?page=show_record&s=23&n=1672) | :heavy_check_mark: | | INTL_FRLG |
| English LeafGreen v1.0 | [1617](https://datomatic.no-intro.org/?page=show_record&s=23&n=1617) | :x: | Location of `ValidateMEventClientHeader` | INTL_FRLG |
| English LeafGreen v1.1 | [1668](https://datomatic.no-intro.org/?page=show_record&s=23&n=1668) | :heavy_check_mark: | | INTL_FRLG |
| English Emerald | [1961](https://datomatic.no-intro.org/?page=show_record&s=23&n=1961) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | INTL_EM |
| French Ruby v1.0 | [1097](https://datomatic.no-intro.org/?page=show_record&s=23&n=1097) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| French Ruby v1.1 | [1955](https://datomatic.no-intro.org/?page=show_record&s=23&n=1955) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| French Sapphire v1.0 | [1094](https://datomatic.no-intro.org/?page=show_record&s=23&n=1094) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| French Sapphire v1.1 | [1954](https://datomatic.no-intro.org/?page=show_record&s=23&n=1954) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| French FireRed | [1658](https://datomatic.no-intro.org/?page=show_record&s=23&n=1658) | :x: | Location of `ValidateMEventClientHeader` | INTL_FRLG |
| French LeafGreen | [1659](https://datomatic.no-intro.org/?page=show_record&s=23&n=1659) | :x: | Location of `ValidateMEventClientHeader` | INTL_FRLG |
| French Emerald | [2161](https://datomatic.no-intro.org/?page=show_record&s=23&n=2161) | :x: | Location of `ValidateMEventClientHeader` | INTL_EM |
| Italian Ruby v1.0 | [1087](https://datomatic.no-intro.org/?page=show_record&s=23&n=1087) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| Italian Ruby v1.1 | [1892](https://datomatic.no-intro.org/?page=show_record&s=23&n=1892) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| Italian Sapphire v1.0 | [1088](https://datomatic.no-intro.org/?page=show_record&s=23&n=1088) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| Italian Sapphire v1.1 | [1893](https://datomatic.no-intro.org/?page=show_record&s=23&n=1893) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| Italian FireRed | [1664](https://datomatic.no-intro.org/?page=show_record&s=23&n=1664) | :x: | Location of `ValidateMEventClientHeader` | INTL_FRLG |
| Italian LeafGreen | [1665](https://datomatic.no-intro.org/?page=show_record&s=23&n=1665) | :x: | Location of `ValidateMEventClientHeader` | INTL_FRLG |
| Italian Emerald | [2181](https://datomatic.no-intro.org/?page=show_record&s=23&n=2181) | :x: | Location of `ValidateMEventClientHeader` | INTL_EM |
| German Ruby v1.0 | [1089](https://datomatic.no-intro.org/?page=show_record&s=23&n=1089) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| German Ruby v1.1 | [1959](https://datomatic.no-intro.org/?page=show_record&s=23&n=1959) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| German Sapphire v1.0 | [1075](https://datomatic.no-intro.org/?page=show_record&s=23&n=1075) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| German Sapphire v1.1 | [1960](https://datomatic.no-intro.org/?page=show_record&s=23&n=1960) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| German FireRed | [1657](https://datomatic.no-intro.org/?page=show_record&s=23&n=1657) | :x: | Location of `ValidateMEventClientHeader` | INTL_FRLG |
| German LeafGreen | [1656](https://datomatic.no-intro.org/?page=show_record&s=23&n=1656) | :x: | Location of `ValidateMEventClientHeader` | INTL_FRLG |
| German Emerald | [2159](https://datomatic.no-intro.org/?page=show_record&s=23&n=2159) | :x: | Location of `ValidateMEventClientHeader` | INTL_EM |
| Spanish Ruby v1.0 | [1093](https://datomatic.no-intro.org/?page=show_record&s=23&n=1093) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| Spanish Ruby v1.1 | [1741](https://datomatic.no-intro.org/?page=show_record&s=23&n=1741) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| Spanish Sapphire v1.0 | [1092](https://datomatic.no-intro.org/?page=show_record&s=23&n=1092) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| Spanish Sapphire v1.1 | [1742](https://datomatic.no-intro.org/?page=show_record&s=23&n=1742) | :warning: | See [QNR](https://github.com/superguideguy/gen-iii-event-patcher/wiki/Home/_edit#questions-needing-resolution) | RS |
| Spanish FireRed | [1654](https://datomatic.no-intro.org/?page=show_record&s=23&n=1654) | :x: | Location of `ValidateMEventClientHeader` | INTL_FRLG |
| Spanish LeafGreen | [1655](https://datomatic.no-intro.org/?page=show_record&s=23&n=1655) | :x: | Location of `ValidateMEventClientHeader` | INTL_FRLG |
| Spanish Emerald | [2164](https://datomatic.no-intro.org/?page=show_record&s=23&n=2164) | :x: | Location of `ValidateMEventClientHeader` | INTL_EM |

## Questions Needing Resolution
* How does the structure of a save file differ between Japanese and English games?
* Does the structure of a save file differ between English and International games?
* Does the structure of a save file differ between v1.0 and v1.1 (and v1.2) of a game?
* What flags need to be set for each game to activate Mystery Event/Gift?

## Important Links
In progress

## Sources
[Project Pokémon - Mystery Event/Gift Research](https://projectpokemon.org/home/forums/topic/35903-gen-3-mystery-eventgift-research/)  
[Glitch City Laboratories Archive - Anatomy of an e-Reader Mystery Event](https://archives.glitchcity.info/forums/board-76/thread-7114/page-0.html)