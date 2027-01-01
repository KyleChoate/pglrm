# The IFLA Library Reference Model

# 1. Overview

TODO

The conceptual model used throughout this document is the [IFLA Library Reference Model](../assets/pdfs/IFLA-LRM-2024.pdf). For convenience, this document refers to IFLA LRM as "Elmer."

## 1.1 References and Attribution

This document is based on the following publication:

Riva, Pat, Patrick Le Boeuf, and Maja Žumer. *IFLA Library Reference Model: A Conceptual Model for Bibliographic Information*. Consolidation Editorial Group of the IFLA FRBR Review Group. August 2017. As amended and corrected through December 2021. Issued July 2024.

**Original publication:** [IFLA Repository – IFLA Library Reference Model](https://repository.ifla.org/rest/api/core/bitstreams/7d23aa55-1f85-490f-b500-6170285585a6/content)

**License:** Creative Commons Attribution 4.0 International (CC BY 4.0). [https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/)

This document is an adaptation of the original publication. Modifications include formatting and organizational changes, explanatory material, and the replacement or adaptation of selected examples. The original conceptual model and its definitions are attributed to the authors listed above.

The original authors and IFLA do not endorse this adaptation.

## 1.2 Entity Relationship Diagrams

Entity Relationship Diagrams (ER diagrams) are visual representations of database structures. They show the entities a database tracks, their attributes, and the relationships between them.

Since Elmer is a conceptual framework, this document uses the look-across form of [Chen's Notation](https://www.chartcraft.dev/chen-notation). See Figure 1.1 for an example of a one-to-many relationship.

![Example ER Diagram](../assets/images/ifla_lrm/examples/chen_notation.svg)

*Figure 1.1 – An example ER diagram of a one-to-many relationship*

The diagrams in this document are purely conceptual and may not reflect the project's final implementation of Elmer. For example, ID numbers and other practical attributes may be excluded from conceptual diagrams of an entity.

# 2. Users and User Tasks

### 2.1 User Tasks

| Task         | Definition                                                                                                           | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------ | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Find**     | To bring together information about one or more resources of interest by searching on any relevant criteria          | The find task is about searching. The user’s goal is to bring together one or more instances of entities as the result of a search. The user may search using an attribute or relationship of an entity, or any combination of attributes and/or relationships. To facilitate this task, the information system seeks to enable effective searching by offering appropriate search elements or functionality.                                                                                                    |
| **Identify** | To clearly understand the nature of the resources found and to distinguish between similar resources                 | The user’s goal in the identify task is to confirm that the instance of the entity described corresponds to the instance sought, or to distinguish between two or more instances with similar characteristics. In “unknown item” searches, the user also seeks to recognize the basic characteristics of the resources presented. To facilitate this task, the information system seeks to clearly describe the resources it covers. The description should be recognizable to the user and easily interpreted.  |
| **Select**   | To determine the suitability of the resources found, and to be enabled to either accept or reject specific resources | The select task is about reacting to possible options. The user’s goal is to make choices, from among the resources presented, about which of them to pursue further. The user’s secondary requirements or limitations may involve aspects of content, intended audience, etc. To facilitate this task, the information system needs to allow/support relevance judgements by providing sufficient appropriate information about the resources found to allow the user to make this determination and act on it. |
| **Obtain**   | To access the content of the resource                                                                                | The user’s goal in the obtain task is to move from consulting a surrogate to actually interacting with the library resources selected. To fulfill this task, the information system needs to either provide direct links to online information, or location information for physical resources, as well as any instructions and access information required to complete the transaction or any restrictions on access.                                                                                           |
| **Explore**  | To discover resources using the relationships between them and thus place the resources in a context                 | The explore task is the most open-ended of the user tasks. The user may be browsing, relating one resource to another, making unexpected connections, or getting familiar with the resources available for future use. The explore task acknowledges the importance of serendipity in information seeking. To facilitate this task the information system seeks to support discovery by making relationships explicit, by providing contextual information and navigation functionality.                         |
| 

## 3. The Model

### 3.1 Entities

The entities defined in the model are those identified as the key objects of interest to users and is an abstract class of conceptual objects. There are many instances of each entity which are described in bibliographic, holdings or authority data. 

An entity may be declared a superclass of other entities. Any instance of a subclass entity is also an instance of the superclass. This forms part of the structure of enhanced entity-relationship models and can be expressed as **"is a"** (or **isA**), as demonstrated in Figure 3.1. 

A subclass will inhert all relationships and attributes that applies to the superclass, without needing to be explicitly declared for the entity subclass. The reverse direction does not hold; relationships or attributes explicitly defined for subclass entities do not apply to the whole superclass. 

![Example ER Diagram](../assets/images/ifla_lrm/examples/superclass_subclass.svg)  
*Figure 3.1 – A superclass entity in relation to its subclass entities*

Constraints may operate between different entities. In general, other than those entities related by isA hierarchies, the entities declared in the model are **disjoint**. Disjoint entities can have no instance that is simultaneously an instance of more than one of these entities. A specific entity's disjointed associations are defined later in this page. 


### 3.1.1 LRM-E1: The Res Entity

LRM has a single top-level entity called **Res** (Latin for "thing"). It represents anything that exists within the model's scope, including both physical objects and abstract concepts. In this case, that scope is the bibliographic universe: everything considered relevant to library information systems. *Res* is a superclass of all the other entities that are explicitly defined, as well as of any other entities not specifically labelled

#### The Entity Hierarchy

All other entities in LRM are subclasses of *Res*, either directly or indirectly. Its eight direct subclasses are **Work, Expression, Manifestation, Item, Agent, Nomen, Place,** and **Time-span**. Agent has two subclasses of its own: **Person** and **Collective Agent**. See Figure 3.2 for how the entities relate. 

Since all entities fall under *Res*, the superclass provides a common starting point for describing and relating any object or concept within the bibliographic universe, regardless of its type. *Res* is considered "Top Level", while its subclasses are called "Second Level", and *Agent's* subclasses are "Third Level".

![The Res superclass](../assets/images/ifla_lrm/relationships/class_hierarchy.svg)  
*Figure 3.2 – The Res superclass and its subclasses*

#### Examples

| Res | Description |
| :-- | :-- |
| *Confessions* | Saint Augustine's autobiographical and theological work (Work) |
| An English translation of *Confessions* | A particular translation of Saint Augustine's work (Expression) |
| *Confessions*, translated by Henry Chadwick, published in 1991 | A published edition of a particular English translation (Manifestation) |
| A library's physical copy of Confessions, translated by Henry Chadwick, published in 1991 | An individual copy of a published book (Item) |
| Saint Augustine of Hippo | The theologian and author of *Confessions* (Person) |
| The Catholic Church | A religious institution (Collective Agent) |
| "Confessions" | The title used to identify Saint Augustine's work (Nomen) |
| Hippo Regius | The ancient city associated with Saint Augustine's ministry (Place) |
| 397–400 CE | The approximate period during which Saint Augustine wrote *Confessions* (Time-span) |

### 3.1.2 LRM-E2: The Work Entity

A work is the intellectual or artistic content of a distinct creation.

**Superclass:** *Res*

The entities *Work*, *Expression*, *Manifestation*, and *Item* are disjoint.

#### Scope of Work

A work is an abstract entity that permits the grouping of expressions that are considered functional equivalents or near equivalents. A work is a conceptual object, **no single material object can be identified as the work**.

The essence of the work is the constellation of concepts and ideas that form the shared content of what we define to be expressions of the same work. A work is perceived through the identification of the commonality of content between and among various expressions. However, similarity of factual or thematic content alone is not enough to group several expressions as realizing the same instance of work. For example, two textbooks both presenting an introduction to calculus, or two oil paintings of the same view (even if painted by the same artist), would be considered distinct works if independent intellectual or artistic effort was involved in their creation.

In the case of aggregating works and serial works, the essence of the work is the concept or plan for the selection, assembly and ordering of the expressions of other works to be embodied in the resulting aggregate manifestation.

A work comes into existence simultaneously with the creation of its first expression, no work can exist without there being (or there having been at some point in the past) at least one expression of the work.

A work can be recognized retrospectively from an examination of the individual realizations or expressions of the work. The work consists of the intellectual or artistic creation that lies behind all the various expressions of the work. As a result, the content identified with an instance of work can evolve as new expressions of it are created.

Bibliographic and cultural conventions play a crucial role in determining the exact boundaries between similar instances of works. User needs are the basis for determining whether instances of expression are considered to belong to the same instance of work. When the majority of users, for most general purposes, would regard the expression instances as being intellectually equivalent, then these expressions are considered to be expressions of the same work.

Generally, when a significant degree of independent intellectual or artistic effort is involved in the production of an expression, the result is viewed as a new work with a transformation relationship to the source work. Thus paraphrases, rewritings, adaptations for children, parodies, musical variations on a theme and free transcriptions of a musical composition are usually considered to represent new works. Similarly, adaptations of a work from one literary or art form to another (e.g., dramatizations, adaptations from one medium of the graphic arts to another, etc.) are considered to represent new works. Abstracts, digests and summaries are also considered to represent new works.

#### Examples

| Work | Description |
| :-- | :-- |
| *Homer’s Odyssey* | An ancient Greek literary work |
| *René Goscinny and Albert Uderzo’s Astérix le Gaulois* | A collaboratively created work in which Goscinny wrote the text and Uderzo created the drawings |
| *Ursula K. Le Guin’s The Earthsea trilogy* | A trilogy of novels (aggregating work) |
| *IFLA Journal* | A serial work |
| *Microsoft Excel* | A software work |
| *I want to hold your hand* | A song by John Lennon and Paul McCartney |


### 3.1.3 LRM-E3: The Expression Entity

An expression is a distinct combination of signs conveying intellectual or artistic content.

**Superclass:** *Res*

The entities *Work*, *Expression*, *Manifestation*, and *Item* are disjoint.

#### Scope of Expression

An expression is a distinct combination of signs of any form or nature (including visual, aural or gestural signs) intended to convey intellectual or artistic content and identifiable as such. The term “sign” is intended here in the meaning used in semiotics. An expression is an abstract entity distinct from the carriers used to record it.

An expression is the specific intellectual or artistic form that a work takes each time it is “realized”. Expression encompasses, for example, the specific words, sentences, paragraphs, etc. that result from the realization of a work in the form of a text, or the particular sounds, phrasing, etc. resulting from the realization of a musical work. The boundaries of the entity expression are defined, however, so as to exclude incidental aspects of physical form, such as typeface and page layout for a text, unless, due to the nature of the work, these are integral to the intellectual or artistic realization of the work as such.

An expression comes into existence simultaneously with the creation of its first manifestation, no expression can exist without there being (or there having been at some point in the past) at least one manifestation.

The process of abstraction leading to the identification of the entity expression indicates that the intellectual or artistic content embodied in one manifestation is in fact the same, or substantially the same, as that embodied in another manifestation even though the physical embodiment may differ and differing attributes of the manifestations may obscure the fact that the content is similar in both.

On a practical level, the degree to which bibliographic distinctions are made between variant expressions of a work will depend to some extent on the nature of the work itself, on the anticipated needs of users and on what the cataloguer can reasonably be expected to recognize from the instance of the manifestation being described.

Variations within substantially the same expression (e.g., slight variations that can be noticed between two states of the same edition in the case of hand press production) would be ignored in most applications. However, for some applications of the model (e.g., comprehensive databases of early printed texts, complete listings of the states of prints), each variation may be viewed as a different expression.

Inasmuch as the form of expression is an inherent characteristic of the expression, any change in form (e.g., from written notation to spoken word) results in a new expression. Similarly, changes in the intellectual conventions or instruments that are employed to express a work (e.g., translation of a textual work from one language to another) result in the production of a new expression. If a text is revised or modified, the resulting expression is considered to be a new expression of the work. Minor changes, such as corrections of spelling and punctuation, etc., may be considered as variations within the same expression.

When an expression of a work is accompanied by augmentations, such as illustrations, notes, glosses, etc. that are not integral to the intellectual or artistic realization of the work, such augmentations are considered to be separate expressions of their own separate work(s). Such augmentations may, or may not, be considered significant enough to warrant distinct bibliographic identification. (Further discussion of aggregates resulting from augmentation is found in section TODO)

#### Examples

| Expression | Description |
| :-- | :-- |
| The English translation by Robert Fagles of Homer’s *Odyssey*, copyright 1996 | An English translation of a literary work |
| English text of Agatha Christie’s *They do it with mirrors*, original copyright 1952 | The same English text also published under the title *Murder with mirrors* |
| Large scale version produced by the Fonderie Alexis Rudier in 1904 of Auguste Rodin’s *The thinker* | A version distinct from Rodin’s first version in 1880 |
| *Classification décimale de Dewey*, 23e édition | French translation of the Dewey Decimal Classification, 23rd edition |
| A recording of a specific performance by the Amadeus Quartet and Hephzibah Menuhin on piano of Franz Schubert’s *Trout quintet* | A recording of a specific musical performance |
| The musical notation of John Lennon and Paul McCartney’s song *I want to hold your hand* | The musical notation of a song |


### 3.1.4 LRM-E4: The Manifestation Entity

A manifestation is a set of all carriers that are assumed to share the same characteristics as to intellectual or artistic content and aspects of physical form. That set is defined by both the overall content and the production plan for its carrier or carriers.

**Superclass:** *Res*

The entities *Work*, *Expression*, *Manifestation*, and *Item* are disjoint.

#### Scope of Manifestation

A manifestation results from the capture of one or more expressions onto a carrier or set of carriers. As an entity, manifestation represents the common characteristics shared by those carriers, in respect to both intellectual or artistic content and physical form.

A manifestation is recognized from the common characteristics exhibited by the items resulting from the same production process. The specification of the production process is an intrinsic part of the manifestation. The production may be explicitly planned so as to take place over time, as, for example, in printing on demand. The production plan may involve aspects that are not under the direct control of the producer, such as the specific digital storage media onto which an online file is downloaded by different end-users. Whatever storage media is used, the downloaded files are instances of the same manifestation as the online file.

Production processes cover the range from formal industrial processes to artisanal or artistic processes. A production process may result in a set of multiple items that are interchangeable for most purposes. The manifestation can be defined by the specific properties and attributes that any item belonging to that manifestation should portray.

In other cases, such as for holograph manuscripts, many artisanal or artistic productions or reproductions for preservation purposes, the intention is that the production process result in a single, unique item. The manifestation in this case is the singleton set (a set with a single member) that captures the idea of the item in question.

The boundaries between one manifestation and another are drawn on the basis of both intellectual or artistic content and physical form. When the production process involves changes in physical form, the resulting product is considered a new manifestation. Changes in physical form include changes affecting display characteristics that are incidental to the conception of the work (e.g., a change in typeface, size of font, page layout, etc.), changes in physical medium (e.g., a change from paper to microfilm as the medium of conveyance), and changes in the container (e.g., a change from cassette to cartridge as the container for a tape). Where the production process involves a publisher, producer, distributor, etc., and there are changes signalled in the product that are related to publication, marketing, etc. (e.g., a change in publisher, repackaging, etc.), the resulting product may be considered a new manifestation. Whenever the production process involves modifications, additions, deletions, etc. (other than minor changes to spelling, punctuation, etc.) that affect the intellectual or artistic content, the result is a new expression of the work which is embodied in a new manifestation. On a practical level, the degree to which distinctions between manifestations are accounted for in catalogues will depend to some extent on the anticipated needs of users and on the differences that the cataloguer can reasonably be expected to recognize. Certain minor variations or differences in packaging may not be considered bibliographically significant and will not warrant the recognition of a new manifestation.

Changes that occur deliberately or inadvertently during the production process that affect the items result, strictly speaking, in a new manifestation of the same expression. A manifestation resulting from such a change may be identified as a particular “state” or “issue” of the publication.

Changes that occur to an individual item after the production process is complete (damage, wear and tear, the loss of a page, repairs, rebinding into multiple volumes, etc.) are not considered to result in a new manifestation. That item is simply considered to be an exemplar of the manifestation that no longer fully reflects the original production plan.

However, when multiple items from different manifestations are physically combined or joined (books or pamphlets bound together, audio tapes spliced together, etc.) the result is a new singleton manifestation.

#### Examples

| Manifestation | Description |
| :-- | :-- |
| *The Odyssey of Homer* / translated with an introduction by Richmond Lattimore, first Harper Colophon edition, published in New York by Harper & Row in 1967, ISBN 0-06-090479-8 | A manifestation containing the complete text of Richmond Lattimore’s English translation of the Greek poem |
| *Murder with mirrors* / Agatha Christie, published in the US by Dodd, Mead & Co. in 1952 | Another manifestation of the same detective novel as *They do it with mirrors*, published in a different country with a different title |
| *Vieux-Québec* / textes de Guy Robert ; gravures d’Albert Rousseau, published in Montréal by Editions du Songe and Iconia in 1982 | A manifestation of a collaborative work consisting of text and engravings |
| *The Oxford book of short stories* / chosen by V.S. Pritchett, published in New York by Oxford University Press in 1981, ISBN 0-19-214116-3 | An aggregate manifestation embodying both an aggregating expression which is the intellectual work of the compiler, V.S. Pritchett, and the selected expressions of 41 short stories by various authors |
| *Voice of fire*, acrylic on canvas, painted by Barnett Newman in 1967 | A singleton manifestation |
| *Codex Sinaiticus*, original manuscript | A singleton manifestation |

### 3.1.5 LRM-E5: The Item Entity

An item is an object or objects carrying signs intended to convey intellectual or artistic content.

**Superclass:** *Res*

The entities *Work*, *Expression*, *Manifestation*, and *Item* are disjoint.

#### Scope of Item

In terms of intellectual or artistic content and physical form, an item exemplifying a manifestation normally reflects all the characteristics that define the manifestation itself.

An item is in many instances a single physical object, but in other cases, an item may consist of multiple physical pieces or objects. An item may be a part of a larger physical object, for example, when a file is stored on a disc which also contains other files, the portion of the disc holding the file is the physical carrier or item.

#### Examples

| Item | Description |
| :-- | :-- |
| The manuscript known as the *Codex Sinaiticus* | An individual manuscript |
| Bronze cast made by the Fonderie Alexis Rudier in 1904 of Auguste Rodin’s *The thinker*, held at the Musée Rodin in Paris, France since 1922, ID number S. 1295 | An individual cast of a work of art, held by a museum |
| Numbered copy 4 (of a limited edition of 50) of *Vieux-Québec* / textes de Guy Robert ; gravures d’Albert Rousseau, published in 1982 in Montréal by Editions du Songe and Iconia | An individually numbered copy of a limited edition |
| *Voice of fire*, acrylic on canvas, painted by Barnett Newman in 1967, owned by the National Gallery of Canada since 1989 | An individual painting |
| Library of Congress Copy 2 of Homer. *The Odyssey* / translated by Robert Fagles, Penguin Classics, Deluxe edition published in New York by Penguin Books in 1997, ISBN 0-670-82162-4 | A specific library copy of a published edition |
| The ebook *Pop Culture* by Richard Memeteau, published by Zones in 2014 and distributed by Editis in EPUB2 format, ISBN 978-2-35522-085-2, received by the National Library of France through digital legal deposit on 1st February 2016, to which the legal deposit number DLN-20160201-6 has been assigned | A digitally deposited item identified by a unique catalogue number, LNUM20553886 |


### 3.1.6 LRM-E6: The Agent Entity

An agent is an entity capable of deliberate actions, of being granted rights, and of being held accountable for its actions.

**Superclass:** *Res*

**Subclasses:** *Person*, *Collective Agent*

#### Scope of Agent

The entity *Agent* is a superclass strictly equivalent to the union of the entities *Person* and *Collective Agent*. It is defined to reduce redundancy in the model by providing a single entity to serve as the domain or range of certain relationships that apply to all specific types of agents.

Being an agent requires having, or having had, the potential of intentional relationships with instances of entities of bibliographic interest (works, expressions, manifestations, items), whether that specific agent has ever done so or not.

Human beings are directly or indirectly the motive force behind all such actions taken by all agents.

Automatons (such as weather recording devices, software translation programs, etc.), sometimes referred to as technological agents, are in this model viewed as tools used and set up by an actual agent.

#### Examples

| Agent | Description |
| :-- | :-- |
| Margaret Atwood | A person |
| Hans Christian Andersen | A person |
| Queen Victoria | A person |
| The Borromeo family | A collective agent |
| BBC Symphony Orchestra | A collective agent |
| Symposium on Glaucoma | A collective agent |



### 3.1.7 LRM-E7: The Person Entity

A person is an individual human being.

**Superclass:** *Agent*

The entities *Person* and *Collective Agent* are disjoint.

#### Scope of Person

The entity *Person* is restricted to real persons who live or are assumed to have lived.

Strict proof of the existence of a person is not required, as long as there is a general acceptance of their probable historicity.

However, figures generally considered fictional (for example, Kermit the Frog), literary (for example, Miss Jane Marple) or purely legendary (for example, the wizard Merlin) are not instances of the entity *Person*.

#### Examples

| Person | Description |
| :-- | :-- |
| Pythagoras | A person |
| Marco Polo | A person |
| Homer | A person |
| Henry Gray | A person |
| Agatha Christie | A person |
| Richmond Lattimore | A person |


### 3.1.8 LRM-E8: The Collective Agent Entity

A collective agent is a gathering or organization of persons bearing a particular name and capable of acting as a unit.

**Superclass:** *Agent*

The entities *Person* and *Collective Agent* are disjoint.

#### Scope of Collective Agent

The entity *Collective Agent* designates a wide range of named groups of persons that bear a particular name and have the potential of acting together as a unit. In addition to families, commercial or corporate entities and other legally registered bodies, the entity *Collective Agent* includes organizations and associations, musical, artistic or performing groups, governments, and any of their sub-units. The membership of many types of collective agents will continue to evolve over time.

Occasional groups and groups that are constituted as meetings, conferences, congresses, expeditions, exhibitions, festivals, fairs, etc., also fall under the definition of *Collective Agent* as long as they are identified by a particular name and can act as a unit.

Joint pseudonyms or collective pseudonyms are nomens that refer to instances of the *Collective Agent* entity as the agent behind the identity consists of two or more persons bearing a particular name and acting as a unit, despite having chosen to be identified by a name culturally associated with individual persons.

(Further discussion of individual, collective or joint pseudonyms is found in TODO)

A gathering of people is considered a *Collective Agent* only when it exhibits organizational characteristics that permit them to perform actions that reflect agency with respect to instances of entities of bibliographic interest (such as approving a report, publishing the proceedings of a conference). These collective actions may be performed by representatives selected by the whole, rather than by all individual members acting together.

Groups of persons that do not qualify as agents (for example, national, religious, cultural or ethnic groups, such as Italian-Canadians, or gatherings referred to by a general descriptive term instead of a particular name) are not instances of the entity *Collective Agent*.

The essential distinction between a *Collective Agent* and a gathering of people which is not an instance of the entity *Collective Agent*, is that the name used by the instance of the entity must be a specific name and not just a generic description for the gathering.

Families and corporate bodies are specific types of *Collective Agent* that may be relevant in a particular bibliographic application.

#### Examples

| Collective Agent | Description |
| :-- | :-- |
| The International Federation of Library Associations and Institutions | An association |
| 81st World Library and Information Conference, held 15–21 August 2015 in Cape Town, South Africa | A conference |
| Pansoft GmbH | A company |
| City of Ottawa | A municipal government |
| The Bach family of musicians | A family |
| The group of 20th century French mathematicians publishing under the collective pseudonym *Nicolas Bourbaki*, and also known as the *Association des collaborateurs de Nicolas Bourbaki* | A group publishing under a collective pseudonym |


### 3.1.9 LRM-E9: The Nomen Entity

A nomen is an association between an entity and a designation that refers to it.

**Superclass:** *Res*

#### Scope of Nomen

A nomen associates an appellation (i.e., combination of signs) with the instance of an entity found in the bibliographic universe to which it refers. Any instance of any entity referred to in the universe of discourse is named through at least one nomen.

An arbitrary combination of signs or symbols cannot be regarded as an appellation or designation until it is associated with something in some context. In that sense, the nomen entity can be understood as the reification of a relationship between an instance of *Res* and a string. The string itself does not constitute an instance of the nomen entity but is modelled as the value of the nomen string attribute of an instance of the nomen entity.

Two instances of the nomen entity can have perfectly identical values for their nomen string attribute and yet remain distinct, as long as they either refer to distinct instances of the *Res* entity, or have distinct values for one or more of their other attributes (while referring to the same instance of the *Res* entity).

A nomen associates a combination of signs with an instance of an entity on the basis of a cultural or linguistic convention: by associating a nomen string with a *Res*, the nomen establishes a meaning that is not inherent in the nomen string itself.

Depending on context of use, nomens having identical values for their nomen string attribute can involve instances of different entities in the real world even within the same language (polysemy and homonymy). Conversely, the same instance of an entity can be referred to through any number of nomens (synonymy). In the controlled environment of a bibliographic information system, though, homonymy is avoided and the nomen string attribute values of nomens would generally be disambiguated, so that each nomen string is associated with only one instance of the *Res* entity within the specific scheme.

The identity of a nomen is determined by the combination of the *Res* it involves, and the choice and order of the symbols used within its nomen string attribute. The values of all of its other attributes allow its interpretation. Variation in the symbols used (such as transliteration into another script) or variation in their ordering usually results in a different nomen, but variation in the visual representation of the symbols present in the nomen string attribute value (such as different fonts that may be used to present alpha-numeric or character strings) does not result in a different nomen string.

Nomens are assigned and associated with instances of entities either formally (such as by bibliographic agencies) or informally through common usage. When nomens are assigned formally, the construction of the nomen string attribute value may follow predetermined rules.

A nomen string attribute value may consist of components or parts. In this case, the corresponding nomen can be viewed as being derived from two or more pre-existing nomens, and this derivation process may be governed by rules (for example, the ordering of name-title access points for works, the citation order in a faceted classification scheme, or the order of subdivisions in a subject heading system). For example, a new nomen for a person may be derived by combining a pre-existing nomen for that person and a nomen for the time-span of that person’s lifetime; similarly, a new nomen for a work may be derived by combining a nomen for a person who authored that work, and a pre-existing nomen for that work.

#### Examples

**Nomens for a person**

| Nomen | Refers To |
| :-- | :-- |
| 'Agatha Christie' | The person Dame Agatha Christie, Lady Mallowan |
| 'Agatha Mary Clarissa Miller' | The person Dame Agatha Christie, Lady Mallowan |
| 'Lady Mallowan' | The person Dame Agatha Christie, Lady Mallowan |
| 'Mary Westmacott' | The person Dame Agatha Christie, Lady Mallowan |
| 'Christie, Agatha, 1890-1976' | The person Dame Agatha Christie, Lady Mallowan (preferred access point according to RDA for her detective novels and stories) |
| 'Westmacott, Mary, 1890-1976' | The person Dame Agatha Christie, Lady Mallowan (preferred access point according to RDA for her romance novels) |

**Nomens for an international organization in several languages**

| Nomen | Refers To |
| :-- | :-- |
| 'United Nations' | The collective agent United Nations, in English |
| 'Nations Unies' | The collective agent United Nations, in French |
| 'Nazioni Unite' | The collective agent United Nations, in Italian |
| 'Vereinigte Nationen' | The collective agent United Nations, in German |

**Nomens for a work**

| Nomen | Refers To |
| :-- | :-- |
| 'Christie, Agatha, 1890-1976. Murder with mirrors' | The work *Murder with mirrors* by Agatha Christie (preferred access point in the LC/NACO authority file) |
| 'Christie, Agatha, 1890-1976. They do it with mirrors' | The work *Murder with mirrors* by Agatha Christie (variant access point in the LC/NACO authority file) |

**Nomens for musical works**

| Nomen | Refers To |
| :-- | :-- |
| 'Brahms, Johannes, 1883-1897. Quartets, violins (2), viola, cello, no. 1, op. 51, no. 1, C minor' | Johannes Brahms’s work *String Quartet No. 1* (preferred access point according to RDA in the LC/NACO authority file) |
| 'Brahms, Johannes, 1883-1897. Quartets, strings, no. 1, op. 51, no. 1, C minor' | Johannes Brahms’s work *String Quartet No. 1* (variant access point in the LC/NACO authority file) |
| 'Schubert, Franz, 1797-1828. Sonatas, piano, D. 959, A major' | Franz Schubert’s work *Piano Sonata D. 959* (preferred access point according to RDA in the LC/NACO authority file) |
| 'Schubert, Franz, 1797-1828. Sonates. Piano. D 959. La majeur' | Franz Schubert’s work *Piano Sonata D. 959* (preferred access point in the BnF authority file) |

**Nomens for the one day time-span 2015-03-01**

| Nomen | Refers To |
| :-- | :-- |
| 'March 1, 2015' | The time-span that elapsed between zero o’clock on the 1st of March 2015 and midnight on the 1st of March 2015, in English and within the Gregorian calendar scheme |
| '1 marzo 2015' | The time-span that elapsed between zero o’clock on the 1st of March 2015 and midnight on the 1st of March 2015, in Italian and within the Gregorian calendar scheme |
| '01/03/2015' | The time-span that elapsed between zero o’clock on the 1st of March 2015 and midnight on the 1st of March 2015, in the DD/MM/YYYY notation convention and within the Gregorian calendar scheme |
| '10 Adar 5775' | The time-span that elapsed between nightfall on the 28th of February 2015 and nightfall on the 1st of March 2015, in Romanized Hebrew and within the Jewish calendar scheme |
| '1936 Phalguna 10' | The time-span that elapsed between zero o’clock on the 1st of March 2015 and midnight on the 1st of March 2015, in Romanized Hindi and within the Indian civil calendar scheme |

**Nomens for a subject concept**

| Nomen | Refers To |
| :-- | :-- |
| 'Music' | Music in LCSH (valid term in LCSH) |
| '780' | Music in the DDC (classification number for the topic music in DDC) |
| 'Music' | Music in LCGFT (valid genre term in LCGFT) |

**Nomens in the form of identifiers**

| Nomen | Refers To |
| :-- | :-- |
| '978-0-375-50291-0' within the ISBN scheme | The manifestation *Seabiscuit: an American legend* / Laura Hillenbrand, published in 2001 by Random House |
| '0000 0001 2102 2127' within the ISNI scheme | The identity Agatha Christie |
| '0000 0003 6613 0900' within the ISNI scheme | The identity Mary Westmacott |

**Nomens and the notions of polysemy and homonymy**

| Nomen | Refers To |
| :-- | :-- |
| 'Lusitania' | The ancient Roman province that corresponds to current Portugal and part of current Spain in the Iberian Peninsula |
| 'Lusitania' | The British luxury liner that was sunk by a German submarine in the North Atlantic on May 7, 1915 |
| 'Verve' | The record label Verve |
| 'Verve' | The periodical Verve |
| 'Verve' | The rock music band Verve |
| 'Verve' | The notion of vivacious eloquence in the English language |
| 'Verve' | The notion of vivacious eloquence in the French language |



