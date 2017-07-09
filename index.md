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

<code>dotnet lucene-cli.dll index check [<INDEX_DIRECTORY>] [-v|--verbose] [-c|--cross-check-term-vectors] [-dir|--directory-type] [-s|--segment] [?|-h|--help]</code>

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

Check the index located at `X:\lucenenet-index\` verbosely, scanning only the segments named `_1j_Lucene41_0` and `_2u_Lucene41_0` for problems:

<code>dotnet lucene-cli.dll index check X:\lucenenet-index -v -s _1j_Lucene41_0 -s _2u_Lucene41_0</code>

Check the index located at `C:\taxonomy\` using the `MMapDirectory` memory-mapped directory implementation:

<code>dotnet lucene-cli.dll index check C:\taxonomy --directory-type MMapDirectory</code>


---------------------------------

# copy-segments

### Name

`index-copy-segments` - Copies segments from one index to another index.

### Synopsis

<code>dotnet lucene-cli.dll index copy-segments <INPUT_DIRECTORY> <OUTPUT_DIRECTORY> <SEGMENT>[ <SEGMENT_2>...] [?|-h|--help]</code>

### Description

This tool does file-level copying of segments files. This means it's unable to split apart a single segment into multiple segments. For example if your index is a single segment, this tool won't help.  Also, it does basic file-level copying (using simple FileStream) so it will not work with non FSDirectory Directory implementations.

### Arguments

`INPUT_DIRECTORY`

The directory of the index to copy.

`OUTPUT_DIRECTORY`

The directory of the destination index.

`SEGMENT, SEGMENT_2`

The segments to copy, separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

### Example

Copy the `_71_Lucene41_0` segment from the index located at `X:\lucene-index` to the index located at `X:\output`:

<code>dotnet lucene-cli.dll index copy-segments X:\lucene-index X:\output _71_Lucene41_0</code>


---------------------------------

# delete-segments

### Name

`index-delete-segments` - Deletes segments from an index.

### Synopsis

<code>dotnet lucene-cli.dll index delete-segments <INDEX_DIRECTORY> <SEGMENT>[ <SEGMENT_2>...] [?|-h|--help]</code>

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

Delete the segments named `_8c` and `_83` from the index located at `X:\category-data\`:

<code>dotnet lucene-cli.dll index delete-segments X:\category-data _8c _83</code>


---------------------------------

# extract-cfs

### Name

`index-extract-cfs` - Extracts sub-files from a `.cfs` compound file.

### Synopsis

<code>dotnet lucene-cli.dll index extract-cfs <CFS_FILE_NAME> [-dir|--directory-type] [?|-h|--help]</code>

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

Extract the files from the compound file at `X:\lucene-index\_81.cfs` to the current working directory:

<code>dotnet lucene-cli.dll index extract-cfs X:\lucene-index\_81.cfs</code>

Extract the files from the compound file at `X:\lucene-index\_64.cfs` to the current working directory using the `SimpleFSDirectory` implementation:

<code>dotnet lucene-cli.dll index extract-cfs X:\lucene-index\_64.cfs --directory-type SimpleFSDirectory</code>

---------------------------------

# fix

### Name

`index-fix` - Fixes an index by removing problematic segments.

### Synopsis

<code>dotnet lucene-cli.dll index fix [<INDEX_DIRECTORY>] [-v|--verbose] [-c|--cross-check-term-vectors] [-dir|--directory-type] [--dry-run] [?|-h|--help]</code>

### Description

Basic tool to write a new segments file that removes reference to problematic segments. As this tool checks every byte in the index, on a large index it can take quite a long time to run.

> **WARNING:** This command should only be used on an emergency basis as it will cause documents (perhaps many) to be permanently removed from the index. Always make a backup copy of your index before running this! Do not run this tool on an index that is actively being written to. You have been warned!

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

The `FSDirectory` implementation to use. If omitted, it defaults to the optimal `FSDirectory` for your OS platform.

`--dry-run`

Doesn't change the index, but reports any actions that would be taken if this option were not supplied.

### Examples

Check what a fix operation would do if run on the index located at `X:\product-index\`, using verbose output:

<code>dotnet lucene-cli.dll index fix X:\product-index --verbose --dry-run</code>

Fix the index located at `X:\product-index` and cross check term vectors:

<code>dotnet lucene-cli.dll index fix X:\product-index -c</code>

---------------------------------

# list-cfs

### Name

`index-list-cfs` - Lists sub-files from a `.cfs` compound file.

### Synopsis

<code>dotnet lucene-cli.dll index list-cfs <CFS_FILE_NAME> [-dir|--directory-type] [?|-h|--help]</code>

### Description

Prints the filename and size of each file within a given `.cfs` compound file. The .cfs compound file format is created using the CompoundFileDirectory from Lucene.Net.Misc.

### Arguments

`CFS_FILE_NAME`

The `.cfs` compound file containing words to parse.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-dir|--directory-type <DIRECTORY_TYPE>`

The `FSDirectory` implementation to use. If omitted, defaults to the optimal `FSDirectory` for your OS platform.

### Example

Lists the files within the `X:\categories\_53.cfs` compound file using the `NIOFSDirectory` directory implementation:

<code>dotnet lucene-cli.dll index list-cfs X:\categories\_53.cfs -dir NIOFSDirectory</code>


---------------------------------

# list-high-freq-terms

### Name

`index-list-high-freq-terms` - Lists the top *N* most frequent terms by document frequency.

### Synopsis

<code>dotnet lucene-cli.dll index list-high-freq-terms [<INDEX_DIRECTORY>] [-t|--total-term-frequency] [-n|--number-of-terms] [-f|--field] [?|-h|--help]</code>

### Description

Extracts the top *N* most frequent terms (by document frequency) from an existing Lucene index and reports their
document frequency.

### Arguments

`INDEX_DIRECTORY`

The directory of the index. If omitted, it defaults to the current working directory.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-t|--total-term-frequency`

Specifies that both the document frequency and term frequency are reported, ordered by descending total term frequency.

`-n|--number-of-terms <NUMBER>`

The number of terms to consider. If omitted, defaults to 100.

`-f|--field <FIELD>`

The field to consider. If omitted, considers all fields.

### Examples

List the high frequency terms in the index located at `F:\product-index\` on the `description` field, reporting both document frequency and term frequency:

<code>dotnet lucene-cli.dll index list-high-freq-terms F:\product-index --total-term-frequency --field description</code>

List the high frequency terms in the index located at `C:\lucene-index\` on the `name` field, tracking 30 terms:

<code>dotnet lucene-cli.dll index list-high-freq-terms C:\lucene-index --f name -n 30</code>

---------------------------------

# list-segments

### Name

`index-list-segments` - Lists segments in an index.

### Synopsis

<code>dotnet lucene-cli.dll index list-segments [<INDEX_DIRECTORY>] [?|-h|--help]</code>

### Description

After running this command to view segments, use [copy-segments](#copy-segments) to copy segments from one index directory to another or [delete-segments](#delete-segments) to remove segments from an index.

### Arguments

`INDEX_DIRECTORY`

The directory of the index. If omitted, it defaults to the current working directory.

### Options

`?|-h|--help`

Prints out a short help for the command.

### Example

List the segments in the index located at `X:\lucene-index\`:

<code>dotnet lucene-cli.dll index list-segments X:\lucene-index</code>


---------------------------------

# list-taxonomy-stats

### Name

`index-list-taxonomy-stats` - Displays the taxonomy statistical information for a taxonomy index.

### Synopsis

<code>dotnet lucene-cli.dll index list-taxonomy-stats [<INDEX_DIRECTORY>] [-tree|--show-tree] [?|-h|--help]</code>

### Description

Prints how many ords are under each dimension.

### Arguments

`INDEX_DIRECTORY`

The directory of the index. If omitted, it defaults to the current working directory.

> **NOTE:** This directory must be a facet taxonomy directory for the command to succeed.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-tree|--show-tree`

Recursively lists all descendant nodes.

### Example

List the taxonomy statistics from the index located at `X:\category-taxonomy-index\`, viewing all descendant nodes:

<code>dotnet lucene-cli.dll index list-taxonomy-stats X:\category-taxonomy-index -tree</code>


---------------------------------

# list-term-info

### Name

`index-list-term-info` - Gets document frequency and total number of occurrences of a term.

### Synopsis

<code>dotnet lucene-cli.dll index list-term-info <INDEX_DIRECTORY> <FIELD> <TERM> [?|-h|--help]</code>

### Description

Gets document frequency and total number of occurrences (sum of the term frequency for each document) of a term.

### Arguments

`INDEX_DIRECTORY`

The directory of the index.

`FIELD`

The field to consider.

`TERM`

The term to consider.

### Options

`?|-h|--help`

Prints out a short help for the command.

### Example

List the term information from the index located at `C:\project-index\`:

<code>dotnet lucene-cli.dll index list-term-info C:\project-index</code>


---------------------------------

# merge

### Name

`index-merge` - Merges multiple indexes into a single index.

### Synopsis

<code>dotnet lucene-cli.dll index merge <OUTPUT_DIRECTORY> <INPUT_DIRECTORY> <INPUT_DIRECTORY_2>[ <INPUT_DIRECTORY_N>...] [?|-h|--help]</code>

### Description

Merges the the input index directories into a combined index at the output directory path.

### Arguments

`OUTPUT_DIRECTORY`

The output directory to merge the input indexes into.

`INPUT_DIRECTORY, INPUT_DIRECTORY_2, INPUT_DIRECTORY_N`

Two or more input index directories, separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

### Example

Merge the indexes `C:\product-index1` and `C:\product-index2` into an index located at `X:\merged-index`:

<code>dotnet lucene-cli.dll index merge X:\merged-index C:\product-index1 C:\product-index2</code>


---------------------------------

# split

### Name

`index-split` - Splits an index into multiple equal parts.

### Synopsis

<code>dotnet lucene-cli.dll index split <OUTPUT_DIRECTORY> <INPUT_DIRECTORY>[ <INPUT_DIRECTORY_2>...] [-n|--number-of-parts] [-s|--sequential] [?|-h|--help]</code>

### Description

Splits the input index into multiple equal parts. The method employed here uses IndexWriter.AddIndexes(IndexReader[]) where the input data comes from the input index with artificially applied deletes to the document ids that fall outside the selected partition.

Deletes are only applied to a buffered list of deleted documents and don't affect the source index. This tool works also with read-only indexes.

The disadvantage of this tool is that source index needs to be read as many times as there are parts to be created. The multiple passes may be slow.

> **NOTE:** This tool is unaware of documents added automatically via IndexWriter.AddDocuments(IEnumerable&lt;IEnumerable&lt;IIndexableField&gt;&gt;, Analyzer) or IndexWriter.UpdateDocuments(Term, IEnumerable&lt;IEnumerable&lt;IIndexableField&gt;&gt;, Analyzer), which means it can easily break up such document groups.

### Arguments

`OUTPUT_DIRECTORY`

Path to output directory to contain partial indexes.

`INPUT_DIRECTORY, INPUT_DIRECTORY_2`

The path of the source index, which can have deletions and can have multiple segments (or multiple readers). Multiple values can be supplied separated by a space.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-n|--number-of-parts <NUMBER>`

The number of parts (output indices) to produce. If omitted, defaults to 2.

`-s|--sequential`

Sequential doc-id range split (default is round-robin).

### Example

Splits the 

Split the index located at `X:\old-index\` sequentially, placing the resulting 2 indices into the `X:\new-index\` directory:

<code>dotnet lucene-cli.dll index split X:\new-index X:\old-index --sequential</code>

Split the index located at `T:\in\` into 4 parts and place them into the `T:\out\` directory:

<code>dotnet lucene-cli.dll index split T:\out T:\in -n 4</code>

---------------------------------

# upgrade

### Name

`index-upgrade` - Upgrades all segments of an index from previous Lucene.Net versions to the current segment file format.

### Synopsis

<code>dotnet lucene-cli.dll index upgrade [<INDEX_DIRECTORY>] [-d|--delete-prior-commits] [-v|--verbose] [-dir|--directory-type] [?|-h|--help]</code>

### Description

This tool keeps only the last commit in an index; for this reason, if the incoming index has more than one commit, the tool refuses to run by default. Specify --delete-prior-commits to override this, allowing the tool to delete all but the last commit. 

Specify an FSDirectory implementation through the --directory-type option to force its use. If not qualified by an AssemblyName, the Lucene.Net.dll assembly will be used. 

> **WARNING:** This tool may reorder document IDs! Be sure to make a backup of your index before you use this. Also, ensure you are using the correct version of this utility to match your application's version of Lucene.Net. This operation cannot be reversed.

### Arguments

`INDEX_DIRECTORY`

The directory of the index. If omitted, it defaults to the current working directory.

### Options

`?|-h|--help`

Prints out a short help for the command.

`-d|--delete-prior-commits`

Deletes prior commits.

`-v|--verbose`

Verbose output.

`-dir|--directory-type <DIRECTORY_TYPE>`

The `FSDirectory` implementation to use. Defaults to the optional `FSDirectory` for your OS platform.

### Examples

Upgrade the index format of the index located at `X:\lucene-index\` to the same version as this tool, using the `SimpleFSDirectory` implementation:

<code>dotnet lucene-cli.dll index upgrade X:\lucene-index -dir SimpleFSDirectory</code>

Upgrade the index located at `C:\indexes\category-index\` verbosely, deleting all but the last commit:

<code>dotnet lucene-cli.dll index upgrade C:\indexes\category-index --verbose --delete-prior-commits</code>
