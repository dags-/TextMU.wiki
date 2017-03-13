## Dependency Management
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

### Custom Permissions
You may wish to define your own set of permission nodes to suit your plugin's namespace. This can be done via the MarkupPerms class. Firstly, build a new MarkupPerms object using the MarkupPerms.Builder, and specify your permission nodes before building.

You can then use the MarkupPerms class to create new MarkupSpec for Subjects via the `MarkupPerms.createSpec` method:
```java
public void example(Subject subject) {
    // You'd probably want to keep a field reference of this in practice
    MarkupPerms perms = MarkupPerms.builder()
        .colorRoot("myplugin.markup.color") // the name of the color is appended, eg 'myplugin.markup.color.red'
        .styleRoot("myplugin.markup.style") // the name of the style is appended, eg 'myplugin.markup.style.bold'
        .insertText("myplugin.markup.text.insert")
        .showText("myplugin.markup.text.show")
        .build();

    MarkupSpec spec = perms.createSpec(subject);
}
```

### Templating
See [this page](https://github.com/dags-/TextMU/wiki/Templates) on templating.