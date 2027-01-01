# LRM-E9: Nomen

A nomen is an association between an entity and a designation that refers to it.

**Superclass:** *Res*

## Scope of Nomen

A nomen associates an appellation (i.e., combination of signs) with the instance of an entity found in the bibliographic universe to which it refers. Any instance of any entity referred to in the universe of discourse is named through at least one nomen.

An arbitrary combination of signs or symbols cannot be regarded as an appellation or designation until it is associated with something in some context. In that sense, the nomen entity can be understood as the reification of a relationship between an instance of *Res* and a string. The string itself does not constitute an instance of the nomen entity but is modelled as the value of the nomen string attribute of an instance of the nomen entity.

Two instances of the nomen entity can have perfectly identical values for their nomen string attribute and yet remain distinct, as long as they either refer to distinct instances of the *Res* entity, or have distinct values for one or more of their other attributes (while referring to the same instance of the *Res* entity).

A nomen associates a combination of signs with an instance of an entity on the basis of a cultural or linguistic convention: by associating a nomen string with a *Res*, the nomen establishes a meaning that is not inherent in the nomen string itself.

Depending on context of use, nomens having identical values for their nomen string attribute can involve instances of different entities in the real world even within the same language (polysemy and homonymy). Conversely, the same instance of an entity can be referred to through any number of nomens (synonymy). In the controlled environment of a bibliographic information system, though, homonymy is avoided and the nomen string attribute values of nomens would generally be disambiguated, so that each nomen string is associated with only one instance of the *Res* entity within the specific scheme.

The identity of a nomen is determined by the combination of the *Res* it involves, and the choice and order of the symbols used within its nomen string attribute. The values of all of its other attributes allow its interpretation. Variation in the symbols used (such as transliteration into another script) or variation in their ordering usually results in a different nomen, but variation in the visual representation of the symbols present in the nomen string attribute value (such as different fonts that may be used to present alpha-numeric or character strings) does not result in a different nomen string.

Nomens are assigned and associated with instances of entities either formally (such as by bibliographic agencies) or informally through common usage. When nomens are assigned formally, the construction of the nomen string attribute value may follow predetermined rules.

A nomen string attribute value may consist of components or parts. In this case, the corresponding nomen can be viewed as being derived from two or more pre-existing nomens, and this derivation process may be governed by rules (for example, the ordering of name-title access points for works, the citation order in a faceted classification scheme, or the order of subdivisions in a subject heading system). For example, a new nomen for a person may be derived by combining a pre-existing nomen for that person and a nomen for the time-span of that person’s lifetime; similarly, a new nomen for a work may be derived by combining a nomen for a person who authored that work, and a pre-existing nomen for that work.

## Examples

### For a person

| Nomen | Refers To |
| :-- | :-- |
| 'Agatha Christie' | The person Dame Agatha Christie, Lady Mallowan |
| 'Agatha Mary Clarissa Miller' | The person Dame Agatha Christie, Lady Mallowan |
| 'Lady Mallowan' | The person Dame Agatha Christie, Lady Mallowan |
| 'Mary Westmacott' | The person Dame Agatha Christie, Lady Mallowan |
| 'Christie, Agatha, 1890-1976' | The person Dame Agatha Christie, Lady Mallowan (preferred access point according to RDA for her detective novels and stories) |
| 'Westmacott, Mary, 1890-1976' | The person Dame Agatha Christie, Lady Mallowan (preferred access point according to RDA for her romance novels) |

### For an international organization in several languages

| Nomen | Refers To |
| :-- | :-- |
| 'United Nations' | The collective agent United Nations, in English |
| 'Nations Unies' | The collective agent United Nations, in French |
| 'Nazioni Unite' | The collective agent United Nations, in Italian |
| 'Vereinigte Nationen' | The collective agent United Nations, in German |

### For a work

| Nomen | Refers To |
| :-- | :-- |
| 'Christie, Agatha, 1890-1976. Murder with mirrors' | The work *Murder with mirrors* by Agatha Christie (preferred access point in the LC/NACO authority file) |
| 'Christie, Agatha, 1890-1976. They do it with mirrors' | The work *Murder with mirrors* by Agatha Christie (variant access point in the LC/NACO authority file) |

### For musical works

| Nomen | Refers To |
| :-- | :-- |
| 'Brahms, Johannes, 1883-1897. Quartets, violins (2), viola, cello, no. 1, op. 51, no. 1, C minor' | Johannes Brahms’s work *String Quartet No. 1* (preferred access point according to RDA in the LC/NACO authority file) |
| 'Brahms, Johannes, 1883-1897. Quartets, strings, no. 1, op. 51, no. 1, C minor' | Johannes Brahms’s work *String Quartet No. 1* (variant access point in the LC/NACO authority file) |
| 'Schubert, Franz, 1797-1828. Sonatas, piano, D. 959, A major' | Franz Schubert’s work *Piano Sonata D. 959* (preferred access point according to RDA in the LC/NACO authority file) |
| 'Schubert, Franz, 1797-1828. Sonates. Piano. D 959. La majeur' | Franz Schubert’s work *Piano Sonata D. 959* (preferred access point in the BnF authority file) |

### For the one day time-span 2015-03-01

| Nomen | Refers To |
| :-- | :-- |
| 'March 1, 2015' | The time-span that elapsed between zero o’clock on the 1st of March 2015 and midnight on the 1st of March 2015, in English and within the Gregorian calendar scheme |
| '1 marzo 2015' | The time-span that elapsed between zero o’clock on the 1st of March 2015 and midnight on the 1st of March 2015, in Italian and within the Gregorian calendar scheme |
| '01/03/2015' | The time-span that elapsed between zero o’clock on the 1st of March 2015 and midnight on the 1st of March 2015, in the DD/MM/YYYY notation convention and within the Gregorian calendar scheme |
| '10 Adar 5775' | The time-span that elapsed between nightfall on the 28th of February 2015 and nightfall on the 1st of March 2015, in Romanized Hebrew and within the Jewish calendar scheme |
| '1936 Phalguna 10' | The time-span that elapsed between zero o’clock on the 1st of March 2015 and midnight on the 1st of March 2015, in Romanized Hindi and within the Indian civil calendar scheme |

### For a subject concept

| Nomen | Refers To |
| :-- | :-- |
| 'Music' | Music in LCSH (valid term in LCSH) |
| '780' | Music in the DDC (classification number for the topic music in DDC) |
| 'Music' | Music in LCGFT (valid genre term in LCGFT) |

### In the form of identifiers

| Nomen | Refers To |
| :-- | :-- |
| '978-0-375-50291-0' within the ISBN scheme | The manifestation *Seabiscuit: an American legend* / Laura Hillenbrand, published in 2001 by Random House |
| '0000 0001 2102 2127' within the ISNI scheme | The identity Agatha Christie |
| '0000 0003 6613 0900' within the ISNI scheme | The identity Mary Westmacott |

### The notions of polysemy and homonymy

| Nomen | Refers To |
| :-- | :-- |
| 'Lusitania' | The ancient Roman province that corresponds to current Portugal and part of current Spain in the Iberian Peninsula |
| 'Lusitania' | The British luxury liner that was sunk by a German submarine in the North Atlantic on May 7, 1915 |
| 'Verve' | The record label Verve |
| 'Verve' | The periodical Verve |
| 'Verve' | The rock music band Verve |
| 'Verve' | The notion of vivacious eloquence in the English language |
| 'Verve' | The notion of vivacious eloquence in the French language |
