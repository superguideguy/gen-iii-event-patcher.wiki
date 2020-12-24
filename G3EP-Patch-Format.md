The G3EP file format is the format used for patch files starting with pre-release 0.8.0. The file extension will normally be `.g3ep`, but this is not required.

Each file contains a file header and one or more sections. Each section starts with a eight-byte section header, followed by a variable-length body. The file header is sixteen bytes long.

## File Header
The file header begins with the magic number 0x67 0x33 0x65 0x70, or 'g3ep' in ASCII. It is followed by a one-byte version number, which is currently 0x01. The next six bytes are the boolean OR function of the six-byte bitfields found in the section headers. The (currently in-development) event creator will fill out this section for you, but if you are creating an event by hand, note that it is safe for these six bytes to be 0xFF. Finally, there is a five-byte reserved section, which is not currently in use.

## Section Header
The first byte of each section is the *opcode*. Each valid opcode corresponds to a section of save data altered by Mystery Event and Mystery Gift. A table of opcodes follows.

| Opcode | Data | Length of Section Body (bytes)|
| :-: | :-- | --: |
| 0x00 | Custom Berry (Ruby/Sapphire) | 1328 |
| 0x01 | Custom Berry (FireRed/LeafGreen/Emerald) | 52 |
| 0x02 | Custom Trainer | 188 |
| 0x03 | Wonder News (Japanese) | 228 |
| 0x04 | Wonder News (International) | 448 |
| 0x05 | Wonder Card (Japanese) | * |
| 0x06 | Wonder Card (International) | 336 |
| 0x07 | Custom Event Script | 1004 |
| 0x08 | Record Mixing Item | 8 |
* Sources differ. Either 164 or 168.

The second through seventh bytes determine what releases are compatible with this section. Across the five GBA titles and six languages, there were 48 releases. The following table relates each release to a bit in the bitfield.

| Language | Version | Revision | Byte* | Bit |
| :-: | :-: | :-: | :-: | :-: |
| Japanese | Ruby | v1.0 | 0x01 | Bit 0 (0x01) |
| Japanese | Ruby | for Pokémon Box | 0x01 | Bit 1 (0x02) |
| Japanese | Sapphire | v1.0 | 0x01 | Bit 2 (0x04) |
| Japanese | Sapphire | for Pokémon Box | 0x01 | Bit 3 (0x08) |
| Japanese | FireRed | v1.0 | 0x01 | Bit 4 (0x10) |
| Japanese | FireRed | v1.1 | 0x01 | Bit 5 (0x20) |
| Japanese | LeafGreen | v1.0 | 0x01 | Bit 6 (0x40) |
| Japanese | LeafGreen | v1.1 | 0x01 | Bit 7 (0x80) |
| Japanese | Emerald | | 0x02 | Bit 0 (0x01) |
| English | Ruby | v1.0 | 0x02 | Bit 1 (0x02) |
| English | Ruby | v1.1 | 0x02 | Bit 2 (0x04) |
| English | Ruby | v1.2 | 0x02 | Bit 3 (0x08) |
| English | Sapphire | v1.0 | 0x02 | Bit 4 (0x10) |
| English | Sapphire | v1.1 | 0x02 | Bit 5 (0x20) |
| English | Sapphire | v1.2 | 0x02 | Bit 6 (0x40) |
| English | FireRed | v1.0 | 0x02 | Bit 7 (0x80) |
| English | FireRed | v1.1 | 0x03 | Bit 0 (0x01) |
| English | LeafGreen | v1.0 | 0x03 | Bit 1 (0x02) |
| English | LeafGreen | v1.1 | 0x03 | Bit 2 (0x04) |
| English | Emerald | | 0x03 | Bit 3 (0x08) |
| French | Ruby | v1.0 | 0x03 | Bit 4 (0x10) |
| French | Ruby | v1.1 | 0x03 | Bit 5 (0x20) |
| French | Sapphire | v1.0 | 0x03 | Bit 6 (0x40) |
| French | Sapphire | v1.1 | 0x03 | Bit 7 (0x80) |
| French | FireRed | | 0x04 | Bit 0 (0x01) |
| French | LeafGreen | | 0x04 | Bit 1 (0x02) |
| French | Emerald | | 0x04 | Bit 2 (0x04) |
| Italian | Ruby | v1.0 | 0x04 | Bit 3 (0x08) |
| Italian | Ruby | v1.1 | 0x04 | Bit 4 (0x10) |
| Italian | Sapphire | v1.0 | 0x04 | Bit 5 (0x20) |
| Italian | Sapphire | v1.1 | 0x04 | Bit 6 (0x40) |
| Italian | FireRed | | 0x04 | Bit 7 (0x80) |
| Italian | LeafGreen | | 0x05 | Bit 0 (0x01) |
| Italian | Emerald | | 0x05 | Bit 1 (0x02) |
| German | Ruby | v1.0 | 0x05 | Bit 2 (0x04) |
| German | Ruby | v1.1 | 0x05 | Bit 3 (0x08) |
| German | Sapphire | v1.0 | 0x05 | Bit 4 (0x10) |
| German | Sapphire | v1.1 | 0x05 | Bit 5 (0x20) |
| German | FireRed | | 0x05 | Bit 6 (0x40) |
| German | LeafGreen | | 0x05 | Bit 7 (0x80) |
| German | Emerald | | 0x06 | Bit 0 (0x01) |
| Spanish | Ruby | v1.0 | 0x06 | Bit 1 (0x02) |
| Spanish | Ruby | v1.1 | 0x06 | Bit 2 (0x04) |
| Spanish | Sapphire | v1.0 | 0x06 | Bit 3 (0x08) |
| Spanish | Sapphire | v1.1 | 0x06 | Bit 4 (0x10) |
| Spanish | FireRed | | 0x06 | Bit 5 (0x20) |
| Spanish | LeafGreen | | 0x06 | Bit 6 (0x40) |
| Spanish | Emerald | | 0x06 | Bit 7 (0x80) |

* Note: Opcode is byte 0x00.

Multiple sections may have the same opcode, so long as they differ by compatibility. If multiple sections share the same opcode and compatibility, the last section in the file takes priority.

The eighth byte is reserved for future use.

## Determining Compatibility
From the user's side, compatibility is a non-issue; gen-iii-event-patcher will only patch the compatible sections into the save file. However, this is dependent on the bitfield within the section header. Thus, from the developer's point of view, it is important to know what bits to set.

gen-iii-event-patcher attempts to make setting the bitfield as easy as possible. If a particular release does not support a certain feature, the program will not patch the section into the save file, *even if the bit for that release is set*. Thus, for most sections, it is safe to set every bit. However, there may be cases where this is not desired. For example, developers may want to patch different Wonder Cards into a save depending on the language.

There is one instance where it is not only undesirable, but **unsafe** to set every bit in the bitfield. Custom event scripts are usually version dependent, and may even be revision dependent depending on the function calls contained within. Therefore, unless specifically designed, a custom event script section should only have one bit set. See \[\[TODO\]\] for information on how to design scripts that support more than one release.

## Custom Berry (Ruby/Sapphire) Structure
*Compatible with all languages; Ruby and Sapphire versions; all revisions.*

\[\[TODO\]\]

## Custom Berry (FireRed/LeafGreen/Emerald) Structure
*Compatible with all languages; FireRed, LeafGreen, and Emerald versions; all revisions.*

\[\[TODO\]\]

## Custom Trainer Structure
*Compatible with all languages; all versions; all revisions.*

\[\[TODO\]\]

## Wonder News (Japanese) Structure
*Compatible with Japanese only; FireRed, LeafGreen, and Emerald versions; all revisions.*

\[\[TODO\]\]

## Wonder News (International) Structure
*Compatible with English, French, Italian, German, and Spanish; FireRed, LeafGreen, and Emerald versions; all revisions.*

\[\[TODO\]\]

## Wonder Card (Japanese) Structure
*Compatible with Japanese only; FireRed, LeafGreen, and Emerald versions; all revisions.*

\[\[TODO\]\]

## Wonder Card (International) Structure
*Compatible with English, French, Italian, German, and Spanish; FireRed, LeafGreen, and Emerald versions; all revisions.*

\[\[TODO\]\]

## Custom Event Script Structure
*Compatible with all languages; all versions; all revisions. However, see \[\[TODO\]\] before designing multi-revision scripts.*

\[\[TODO\]\]

## Record Mixing Item Structure
*Compatible with all languages; Ruby, Sapphire, and Emerald versions; all revisions.*

\[\[TODO\]\]