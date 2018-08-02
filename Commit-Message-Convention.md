
A commit message consists of a header, a body and a footer, separated by a blank line.

Any line of the commit message cannot be longer than 100 characters! This allows the message to be easier to read on github as well as in various git tools. Be concise.

**Format of the commit message**

```
<type>(<scope>): <subject> 
<BLANK LINE> 
<body> 
<BLANK LINE> 
<footer>

```

**Message Header**

----------

The message header is a single line that contains succinct description of the change containing a  **type**, an optional scope and a subject.

`<type>`  - describes the kind of change that this commit is providing.

-   feature
-   bug
-   chore
-   release
-   refactor
-   documentation
-   style
-   test

`<scope>`  - should be something specific to the commit change. For example:

-   costume
-   flight
-   fighting-style
-   fan-base
-   logo and so on.

`<subject>`  - a very short description of the change and should:

-   use present tense: "save" not "saved" or "saving"
-   not capitalize first letter i.e no "Carry to safety"
-   not end with a dot (.)

**Message body (optional)**

----------

If a body is to be written, it should be:

-   written in present tense.
-   include reason for change and difference in the previous behaviour

365gist

Tbaggery

**Message Footer**

----------

This should be used for referencing the issues using the following keywords: Start, Delivers, Fixes and Finishes. It should be written as:

`[(Finishes|Fixes|Delivers) #TRACKER_STORY_ID]`

or in a case of multiple issues:

`[Finishes #5438233, #5891837, #4988398]`

**Message Example**

----------

```
chore(badge): add travis readme badge

- add travis.yml file to project root directory
- configure travis
- add badge to project README.md file

[Delivers #130635935]
```