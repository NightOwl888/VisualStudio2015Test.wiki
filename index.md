# index

## Description

Utilities to manage specialized analyzers.

## Commands

- [check](#check)
- [copy-segments](#copy-segments)
- [delete-segments](#delete-segments)
- [extract-cfs](#extract-cfs)
- [fix](#fix)
- [list-cfs](#list-cfs)
- [list-high-freq-terms](#list-high-freq-terms)
- [list-segments](#list-segments)
- [list-taxonomy-stats](#list-taxonomy-stats)
- [list-term-info](#list-term-info)
- [merge](#merge)
- [split](#split)
- [upgrade](#upgrade)

---------------------------------

# check

### Name

`index-check` - Checks an index for problematic segments.

### Synopsis

```
dotnet lucene-cli.dll index check [<INDEX_DIRECTORY>] [-v|--verbose] [-c|--cross-check-term-vectors] [-dir|--directory-type] [-s|--segment] [?|-h|--help]
```

### Description

Basic tool to check the health of an index. 

As this tool checks every byte in the index, on a large index it can take quite a long time to run.

### Arguments

`INDEX_DIRECTORY`

The path to the directory of the index to check. If omitted, it defaults to the current working directory.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-v|--verbose`

Enable verbose output.

`-c|--cross-check-term-vectors`

Cross-check term vectors.

`-dir|--directory-type <DIRECTORY_TYPE>`

The FSDirectory implementation to use. If ommitted, it defaults to the optimal FSDirectory for your OS platform.

`-s|--segment <SEGMENT>`

Only check the specified segment(s). This can be specified multiple times, to check more than one segment, eg --segment _2 --segment _a.

### Examples

`dotnet lucene-cli.dll index check X:\lucenenet-index -v -s _1j_Lucene41_0 -s _2u_Lucene41_0`

`dotnet lucene-cli.dll index check C:\taxonomy --directory-type MMapDirectory`


---------------------------------

# copy-segments

### Name

`index-copy-segments` - Copies segments from one index to another index.

### Synopsis

```
dotnet lucene-cli.dll index copy-segments <INPUT_DIRECTORY> <OUTPUT_DIRECTORY> <SEGMENT>[ <SEGMENT_2>...] [?|-h|--help]
```

### Description

This tool does file-level copying of segments files. This means it's unable to split apart a single segment into multiple segments. For example if your index is a single segment, this tool won't help.  Also, it does basic file-level copying (using simple FileStream) so it will not work with non FSDirectory Directory implementations.

### Arguments

`INPUT_DIRECTORY`

The directory of the index to copy.

`OUTPUT_DIRECTORY`

The directory of the destination index.

`SEGMENT`

The segments to copy, separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

### Example

`dotnet lucene-cli.dll index copy-segments X:\lucene-index X:\output _71_Lucene41_0`


---------------------------------

# delete-segments

### Name

`index-delete-segments` - Deletes segments from an index.

### Synopsis

```
dotnet lucene-cli.dll index delete-segments <INDEX_DIRECTORY> <SEGMENT>[ <SEGMENT_2>...] [?|-h|--help]
```

### Description

You can easily accidentally remove segments from your index, so be careful! Always make a backup of your index first.

### Arguments

`INDEX_DIRECTORY`

The directory of the index.

`SEGMENT`

The segments to delete, separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

### Example

`dotnet lucene-cli.dll index delete-segments X:\category-data _8c _83`


---------------------------------

# extract-cfs

### Name

`index-extract-cfs` - Extracts sub-files from a `.cfs` compound file.

### Synopsis

```
dotnet lucene-cli.dll index extract-cfs <CFS_FILE_NAME> [-dir|--directory-type] [?|-h|--help]
```

### Description

Extracts `.cfs` compound files (that were created using the CompoundFileDirectory from Lucene.Net.Misc) to the current working directory.

In order to make the extracted version of the index work, you have to copy the segments file from the compound index into the directory where the extracted files are stored.

### Arguments

`CFS_FILE_NAME`

The path to a `.cfs` compound file containing words to parse.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-dir|--directory-type <DIRECTORY_TYPE>`

The FSDirectory implementation to use. If ommitted, it defaults to the optimal FSDirectory for your OS platform.

### Examples

`dotnet lucene-cli.dll index extract-cfs X:\lucene-index\_81.cfs`

`dotnet lucene-cli.dll index extract-cfs X:\lucene-index\_64.cfs --directory-type SimpleFSDirectory`

---------------------------------

# fix

### Name

`index-fix` - Fixes an index by removing problematic segments.

### Synopsis

```
dotnet lucene-cli.dll index fix [<INDEX_DIRECTORY>] [-v|--verbose] [-c|--cross-check-term-vectors] [-dir|--directory-type] [--dry-run] [?|-h|--help]
```

### Description

Basic tool to write a new segments file that removes reference to problematic segments. As this tool checks every byte in the index, on a large index it can take quite a long time to run.

**WARNING:** This command should only be used on an emergency basis as it will cause documents (perhaps many) to be permanently removed from the index. Always make a backup copy of your index before running this! Do not run this tool on an index that is actively being written to. You have been warned!

### Arguments

`INDEX_DIRECTORY`

The directory of the index. If omitted, it defaults to the current working directory.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-v|--verbose`

Enables verbose output.

`-c|--cross-check-term-vectors`

Cross check term vectors.

`-dir|--directory-type <DIRECTORY_TYPE>`

The FSDirectory implementation to use. If omitted, it defaults to the optimal FSDirectory for your OS platform.

`--dry-run`

Doesn't change the index, but reports any actions that would be taken if this option were not supplied.

### Examples

`dotnet lucene-cli.dll index fix X:\product-index --verbose --dry-run`

`dotnet lucene-cli.dll index fix X:\product-index -c`

---------------------------------

# list-cfs

### Name

`index-list-cfs` - Lists sub-files from a `.cfs` compound file.

### Synopsis

```
dotnet lucene-cli.dll index list-cfs <CFS_FILE_NAME> [-dir|--directory-type] [?|-h|--help]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index list-cfs test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# list-high-freq-terms

### Name

`index-list-high-freq-terms` - Lists the top `N` most frequent terms by document frequency.

### Synopsis

```
dotnet lucene-cli.dll index list-high-freq-terms <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding] [?|-h|--help]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index list-high-freq-terms test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# list-segments

### Name

`index-list-segments` - Lists segments in an index.

### Synopsis

```
dotnet lucene-cli.dll index list-segments <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding] [?|-h|--help]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index list-segments test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# list-taxonomy-stats

### Name

`index-list-taxonomy-stats` - Displays the taxonomy statistical informatino for a taxonomy index.

### Synopsis

```
dotnet lucene-cli.dll index list-taxonomy-stats <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding] [?|-h|--help]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index list-taxonomy-stats test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# list-term-info

### Name

`index-list-term-info` - Gets document frequency and total number of occurrences.

### Synopsis

```
dotnet lucene-cli.dll index list-term-info <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding] [?|-h|--help]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index list-term-info test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# merge

### Name

`index-merge` - Merges multiple indexes into a single index.

### Synopsis

```
dotnet lucene-cli.dll index merge <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding] [?|-h|--help]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index merge test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# split

### Name

`index-split` - Splits an index into multiple parts.

### Synopsis

```
dotnet lucene-cli.dll index split <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding] [?|-h|--help]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index split test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`

---------------------------------

# upgrade

### Name

`index-upgrade` - Upgrades all segments of an index from previous Lucene.Net versions to the current segment file format.

### Synopsis

```
dotnet lucene-cli.dll index upgrade <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding] [?|-h|--help]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index upgrade test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`

