# Java Regexp Annotator ##

## Overview  ##

The Java Regexp Annotator PR offfers an easy way to use Java regular expression to annotate document text. Different binding groups of the regular expression can be annotated in different ways by the same rule and can be used to set the values of features of the created annotations. The Java regular expressions can be built in a structured way by defining macros which can be re-used in several regular expressions.

## Init Time Parameters ##

* `patternFileURL` (URL, no default): the URL of a file containing the java regular expression pattern rules. See [Pattern File](#patternfile) below.

## Runtime Parameters ##

* `outputASName` (String, default="" for the default annotation set): the name of the annotation set where the generated annotations should be stored (default: empty, representing the default annotation set)
* `overlappingMatches` (boolean, false): If set to true, after a successful match, the next offset is considered for a new match, if set to false, the offset following the longest match of any rule.
* `matchPreference` (enumeration, default: LONGEST_LASTRULE): allows to choose one of the following values:
* `ALL`: all rules that match at some position will be applied
* `FIRSTRULE`: the first rule that matches is applied, even if the match is shorter than for some other rule
* `LASTRULE`: the last rule that matches is applied, even if the match is shorter than for some other rule
* `LONGEST_FIRSTRULE`: of all the rules that produce a longest match, the first one is applied
* `LONGEST_LASTRULE`: of all the rules that produce a longest match, the last one is applied
* `LONGEST_ALLRULES`: all rules that produce a longest match are applied 

## <a name="patternfile"></a> Pattern File Format ##

## Examples ##

### Example 1 ###

The following rule matches any of three possible strings, creating the annotation type "EmailAddress" and setting the feature "which" to the constant value "mine" for the first address and to "alternate" for the other two addresses. Also it sets the feature "string" to the actual address:
```
|(my.name@somewhere.com)
|(myother.name@somewhere.com)
|(my.name@somewhereelse.com)
1 => EmailAddress which="mine",string=$0
2,3 => EmailAddress which="alternate",string=$0
```