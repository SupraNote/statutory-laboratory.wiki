# For identifying statutory authority

`data-auth-dept`

Identifies that the statutory provision assigns authority to the Department.

acceptable values: 
* `discretionary` = authority assigned is discretionary
* `mandatory` = authority assigned is mandatory

Or perhaps the `data-*` attribute should simply be `data-auth` to indicate that authority is being assigned, and then have the attribute value contain a two-level specification: `[to whom authority is assigned]/[whether such authority is mandatory or discretionary]`, e.g., `department/discretionary`.

The term "authority" seems to be the most appropriate one to generally refer to items that are considered both a "power" and a "duty." If someone has the power to perform an action, then that person also has the authority to perform that action. Similarly, if someone has a duty to do something, then that person necessarily has the authority to do that thing.

In terms of styling mandatory and discretionary authority, yellow may be a good option for discretionary, and salmon a good option for mandatory.

Should also think about whether there will be a need to specify the type of authority being assigned, such as `rulemaking`, `report`, `general`. Not every authority assigned would need to be categorized; only the ones that would likely be of use to the user-agents. In particular, identifying all instances of rulemaking authority would likely be helpful, as well as whether a report is required to be submitted. Perhaps all non-specific authority could bear the `general` type. The attribute value could then be three parts: `[to whom authority is assigned]/[mandatory or discretionary]/[type]` (not necessarily in that order).

Another option is simply have three different `data-*` attributes. Perhaps something like:
* `data-auth-to` = to whom authority is assigned
* `data-auth-mode` = whether the authority so assigned is discretionary or mandatory ("mode" is a play on the fact that authority is typically assigned via the use of a modal verb, such as shall, must, may, etc.)
* `data-auth-type` = the type of authority being assigned.

# For identifying special content types.

Thinking specifically of sections in which one or more term is defined.

Terms defined in statutes typically consist of at least three elements: (1) the term being defined; (2) a verb; and (3) the definition of the term.

Verbs include:
* "means" - e.g., 42 U.S.C. &sect;&nbsp;13102(3) (defining "toxic chemical")
* "shall mean"
* "refers to" - e.g., 42 U.S.C. &sect;&nbsp;13102(7) (defining "SIC codes")
* "includes"
* "includes, but is not limited to"
* "does not include" - e.g., 42 U.S.C. &sect;&nbsp;13102(5)(B) (defining exclusion to "source reduction")

Some terms are defined using more than one verb. An example of this is the definition of the term "source reduction" in [42 U.S.C. &sect;&nbsp;13102(5)](uscode.house.gov/view.xhtml?req=granuleid:USC-prelim-title42-section13102&num=0&edition=prelim). The definition begins by stating what the term "means." The definition then states what the term "includes." The definition then concludes by stating what the term "does not include."
