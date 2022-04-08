# :warning: Warning: outdated content :warning:

See the [wiki on antcat.org](http://antcat.org/wiki) instead

---

## Database

### `Taxon` models
#### Hierarchy<sup>1</sup>
* Taxon<sup>2</sup>
  * Family
  * Subfamily
  * Tribe
  * Subtribe<sup>3</sup>
  * GenusGroupTaxon<sup>2</sup>
    * Genus
    * Subgenus<sup>3</sup>
  * SpeciesGroupTaxon<sup>2</sup>
    * Species
    * Subspecies

<sub><sup>1</sup> indentation indicates subclassing</sub>

<sub><sup>2</sup> abstract class

<sub><sup>3</sup> outside of the "main progression"</sub>

#### Notes on some special cases
Class | Description
--- | ---
`Taxon` | The main class. All taxa at all different levels are saved in the `taxa` table, using Single Table Inheritance (STI).
`Family` | There's only a single family (Formicidae) in AntCat / ant taxonomy; parts of the code relies on hardcoded values to make this class work. 99% of all taxa in AntCat belong to this family, exceptions include for example *[Syntaphus](http://antcat.org/catalog/429022)* (family Braconidae), which is stored in the database with the `status` "excluded from Formicidae". (TODO explain `family_id: nil` / `incertae_sedis_in`)
`Subtribe` | ...


#### Main progression / parent taxon
The "main progression", from the lowest rank and up: `Subspecies` -> `Species` -> `Genus` -> `Tribe` -> `Subfamily` -> `Family`. So, a subspecies has a parent, which is a species, which has a parent... etc.

However, this leaves `Subtribe` and `Subgenus` outside of this "main progression"..... TODO

## Language
### Uncountable/irregular nouns


| Singular   | Plural     |
| ---------- | ---------- |
| taxon      | taxa       |  
| genus      | genera     |
| subgenus   | subgenera  |
| species    | species    |
| subspecies | subspecies |

### Glossary


| Word | Explanation | Wikipedia |
| ---- | ----------- | --------- |
| *nomen nudum*    | [Latin for "naked name"; plural *nomina nuda*], type of invalid name | [*Nomen nudum*](https://en.wikipedia.org/wiki/Nomen_nudum) |
| *incertae sedis* | [Latin for "of uncertain placement"], denotes taxa whose relationship with others is unknown or undecided | [*Incertae sedis*](https://en.wikipedia.org/wiki/Incertae_sedis) |
| homonym          | A name for a taxon that is identical in spelling to another name | [Homonym (biology)](https://en.wikipedia.org/wiki/Homonym_(biology)) |
| synonym          | | [Synonym (taxonomy)#Zoology](https://en.wikipedia.org/wiki/Synonym_(taxonomy)#Zoology) |
| type locality    | The geographical location where a type specimen was originally found | [Type (biology)#type locality](https://en.wikipedia.org/wiki/Type_(biology)#type_locality) |
| valid name       | | [Valid name (zoology)](https://en.wikipedia.org/wiki/Valid_name_(zoology)) |
| ICZN             | International Code of Zoological Nomenclature | [International Code of Zoological Nomenclature](https://en.wikipedia.org/wiki/International_Code_of_Zoological_Nomenclature) |


TODO: junior synonym, senior synonym, collective group name, obsolete combination, original combination, type name, type specimen, biogeographic region, locality, protonym, authorship.


### Italics
Higher ranks (family, subfamily, tribe, subtribe) are not italicized, but ranks at genus-level and below should be italicized (genus, subgenus, species, subspecies).

There are few "descriptive rank abbreviations" (I don't know the word for this) like "subsp.", "var." and "sect."  – meaning "subspecies", "variety" and "section" – that are found in older names. These are not written in italics. They are however not used in modern ant taxonomy except when referring to the old name, and all such names have been automatically migrated to new names without the abbreviations (at least I think this is the case). Examples:

- *Acantholepis capensis* var. *canescens*
- *Acromyrmex balzani* subsp. *myersi*

### Forms

Moved to https://antcat.org/wiki/5
