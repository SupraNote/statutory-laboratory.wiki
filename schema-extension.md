# Potential Schema.org Legislation Extension

In lieu of creating a custom `data-*` metadata vocabulary, it may make sense to write an extension for the Schema.org microdata vocabulary. There is currently a `Legislation` class. The class currently is based on the European Legislation Identifier (ELI) ontology. (See [here](https://eur-lex.europa.eu/content/help/eurlex-content/eli.html) for further information on ELI.)

According to the documentation, the `Legislation` class can be used for "\[a\] legal document such as an act, decree, bill, etc. (enforceable or not) or a component of a legal act (like an article)."

An extension of this class and its properties may be a heavy lift. This is largely due to the fact that any extension will need to be as universally applicable as possible, which is difficult, especially in the legal field. So the terms chosen cannot be too tied to one national or regional legal system.

One thing I do not like about the current formulation of the `Legislation` class is that the class can be used for "a component of a legal act (like an article)." So, theoretically, a subsection would, for the purpose of this ontology, be equal to a section.

Ideally, the extension would develop a way to refer to the components of an act without referring to the components as legislation. This may be difficult because jurisdictions vary in the nomenclature used to refer to the individual components of legislation. While in the United States, the basic unit of organization for the United States Code (and many states) is the "section," the nomenclature for referring to units within a section differs widely. A section of the United States Code may consists of up to six additional units of organization: subsection, paragraph, subparagraph, clause, subclause, item, and subitem.

```
SECTION 1.
  (a) (Subsection) (lower-case letter)
    (1) (Paragraph) (Arabic numeral)
      (A) (Subparagraph) (upper-case letter)
        (i) (Clause) (lower-case Roman numeral)
          (I) (Subclause) (upper-case Roman numeral)
            (aa) (Item) (double lower-case letter)
              (AA) (Subitem) (double upper-case letter)
```

```
E.g., Neb. Rev. Stat. 87-1102(29)(b)(iv)(B)
Section
  (1) Subsection
    (a) Subdivision
      (i) Subdivision
        (A) Subdivision
```

, even in the United States, the structure of legislation and, in particular, the nomenclature used to refer to subdivisions within legislation are not at all consistent. For example, the United States Code has seven units of specification: section, subsection, paragraph, subparagraph, clause, subclause, and item.

# Potential Schema.org Authority Extension
It may also be useful to add some classes and properties regarding government authority. I believe this might fit best as a subclass to the `Intangible` class.