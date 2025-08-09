`data-auth-dept`

Identifies that the statutory provision assigns authority to the Department.

acceptable values: 
* `discretionary` = authority assigned is discretionary
* `mandatory` = authority assigned is mandatory

Or perhaps the `data-*` attribute should simply be `data-auth` to indicate that authority is being assigned, and then have the attribute value contain a two-level specification: `[to whom authority is assigned]/[whether such authority is mandatory or discretionary]`, e.g., `department/discretionary`.

The term "authority" seems to be the most appropriate one to generally refer to items that are considered both a "power" and a "duty." If someone has the power to perform an action, then that person also has the authority to perform that action. Similarly, if someone has a duty to do something, then that person necessarily has the authority to do that thing.

In terms of styling mandatory and discretionary authority, yellow may be a good option for discretionary, and salmon a good option for mandatory.