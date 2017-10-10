## Text file format

MagicDuelsDeckCheck uses the following rules when reading decks from text files (.dec or .txt).
They are compatible with the .dec and .txt files that can be downloaded from TappedOut and Deckstats.Net.

### Rules

All lines in the file that do not start with a number are ignored.

Everything that comes after the word 'sideboard' is ignored.

All lines that start with a number are assumed to be cards. They should each be in the format

4x Card Name

The 'x' is optional and may be preceded by spaces. There must be at least one space after the number or the 'x' if it is included. The '4' is the number of cards.

The following is an example the contents of a valid text file deck definition.

```text
Blue: 15
(arbitrary comments  like the above and this won't be read
as the line does not start with a number)
4x Frost Lynx
3x Whirler Rogue
4x Countermand
1x Disciple of the Ring
2x Willbreaker

Green: 18
4 x Fog
4 x Might of the Masses
4 x Timberland Guide
2 x Evolutionary Leap
3 x Gather the Pack
1 x Nissa, Vastwood Seer

Multi-Color: 3
3 x Bounding Krasis

Land: 24
8 Island
3 Forest
2 Hinterland Harbor
3 Rogue's Passage
4 Simic Guildgate
4 Evolving Wilds
```

Entries like the following are not valid because there is no space after the 'x' or the number.

```
4Frost Lynx
3xWhirler Rogue
```
