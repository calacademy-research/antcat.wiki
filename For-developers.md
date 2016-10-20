Work in progress.

## Database

### Reference models
Name | Description
--- | ---
`ArticleReference` | journal article reference
`BookReference` | book reference
`NestedReference` | a reference that is part of a larger work (nested in it) such as a book or article
`UnknownReference` | called "Other" in the reference form, includes for example online-early articles; should be migrated by editors to one of the other reference types once possible
`MissingReference` | special case, it's not possible to create new missing references via the GUI; from what I understand, these are incomplete references, most of which were created during the initial import of the Bolton files when the reference could not be identified; for example, a protonym may be referenced to "Forel, 1910", but nothing more is known; special case because 1) we want to be able to find incomplete references, and 2) it's not possible to save references without *eg* year/title

### Taxon models
#### Hierarchy
* Taxon*
  * Family
  * Subfamily
  * Tribe
  * Subtribe**
  * GenusGroupTaxon*
    * Genus
    * Subgenus**
  * SpeciesGroupTaxon*
    * Species
    * Subspecies

<sub>* abstract class (or rather "abstract-ish" class, since it's not enforced by the code)</sub>

<sub>** outside of the "main progression"</sub>

#### Notes on some special cases
Class | Description
--- | ---
`Taxon` | Main class. Taxa at all different levels are saved in the `taxa` table, using Single Table Inheritance (STI).
`Family` | There's only a single family (Formicidae) in AntCat / ant taxonomy; parts of the code relies on hardcoded values to make this class work. 99% of all taxa in AntCat belong to this family, exceptions include for example *[Syntaphus](http://antcat.org/catalog/429022)* (family Braconidae), which is stored in the database with the `status` "excluded from Formicidae". (TODO explain `family_id: nil` / `incertae_sedis_in`)
`Subtribe` | Not used; only implemented to accompany `SubtribeName`, which there are a handful references to in taxt items.
`GenusGroupTaxon` | Superclass of `Genus` and `Subgenus`, not to be confused with "species group" as used in taxonomy.
`SpeciesGroupTaxon` | Superclass of `Species` and `Subspecies`, not to be confused with "species group" as used in taxonomy.

#### Main progression / parent taxon
The "main progression", from the lowest rank and up: `Subspecies` -> `Species` -> `Genus` -> `Tribe` -> `Subfamily` -> `Family`. So, a subspecies has a parent, which is a species, which has a parent... etc.

However, this leaves `Subtribe` and `Subgenus` outside of this "main progression". Subtribes are not used, thus not important, but there are a bunch of subgenera in the database. Subgenera are responsible for keeping track of which genus they belong to, but it stops there; see for example *[Lasius (Acanthomyops)](http://antcat.org/catalog/429164)* -- you can see that it's a subgenus of *Lasius*, but not which genera are included in it. Note that there is a `subgenus_id` field in the `taxa` table, but it's not used (see `Taxon.where.not(subgenus_id: nil).count # => 0`).

Setting the `parent` of a taxon is somewhat confusing because it's currently implemented in more than one way:
* `#parent=` in the `Taxon` classes
* `#update_parent` in the `Taxon` classes
* `#update_parent` in `TaxaController`
* setting the field directly in the taxon form / other code
* some `before_filters` setting some fields in some classes

Ranks that are not used in AntCat: species group, genus group, species complex, and order.

### Taxt
TODO

## Language
### Uncountable/irregular nouns
Singular | Plural
--- | --- | ---
taxon | taxa
genus | genera
subgenus | subgenera
species | species
subspecies | subspecies

### Glossary
Word | Explanation
--- | ---
*nomen nudum* | [Latin for "naked name"; plural *nomina nuda*], type of invalid name
*incertae sedis* | [Latin for "of uncertain placement"], denotes taxa whose relationship with others is unknown or undecided

TODO: synonym, junior synonym, senior synonym, homonym, collective group name, obsolete combination, original combination, type name, type specimen, biogeographic region, locality, protonym, authorship.

### Italics
Higher ranks (family, subfamily, tribe, subtribe) are not italicized, but ranks at genus-level and below should be italicized (genus, subgenus, species, subspecies).