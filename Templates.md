TextMU implements a basic templating system that allows you to define preset TextMU strings containing named
 variables which get replaced by the arguments you provide each time you render the string to a Text object.
 
Variables are defined by encapsulating the variable name inside braces: `{my_variable}`  
Templates are created using the MarkupSpec object:

``` java
MarkupTemplate template = spec.template("[red](Some variable = {my_variable})";
```

To use the template, arguments are provided via the chaining method `.with("<variable_name>", <variable_value>)`  
For example:

``` java
MarkupTemplate template = spec.template("[red](Some variable = {my_variable})";
Text text = template.with("my_variable", 12345).render();
// Produces 'Some variable = 12345' in red text
```

Templates themselves can be provided as named arguments and called within other templates. Template variables are
 defined by prefixing a colon (`:`) to the variable name: `{:my_template_variable}`.  
This template will inherit the same set of arguments provided to the parent template during the render method.

A specific argument can be passed to the template by stating it's name _before_ the template definition: `{variable:template}`.
Arguments passed to a template in this way are named `.` (referenced as `{.}` in the target template).

Array and Iterable arguments are iterated over and each child element is passed to the template individually.  
If the argument happens to be a Map, each key/value pair is passed to the template with the names `.key` & `.value`.  
A separator String can be inserted between each child by providing a third parameter in the template definition:
 `{variable:template:separator}` (this is handy for rendering comma-separated lists and such).

``` java
private static void templates(CommandSource source, List<String> list, Map<Object, Object> map) {
    MarkupSpec spec = MarkupSpec.create();
    
    // Create a template that passes the elements of a list to a second template which defines how they are formatted
    MarkupTemplate listTemplate = spec.template("Example #1: [green](List: {list:element:, })");
    MarkupTemplate elementFormat = spec.template("[blue]({.})");
    Text text1 = listTemplate.with("element", elementFormat).with("list", list).render();
    source.sendMessage(text1);
    
    // Create a template that passes the key/value pairs of a map to a second template that defines how they are formatted
    MarkupTemplate mapTemplate = spec.template("Example #2: [red](Map: {map:entry:; }");
    MarkupTemplate entryFormat = spec.template("[yellow]({.key}={.value})");
    Text text2 = mapTemplate.with("entry", entryFormat).with("map", map).render();
    source.sendMessage(text2);
}
```