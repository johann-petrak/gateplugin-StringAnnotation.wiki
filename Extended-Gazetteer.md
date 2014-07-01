# Extended Gazetteer

This processing resource works similar to the DefaultGazetteer included in the GATE distribution: it will read one or more gazetteer list files which may or may not contain feature values and use those lists to identify and annotate text spans in a document which match one or more of the entries in the lists. However, this implementation is also different in several important ways from the DefaultGazetteer:
* it scales much better to very large gazetteer lists: with the same amount of availabel memory, it can read in lists with many more gazetteer entries
* it caches the binary representation of the loaded gazetteer lists: after successfully reading in all the gazetteer lists this PR will save a binary cache (a file with the file extension ".gazbin") and will only load that cache when it is found from then on. Loading data from the cache file is much faster and requires less memory. See [Caching](#caching) below.
* it can be used to annotate either the original document text (similar to the Default Gazetteer) or the "virtual document" created from the values of a specified annotation type (similar to how wrapping the Default Gazetteer inside the Flexible Gazetteer works). See [Indirect Annotation](#indirect) below.
* it requires "word annotations" (e.g. Token annotations) even when the original document text should get annotated. This is because the Extended Gazetteer uses the word/Token annotations together with SpaceToken annotations to determine where the word boundaries are while the Default Gazetteer has its own heuristics (which may not match whatever tokenisation strategy is used). In addition the Extended Gazetteer considers split annotations (gazetteer matches will never match a split annotation, even when indirect annotation is performed, thus e.g. preventing matches from crossing over sentence boundaries) and containing annotations (matches will only be found within any of the containing annotations in the document). 

## Init Time Parameters ##

## Runtime Parameters ##

## Gazetteer Config and List Files ##

## Caching ##

## Indirect Annotation ##

## Multithreading, Custom Duplication ##