# Feature Gazetteer #8 

## Overview ##

The purpose of this gazetteer is to match gazetteer entries against the values of a feature of some annotations and then perform one of several possible actions (parameter `processingMode`) if a match is found:
* add features to the existing features of the annotation from the lookup
* add or overwrite featurs of the existing annotation from the lookup
* remove the annotation
* add a new annotation 

Other than with the indirect annotation mode of the ExtendedGazetteer PR, where all annotations together define a large text that is used for matching, the matching is done on an annotation-by-annotation basis: a match is attempted for the feature value of each annotation seperately.

This is useful for e.g. the following tasks:
* enrich annotations with information from a "lookup-gazetteer". For example, if tokens have a feature "root" and there is a gazetteer list that has as a feature the frequencies of english word roots in some corpus, the "add features" action can be used to enrich the token anntoations with word frequencies.
* filter annotations: For example, if there is a gazetteer of stopwords, the string or root feature of existing word/token annotations can be matched and the "remove annotation" action can be used to remove these annotations if a stopword is matched. 

## Parameters ##

## Init Time Parameters ##

## Runtime Parameters ##

* `containingAnnotationType` (String, no default): If an annotation type is given, then matching is done only within the span of such annotations. Matches will never span across the beginning or end of an containing annotation. Containing annotations should never overlap - if they do, results are undefined and this may cause a program exception.
* `matchAtStartOnly` (boolean, default=true): if true, then a match must be found at the start of the value of the feature, if false, a match may start anywhere.
* `matchAtEndOnly` (boolean, default=true): if true, then a match must be found that ends at the end of the value of the feature, if false, amatch may end anywhere.
* `inputAnnotationSet` (String, default=default annotation set): if specified, use the annotation set with that name instead of the default annotation set.
* `outputAnnotationSet` (string, default=default annotation set): if specified, use the annotation set with that name isntead of the default annotation set for new annotations. Ignored if a `processingMode` is used that does not create annotations.
* `outputAnnotationType` (string, no default): if this is set, it will be used as the annotation type for all created annotations. If it is not set, then the annotation type defined in the config file for this list is used, and if that is also empty, "Lookup" is used.
* `processingMode` (enumeration, default=AddFeatures): can be one of the following:
  * `AddFeatures`: all features from the def file or the gazetteer entry which are not already present in the annotation are added
  * `OverwriteFeatures`: all features from the def file or the gazetteer entry are set in the annotation, if they were already present, they are overwritten with the new values
  * `RemoveAnnotation`: the annotation is deleted from the input annotation set
  * `AddNewAnnotation`: a new annotation is addded to the output annotation set 
* `textFeature` (String, default: string, required): the name of a feature of the word annotation which is used for matching. If at least one gazetteer entry can be matched against the value of this feature (depending on the fullMatchesOnly parameter), then the chosen processingMode action is performed.
* `wordAnnotationType` (String, default=Token): the annotation type that is used for matching. 
