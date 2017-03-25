The notation takes inspiration from the Markdown link format.  
A typical TextMU statement looks like the following:

`[parameters...](content)`

<sub>_Unlike Markdown links, the visible portion is placed on the right-hand side of the statement, within the parentheses
 `(..)`._</sub>

### Parameters:
Parameters represent the Colors, Styles, Actions that you want the 'content' text to have, and are separated by commas.
Notation characters used in a parameter (such as an open bracket '[') should be back-slash escaped `\[`, or encapsulated
 within [backticks](http://superuser.com/questions/254076/how-do-i-type-the-tick-and-backtick-characters-on-windows)
  `` ` `` to tell the parser to render it as normal text rather than to interpret as part of a statement.

Parameter | Description | Example
---|---|---
color | represented by the [color name or formatting code](http://minecraft.gamepedia.com/Formatting_codes) | `green` or `a`
style | represented by the [style name or formatting code](http://minecraft.gamepedia.com/Formatting_codes) | `bold` or `l`
show text | represented by a Markup statement | `[yellow](hover text!)`
suggest command | represented by a string starting with `./` | `./command`
run command | represented by a string starting with a forward-slash | `/command arg`
open url | represented by a url | `https://address.com`
insert text | represented by any other plain text string | `some plain text`

### Content
The content is the visible text to which color, style, and action arguments will be applied.  
Notation characters (such as an open bracket '[') should be back-slash escaped `\[`, or encapsulated within
 [backticks](http://superuser.com/questions/254076/how-do-i-type-the-tick-and-backtick-characters-on-windows) `` ` ``
 to tell the parser to render it as normal text rather than to interpret as part of a statement.

### Nested Statements
A statement can be used as a parameter and/or content to provide richer formatting to it's parent statement.
When used as a parameter, the nested statement acts as 'hover-able' text.
When used as content, the parameters of the nested statement override any of those of the parent.

## Examples
Examples |
:---|
`[green,italic](some italic, green text)`|
``[blue](Some escaped text: `[gold](example)`)``|
`plain text and then [green](some green text)`|
`plain text and then [green](some green text) and then plain text again`|
`[red](some red text with [yellow,underline](some yellow, underlined text) and some more red text)`|
`[yellow,underline,[green](click me!),https://github.com](some text that shows a hover message and opens a url)`|

Short-hand |
:---|
`[a,o](some italic, green text)`|
``[9](Some escaped text: `[6](example)`)``|
`plain text and then [a](some green text)`|
`plain text and then [a](some green text) and then plain text again`|
`[c](some red text with [e,n](some yellow, underlined text) and some more red text)`|
`[e,n,[a](click me!),https://github.com](some text that shows a hover message and opens a url)`|
