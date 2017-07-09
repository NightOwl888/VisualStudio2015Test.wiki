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

`index-check` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index check <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index check test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# copy-segments

### Name

`index-copy-segments` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index copy-segments <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index copy-segments test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# delete-segments

### Name

`index-delete-segments` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index delete-segments <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index delete-segments test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# extract-cfs

### Name

`index-extract-cfs` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index extract-cfs <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index extract-cfs test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# fix

### Name

`index-fix` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index fix <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index fix test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# list-cfs

### Name

`index-list-cfs` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index list-cfs <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index list-cfs test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# list-high-freq-terms

### Name

`index-list-high-freq-terms` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index list-high-freq-terms <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index list-high-freq-terms test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# list-segments

### Name

`index-list-segments` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index list-segments <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index list-segments test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# list-taxonomy-stats

### Name

`index-list-taxonomy-stats` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index list-taxonomy-stats <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index list-taxonomy-stats test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# list-term-info

### Name

`index-list-term-info` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index list-term-info <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index list-term-info test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# merge

### Name

`index-merge` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index merge <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index merge test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`


---------------------------------

# split

### Name

`index-split` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index split <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index split test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`

---------------------------------

# upgrade

### Name

`index-upgrade` - Compiles a stemmer table for the Egothor stemmer in the Lucene.Net.Analysis.Stempel project.

### Synopsis

```
dotnet lucene-cli.dll index upgrade <STEMMING_ALGORITHM> <STEMMER_TABLE_FILE> [-e|--encoding]
```

### Description

See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

### Arguments

`STEMMING_ALGORITHM`

The name of the desired stemming algorithm to use. Possible values are `Multi` (which changes the stemmer to use the  MultiTrie2 rather than a Trie class to store its data) or `0` which instructs the stemmer to store the original data. Any other supplied value will use the default algorithm. See the [Egothor project documentation](http://egothor.sourceforge.net/) for more information.

`STEMMER_TABLE_FILE`

The path to a file containing a stemmer table. Multiple values can be supplied separated by a space.

### Options

`-e|--encoding <ENCODING>`

The file encoding used by the stemmer files. If not supplied, the default value is `UTF-8`. Note this value can alternatively be supplied by setting the environment variable `egothor.stemmer.charset`.

### Example

`dotnet lucene-cli.dll index upgrade test X:\stemmer-data\table1.txt X:\stemmer-data\table2.txt`

