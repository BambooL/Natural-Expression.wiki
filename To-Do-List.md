## Syntax

New additions to the syntax design.

* **Add indent syntax** - Just concatenate everything indented in the end, but mandate indent syntax for readability. See SQL Script for a good example.
* **Add import term** - Basically takes in all statements from another file, essentially using it as a "library". Nothing complex.
* **Use stdrgx instead of compiler terms.** Makes them easier to work with and modify.
* **Use commas instead of AND.** - A clearer method of combining regex terms.

Example:

```
import stdrgx

# Grab a phone number 333-333-3333
let phone be repeat 3 digit,
	"-", 
	repeat 3 digit,
	"-",
	repeat 4 digit

let _expression be part1
```