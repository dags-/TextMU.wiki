## Depending on TextMU
See releases for the [latest version](https://github.com/dags-/TextMU/releases/latest).

### Gradle
```
repositories {
    ...
    maven {
        url 'https://jitpack.io'
    }
}

dependencies {
    ...
    compile ('com.github.dags-:TextMU:{insert_version}') {
        exclude module: 'spongeapi'
    }
}

// handle shading of dependencies
```
### Maven
```
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.dags-</groupId>
        <artifactId>TextMU</artifactId>
        <version>{insert_version}</version>
    </dependency>
</dependencies>

<!--- handle shading of dependencies --->
```

## Developing with TextMU
### Rendering/Deserialization
To parse TextMU strings you must obtain a MarkupSpec object.  
The MarkupSpec controls which features (colors, styles & actions) will be rendered in the output Text object.  
As shown in the following example, there are three different ways of obtaining a new MarkupSpec, each offering
 different ways of restricting formatting/actions.

``` java
public void example(Player player) {
    // All formatting colors/styles/actions allowed
    Text example0 = MarkupSpec.create().render("[green,underline](this is some green & underlined text!)");
    player.sendMessage(example0);

    // Restrict colors/styles/actions to those allowed by the Player's permissions
    Text example1 = MarkupSpec.create(player).render("[https://github.com](Click this text to open github)");
    player.sendMessage(example1);

    // Restrict colors/styles/actions to those set by the builder
    Text example2 = MarkupSpec.builder()
            .allow(TextColors.GREEN)
            .allow(TextStyles.ITALIC)
            .build()
            .render("[green,italic,bold](This text is green and italic, but not bold)");
    player.sendMessage(example2);
}
```
### Writing/Serialization
MarkupSpecs can also be used to write TextMU strings from Text objects.  
The same color/style/action rules are applied by the Spec when writing the TextMU string as they are when rendering
 them.

``` java
public void example(Text text, MarkupSpec spec) {
    // Write the given text to a TextMU string.
    // Formatting/Actions may be removed depending on what the Spec allows
    String exmaple0 = spec.write(text);
    System.out.println(example0);
}
```
### Templating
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