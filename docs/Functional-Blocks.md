# Functional Blocks

Functional Blocks in StaticPHP allow you to create dynamic content without writing PHP. They are similar to using PHP functions but with a simplified syntax.

The Functional Blocks system can currently only be used in `PHP`, `HTML`, `MD`, and `CSS` files.

## Available Functional Blocks

- [The Loop Functional Block](#the-loop-functional-block)
- [The If Functional Block](#the-if-functional-block)
- [The Snippet Functional Block](#the-snippet-functional-block)

## Syntax

A Functional Block starts with an opening tag using the same delimiter as MetaData, followed by the block name, and then a set of key-value parameters within parentheses. The block is closed with an end tag, which is the word "end" followed by the block name, surrounded by the MetaData delimiter.

Here's an example:

```plaintext
--- func(key = "value", another-key = "another-value") ---

Put anything here.

--- endfunc ---
```

For those using differing opening and closing MetaData delimiters, assuming `{%` and `%}` as the opening and closing delimiter:

```plaintext
{% func( key = "value", another-key = "another-value" ) %}

Put anything here.

{% endfunc %}
```

The rest of this page will assume `---` for both the open and close delimiters to keep things simple, just remember to swap them out accordingly.

Back to [Available Functional Blocks](#available-functional-blocks).

## The Loop Functional Block

The `loop` block allows you to iterate through a list of items and display information for each item as you define.

- [Directory Contents](#directory-contents)
- [MetaData Lists Items](#metadata-list-items)

### Directory Contents

Use the `dir` parameter to loop through each file in a directory. You can specify an absolute path or a relative path (without a leading slash). Relative paths are relative to the location of the StaticPHP file, not the file containing the loop block.

- [Sorting Order](#sorting-order)
- [Outputing JSON](#outputting-json)
- [Ignoring Items](#ignoring-items)
- [Filtering Items](#filtering-items)
- [File Extensions](#file-extensions)

You can access MetaData within each file using placeholders prefixed with "loop" instead of "metadata."

Example:

```plaintext
--- loop(dir = "src/items") ---

Item Name: --- loop.item-name ---

--- endloop ---
```

For more information on setting MetaData in files and using placeholders, refer to the [MetaData](MetaData.md) page.

A special placeholder `--- loop.uri ---` is available when using the `dir` parameter, displaying the path to the current directory item for use in links.

#### Sorting Order

By default, items are sorted as the filesystem sorts them, typically in ascending order. You can change this by setting the `sort` parameter to either `ascending` or `descending`.

Example of sorting with `dir`:

```plaintext
--- loop(dir = "src/items", sort = "descending") ---

Item Name: --- loop.item-name ---

--- endloop ---
```

Back to [Directory Contents](#directory-contents).

#### Outputting JSON

You can make the loop results available as a JSON file by setting the `json` parameter to the desired file path. Similar to `dir`, this path can be relative to StaticPHP or absolute.

Example of JSON output:

```plaintext
--- loop(dir = "src/items", json = "src/api/items.json") ---

Item Name: --- loop.item-name ---

--- endloop ---
```

Back to [Directory Contents](#directory-contents).

#### Ignoring Items

You can specify additional items for the loop to ignore using the `ignores` parameter. This parameter takes a semicolon-separated list of items to ignore, optionally with spaces for readability.

Example of ignoring items:

```plaintext
--- loop(dir = "src/items", ignores = "ignore-this; ignore-that") ---

Item Name: --- loop.item-name ---

--- endloop ---
```

Back to [Directory Contents](#directory-contents).

#### Filtering Items

By default, any web page found in the specified directory will be listed, but you may want to filter this and only show certain ones. You can filter the items displayed in the rendered list using MetaData keys and values, and the `filter-key` and `filter-value` parameters.

Example of filtering items based on key alone.

```plaintext
--- loop( dir = "src/items", filter-key = "item-name" ) ---

Item Name: --- loop.item-name ---

--- endloop ---
```

In the above example, only items containing the MetaData key `item-name` fill be displayed.

Example of filtering items based on key and value.

```plaintext
--- loop( dir = "src/items", filter-key = "category", filter-value = "random" ) ---

Item Name: --- loop.item-name ---

--- endloop ---
```

Back to [Directory Contents](#directory-contents).

In the above example, only items containing the MetaData key `category` with a value of `random` fill be displayed. This is useful for blog post listings for a specific category.

#### File Extensions

By default, StaticPHP supports `.php`, `.html`, `.htm`, and `.md` files in directory loops, but you can customise this list using the `file-extensions` parameter and optionally specifying the `file-extensions-split` parameter as a delimiter within that list to split them up by.

For example, say you wanted to display a bunch of images on a page, you could do something like this.

```html
--- loop( dir = "src/items", file-extensions = ".png|.jpg", file-extensions-split = "|" ) ---
<p><img src="--- loop.uri ---" alt="--- loop.uri ---"></p>
--- endloop ---
```

The above will display all `.png` and `.jpg` files, one per line, using the HTML paragraph and image tags, with the file extensions split using the `|` character.

Please note that due to how Functional Blocks work, commas (`,`) cannot be used as delimiters.

You only need to include the `file-extensions-split` parameter if you have multiple file extensions you want to include, if there is only one in your case, you don't need to specify a splitting delimiter.

```html
--- loop( dir = "src/items", file-extensions = ".png" ) ---
<p><img src="--- loop.uri ---" alt="--- loop.uri ---"></p>
--- endloop ---
```

The above will display only `.png` files and does not use the `file-extensions-split` parameter.

**Wildcard - All Files**

You can even list every file within a directory using an asterisk as the file extensions value.

```html
--- loop( dir = "src/items", file-extensions = "*" ) ---
<p>--- loop.uri ---</p>
--- endloop ---
```

Ignored items will still be respected. More on [Ignoring Items](#ignoring-items).

Back to [Directory Contents](#directory-contents).

### MetaData List Items

You can define lists inside the MetaData block and then iterate through those items using the Loop Functional Block.

- [Splitting List Items](#splitting-list-items)

To iterate through each item in a MetaData List, define the list in the metadata block at the top of the page, then use the Loop Functional Block with the parameter `metadata` set to the value of the metadata key that holds the list, and use the `loop.item` placeholder to display the contents of that item.

```html
---
shopping_list:
- Bread
- Butter
- Milk
- Coffee
---

<ul>
    --- loop( metadata = "shopping_list" ) ---
        <li>--- loop.item ---</li>
    --- endloop ---
</ul>
```

Optionally display the delimiter of that item (`-`, `+`, `*`) with `--- loop.delimiter ---`.

```
---
change_log:
+ Added an awesome feature.
- Removed an unwanted feature.
* Fixed a buggy feature.
---

<ul>
    --- loop( metadata = "change_log" ) ---
        <li><b>--- loop.delimiter ---</b> --- loop.item ---</li>
    --- endloop ---
</ul>
```

#### Splitting List Items

Lists are more than simple values, they can be used to store multiple values in each list item. The number of values per list item is as far as your imagination takes it.

Set the `split` parameter to what you want to use as the delimiter for splitting items into multiple values.

Append an index number onto the end of the `loop.item` placeholder to determine which item you wish to output there, starting at `1` and counting upwards for each split value.

Here is a simple example of a navigation menu:

```html
---
nav_menu:
- Home :: /home :: Takes you to the home page.
- About :: /about :: All about the site.
- Contact :: /contact :: Details on how to get in touch.
---

<div class="nav-menu">
--- loop( metadata = "nav_menu", split = "::" ) ---
    <a href="--- loop.item.2 ---" title="--- loop.item.3 ---">--- loop.item.1 ---</a>
--- endloop ---
</div>
```

The above code should output something similar to this:

```html
<div class="nav-menu">

    <a href="/home" title="Takes you to the home page.">Home</a>

    <a href="/about" title="All about the site.">About</a>

    <a href="/contact" title="Details on how to get in touch.">Contact</a>

</div>
```

Back to [MetaData List Items](#metadata-list-items) or [Available Functional Blocks](#available-functional-blocks).

## The If Functional Block

The `if` functional block allows you to perform conditional checks on MetaData.

- [Example of Use](#example-of-use)
- [Checking the Key Only](#checking-the-key-only)
- [Negation Checking](#negation-checking)
- [Multiple Conditions](#multiple-conditions)

### Example of Use

Assume you have the following MetaData at the top of your home page file, indicating that this page is the home page.

```plaintext
---
current-page: home
---
```

You can perform a check that the current page is the home page using the following `if` functional block.

```html
--- if( current-page == "home" ) ---
    <p>This is the home page.</p>
--- endif ---
```

When the condition is true, it will output the content inside.

```html
<p>This is the home page.</p>
```

Back to [The If Functional Block](#the-if-functional-block).

### Checking the Key Only

The IF functional block can be used to only check if the key exists. Assume you want to output the page title, and have the following MetaData...

```plaintext
---
page-title: Welcome
---
```

You want to check if there is a title before displaying it, so you have the following if functional block...

```html
--- if( page-title ) ---
<h1>--- metadata.page-title ---</h1>
--- endif ---
```

When the condition is true, it will output the content inside.

```html
<h1>Welcome</h1>
```

Back to [The If Functional Block](#the-if-functional-block).

### Negation Checking

Check if a MetaData key is NOT set, or if the value of that key is NOT a specific value.

For example, check if the page does NOT have a title.

```html
--- if( !page-title ) ---
<p>There is no page title.</p>
--- endif ---
```

Another examaple, check if the current page is NOT `home`.

```html
--- if( current-page != "home" ) ---
<p>This is not the home page.</p>
--- endif ---
```

Back to [The If Functional Block](#the-if-functional-block).

### Multiple Conditions

Check if both conditions are true using the && operator.

```html
--- if( current-page == "home" && page-title == "Welcome" ) ---
<p>Welcome to the home page.</p>
--- endif ---
```

Check if either condition is true using the || operator.

```html
--- if( current-page == "home" || current-page == "about" ) ---
<p>Welcome to the website.</p>
--- endif ---
```

Combining both operators into one check.

```html
--- if( current-page == "home" && show-greeting == "true" || current-page == "about" && show-greeting == "true" ) ---
<p>Welcome to the website.</p>
--- endif ---
```

StaticPHP evaluates AND conditions before OR conditions, following PHP's operator precedence, so the above check is similar to writting this in PHP...

```php
if( ( $current_page == "home" && $show_greeting == "true" ) || ( $current_page == "about" && $show_greeting == "true" ) )
{
    echo "<p>Welcome to the website.</p>";
}
```

The if functional block is currently limited to this basic functionality. The functionality may get extended in the future.

Back to [The If Functional Block](#the-if-functional-block) or [Available Functional Blocks](#available-functional-blocks).

## The Snippet Functional Block

Snippet functional blocks are code snippets that can be defined in once place and reused anywhere on the page. If you want them to be usable on all pages, try putting them in a base layout. More on base layouts on the [MetaData](MetaData.md) page.

- [Defining a Snippet](#defining-a-snippet)
- [Using a Snippet](#using-a-snippet)

### Defining a Snippet

Each snippet has an identifier. This is so you can recall it later when you want to reuse it.

An example is as follows:

```html
--- snippet( id = "example" ) ---
<p>This is an example.</p>
--- endsnippet ---
```

Back to [The Snippet Functional Block](#the-snippet-functional-block).

### Using a Snippet

To use a snippet somewhere, the syntax is similar to MetaData Placeholders, except using the `snippet` prefix and the identifier for that snippet.

As an example, you can recall and reuse the above code snippet as follows:

```html
--- snippet.example ---
```

Find out more about MetaData Placeholders on the [MetaData](MetaData.md) page.

Back to [The Snippet Functional Block](#the-snippet-functional-block) or [Available Functional Blocks](#available-functional-blocks).

## More Features Coming Soon

Stay tuned for updates and additional features in the documentation.

