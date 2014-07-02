# Extended Gazetteer

This processing resource works similar to the DefaultGazetteer included in the GATE distribution: it will read one or more gazetteer list files which may or may not contain feature values and use those lists to identify and annotate text spans in a document which match one or more of the entries in the lists. However, this implementation is also different in several important ways from the DefaultGazetteer:
* it scales much better to very large gazetteer lists: with the same amount of availabel memory, it can read in lists with many more gazetteer entries
* it caches the binary representation of the loaded gazetteer lists: after successfully reading in all the gazetteer lists this PR will save a binary cache (a file with the file extension ".gazbin") and will only load that cache when it is found from then on. Loading data from the cache file is much faster and requires less memory. See [Caching](#caching) below.
* it can be used to annotate either the original document text (similar to the Default Gazetteer) or the "virtual document" created from the values of a specified annotation type (similar to how wrapping the Default Gazetteer inside the Flexible Gazetteer works). See [Indirect Annotation](#indirect) below.
* it requires "word annotations" (e.g. Token annotations) and "non-word/space" annotations (e.g. SpaceToken annotations) even when the original document text should get annotated. This is because the Extended Gazetteer uses the word/non-word annotations to determine where the word boundaries are while the Default Gazetteer has its own heuristics (which may not match whatever tokenisation strategy is used). In addition the Extended Gazetteer considers split annotations (gazetteer matches will never match a split annotation, even when indirect annotation is performed, thus e.g. preventing matches from crossing over sentence boundaries) and containing annotations (matches will only be found within any of the containing annotations in the document). The word annotations are also used to make "direct/indirect" annotation easier to choose: if not textFeature is specified, the underlying document is used, otherwise the value of that feature. Thus, the functionality of the Flexible Gazetteer is directly integrated in this PR.

## Init Time Parameters ##

* `configFileURL` (URL, no default): the URL of the configuration file (this must be a file: URL). This can either be a file with the extension `.def` which is similar to the format used by the GATE Default Gazetteer, or the new, more expressive YAML config file format (see [Configuration and List Files](#configfile) below).
* `caseSensitive` (boolean, default=true): if the gazetteer list entries should be stored in a case-normalized way and if the text should get case-normalized too before matching. This has to be an init time parameter because the internal data created will be different if `caseSensitive` is `false`. If `caseSensitive` is set to `false` all entries are converted to upper case. This will be done in a character-by-character fashion but the PR will also convert the whole entry, using the language specified as `caseConversionLanguage`. Thus, one-to-many case coversions (like German "ß"->"SS") and language specific conversions (like Turkish "i"->"İ") should work.
* `caseConversionLanguage` (String, default=en): The language to use when converting an entry to all-upper-case for case normalization, if case sensitive matching is turned off. 

NOTE: the parameter `gazetteerFeatureSeparator` which has been available in previous versions of this plugin has been removed. All gazetteer list files now *must* use the tab character for field separation.

## Runtime Parameters ##

## <a name="configfile"></a>Configuration and List Files ##

## <a name="caching"></a>Caching ##

## <a name="indirect"></a>Indirect Annotation ##

## Multithreading, Custom Duplication ##