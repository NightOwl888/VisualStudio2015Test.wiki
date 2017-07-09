# demo

## Description

Demos for various Lucene.Net functionality including C# code samples.

## Commands

- [associations-facets](#associations-facets)
- [distance-facets](#distance-facets)
- [expression-aggregation-facets](#expression-aggregation-facets)
- [index-files](#index-files)
- [multi-category-lists-facets](#multi-category-lists-facets)
- [range-facets](#range-facets)
- [search-files](#search-files)
- [simple-facets](#simple-facets)
- [simple-sorted-set-facets](#simple-sorted-set-facets)

---------------------------------

# associations-facets

### Name

`demo-associations-facets` - Shows example usage of category associations.

### Synopsis

<code>dotnet lucene-cli.dll demo associations-facets [-src|--view-source-code] [-out|--output-source-code] [?|-h|--help]</code>

### Options

`?|-h|--help`

Prints out a short help for the command.

`-src|--view-source-code`

Prints the source code to the console. Use `SPACE` or `n` to move to the next page of text, `ENTER` to scroll to the next line of text, `q` or `x` to quit.

`-out|--output-source-code <DIRECTORY>`

Outputs the source code to the specified directory.

### Example

<code>dotnet lucene-cli.dll demo associations-facets</code>


---------------------------------

# distance-facets

### Name

`demo-distance-facets` - Shows simple usage of dynamic range faceting, using the expressions module to calculate distance.

### Synopsis

<code>dotnet lucene-cli.dll demo distance-facets [-src|--view-source-code] [-out|--output-source-code] [?|-h|--help]</code>

### Options

`?|-h|--help`

Prints out a short help for the command.

`-src|--view-source-code`

Prints the source code to the console. Use `SPACE` or `n` to move to the next page of text, `ENTER` to scroll to the next line of text, `q` or `x` to quit.

`-out|--output-source-code <DIRECTORY>`

Outputs the source code to the specified directory.

### Example

<code>dotnet lucene-cli.dll demo distance-facets</code>

---------------------------------

# expression-aggregation-facets

### Name

`demo-expression-aggregation-facets` - Shows facets aggregation by an expression.

### Synopsis

<code>dotnet lucene-cli.dll demo expression-aggregation-facets [-src|--view-source-code] [-out|--output-source-code] [?|-h|--help]</code>

### Options

`?|-h|--help`

Prints out a short help for the command.

`-src|--view-source-code`

Prints the source code to the console. Use `SPACE` or `n` to move to the next page of text, `ENTER` to scroll to the next line of text, `q` or `x` to quit.

`-out|--output-source-code <DIRECTORY>`

Outputs the source code to the specified directory.

### Example

<code>dotnet lucene-cli.dll demo expression-aggregation-facets</code>


---------------------------------

# index-files

### Name

`demo-index-files` - Index all files under a directory.

### Synopsis

```
dotnet lucene-cli.dll demo index-files <INDEX_DIRECTORY> <SOURCE_DIRECTORY> [-u|--update] [?|-h|--help]
dotnet lucene-cli.dll demo index-files [-src|--view-source-code] [-out|--output-source-code]
```

### Description

This demo can be used to learn how to build a Lucene.Net index. After the index has been built, you can run the [search-files demo](#search-files) to run queries against it.

### Arguments

`INDEX_DIRECTORY`

The directory of the index.

`SOURCE_DIRECTORY`

The source directory containing the files to index. This directory will be analyzed recursively.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-u|--update`

Adds new documents to an existing index. If not supplied, any existing index in the `INDEX_DIRECTORY` will be overwritten.

`-src|--view-source-code`

Prints the source code to the console. Use `SPACE` or `n` to move to the next page of text, `ENTER` to scroll to the next line of text, `q` or `x` to quit.

`-out|--output-source-code <DIRECTORY>`

Outputs the source code to the specified directory.

### Example

Indexes the contents of `C:\Users\BGates\Documents\` and places the Lucene.Net index in `X:\test-index\`.

<code>dotnet lucene-cli.dll demo index-files X:\test-index C:\Users\BGates\Documents</code>


---------------------------------

# multi-category-lists-facets

### Name

`demo-multi-category-lists-facets` - Demonstrates indexing categories into different indexed fields.

### Synopsis

<code>dotnet lucene-cli.dll demo multi-category-lists-facets [-src|--view-source-code] [-out|--output-source-code] [?|-h|--help]</code>

### Options

`?|-h|--help`

Prints out a short help for the command.

`-src|--view-source-code`

Prints the source code to the console. Use `SPACE` or `n` to move to the next page of text, `ENTER` to scroll to the next line of text, `q` or `x` to quit.

`-out|--output-source-code <DIRECTORY>`

Outputs the source code to the specified directory.


### Example

<code>dotnet lucene-cli.dll demo multi-category-lists-facets</code>

---------------------------------

# range-facets

### Name

`demo-range-facets` - Shows simple usage of dynamic range faceting.

### Synopsis

<code>dotnet lucene-cli.dll demo range-facets [-src|--view-source-code] [-out|--output-source-code] [?|-h|--help]</code>

### Options

`?|-h|--help`

Prints out a short help for the command.

`-src|--view-source-code`

Prints the source code to the console. Use `SPACE` or `n` to move to the next page of text, `ENTER` to scroll to the next line of text, `q` or `x` to quit.

`-out|--output-source-code <DIRECTORY>`

Outputs the source code to the specified directory.

### Example

<code>dotnet lucene-cli.dll demo range-facets</code>

---------------------------------

# search-files

### Name

`demo-search-files` - Simple command-line based search demo.

### Synopsis

```
dotnet lucene-cli.dll demo search-files <INDEX_DIRECTORY> [-f|--field] [-r|--repeat] [-qf|--queries-file] [-q|--query] [--raw] [-p|--page-size] [?|-h|--help]
dotnet lucene-cli.dll demo search-files [-src|--view-source-code] [-out|--output-source-code]
```

### Description

Run the [index-files demo](#index-files) first to generate an index to search.

> NOTE: To run queries interactively in the console, omit both the `--queries-file` and the `--query` arguments.

### Arguments

`INDEX_DIRECTORY`

The directory of the index that has previously been created using the [index-files demo](#index-files).

### Options

`?|-h|--help`

Prints out a short help for the command.

`-f|--field <FIELD>`

The index field to use in the search. If not supplied, defaults to `contents`.

`-r|--repeat <NUMBER>`

Repeat the search and time as a benchmark.

`-qf|--queries-file <PATH>`

A file containing the queries to perform.

`-q|--query <QUERY>`

A query to perform.

`--raw`

Output raw format.

`-p|--page-size <NUMBER>`

Hits per page to display.

`-src|--view-source-code`

Prints the source code to the console. Use `SPACE` or `n` to move to the next page of text, `ENTER` to scroll to the next line of text, `q` or `x` to quit.

`-out|--output-source-code <DIRECTORY>`

Outputs the source code to the specified directory.

### Examples

Search the index located in the `X:\test-index` directory interactively, showing 15 results per page in raw format:

<code>dotnet lucene-cli.dll demo search-files X:\test-index -p 15 --raw</code>

Run the query "foobar" against the "path" field in the index located in the `X:\test-index` directory:

<code>dotnet lucene-cli.dll demo search-files X:\test-index --field path --query foobar</code>

---------------------------------

# simple-facets

### Name

`demo-simple-facets` - Shows simple usage of faceted indexing and searching.

### Synopsis

</code>dotnet lucene-cli.dll demo simple-facets [-src|--view-source-code] [-out|--output-source-code] [?|-h|--help]</code>

### Options

`?|-h|--help`

Prints out a short help for the command.

`-src|--view-source-code`

Prints the source code to the console. Use `SPACE` or `n` to move to the next page of text, `ENTER` to scroll to the next line of text, `q` or `x` to quit.

`-out|--output-source-code <DIRECTORY>`

Outputs the source code to the specified directory.

### Example

<code>dotnet lucene-cli.dll demo simple-facets</code>


---------------------------------

# simple-sorted-set-facets

### Name

`demo-simple-sorted-set-facets` - Shows simple usage of faceted indexing and search using SortedSetDocValuesFacetField and SortedSetDocValuesFacetCounts.

### Synopsis

<code>dotnet lucene-cli.dll demo simple-sorted-set-facets [-src|--view-source-code] [-out|--output-source-code] [?|-h|--help]</code>

### Options

`?|-h|--help`

Prints out a short help for the command.

`-src|--view-source-code`

Prints the source code to the console. Use `SPACE` or `n` to move to the next page of text, `ENTER` to scroll to the next line of text, `q` or `x` to quit.

`-out|--output-source-code <DIRECTORY>`

Outputs the source code to the specified directory.

### Example

<code>dotnet lucene-cli.dll demo simple-sorted-set-facets</code>


