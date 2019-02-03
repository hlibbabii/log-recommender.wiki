=== EN_ONLY

This parameter defines whether non-English words/non-English parts of the file should be replaced with `<non-eng>` / `<non-eng-content>` placeholders (See more details ...)

==== Possible values:

* `0` [non eng] - non-English words/parts of the file are kept as they are;
* `1` [en only]- non-English words/part of the file are replaced with placeholders.

=== Connection with Lower/Upper-case

=== COM_STR

This parameter defines whether strings and comments should be replaced with placeholders. Strings can be replaced with  `<str>` placeholders,  one-line-comments with  `<one-line-comment>` placeholders, and Multi-Line comments with `<multiline-comment>` placeholders.

==== Possible values:
* `0` [comments+strings] - all strings and comments are kept as they are
* `1` [strings, NO comments]- strings are kept as they are, all the comments are replaced with placeholders
* `2` [NO strings, NO comments]- all the strings and comments are replaced with placeholders

=== SPLIT
This parameter defines if the words should be split into subword, and if yes, how they should be split.

For details on different splitting approaches please see ...

==== Possible values:
* `0` [NO splitting]- No splitting is done
* `1` [camel+underscore]- came-case and underscore splitting are applied
* `2` [camel+underscore+numbers]- same as `1` plus splitting of numbers into digits
* `3` [camel+underscore+numbers+heuristic]- same as `2` plus splitting based on dictionary and frequencies-based heuristic (see ...)
* `4` [camel+underscore+bpe 5000]- words are split with bpe (byte-pair encoding) with `n_merges=5000` (see ... for more details about bpe)
* `5` [camel+underscore+bpe 1000]- words are split with bpe (byte-pair encoding) with `n_merges=5000` (see ... for more details about bpe)
* `6` [camel+underscore+bpe 10000]- words are split with bpe (byte-pair encoding) with `n_merges=5000` (see ... for more details about bpe)

=== SPLIT_REPR
This parameter defines the approach that is taken to represent split words. Please see ... for information about the approaches.

==== Possible values:
* `0` [separators]- separators approach is taken
* `1` [doundaries]- boundaries approach is taken

==== Connection to SPLIT:
For SPLIT = `0`: 
Split parameter will have no effect and for both `SPLIT_REPR = 0` and `SPLIT_REPR = 1` the same output will be produced.

For SPLIT = `1`:
Usage of `SPLIT_REPR = 1` is obsolete 

For SPLIT = `{2,3,4,5,6}`:
Generally speaking, the more subwords words on average are split into, the more beneficial will be the usage of boundaries approach in terms of the number of tokens.  

=== TABS_NEWLINES
This parameter defines whether tabs and newlines should be kept.

==== Possible values: 
* `0` [newlines + tabs] - newlines and tabs are kept
* `1` [NO newlines and tabs]- newlines and tabs are removed


== Not supported Combinations:

`NO_SPL=0` and `EN_ONLY=1`


For simplicity, the PrepConfig can be encoded into a string of digits where every digit corresponds to the value of a preprocess parameter.

E.g. 12411 means:

EN_ONLY = 1
COM_STR = 2
SPLIT = 4
SPLIT_REPR = 1
TABS_NEWLINES = 1

(This should go to Appendix?)

.Example:
[source, java]
void test_WordUeberraschungPrinter() {
    if (eps >= 0.345e+4) { // FIXME
        printWord("     ...     Überraschung");
    }
}

00000
[source, python]
----
['void', 'test_WordUeberraschungPrinter', '(', ')', '{', '\n', 
'\t', 'if', '(', 'eps', '>=', '0.345e+4', ')', '`l', '{', '//', '`<caps>', 'fixme', '\n', 
'\t', '\t', 'printWord', '(', '"', '.', '.', '.', '<cap>', 'überraschung', '"', ')', ';', '\n', 
'\t', '}', 'l`', '\n', 
'}']
----

11101
[source, python]
----
['void', 'test', '<us>', '<cap>', 'word', '<cc>', 'ueberraschung', '<cc>', 'printer', '(', ')', '{', 
'if', '(', 'eps', '>=', '0.345e+4', ')', '`l', '{', '//', '`<caps>', 'fixme', 
'print', '<cc>', 'word', '(', '"', '.', '.', '.', '<cap>', '<non-eng>', '"', ')', ';', 
'}', 'l`',
'}']
----

02201
[source, python]
----
['void', 'test', '<us>', '<cap>', 'word', '<cc>', 'ueberraschung', '<cc>', 'printer', '(', ')', '{', 
'if', '(', 'eps', '>=', '0', '<sc>', '.', '<sc>', '3', '<sc>', '4', '<sc>', '5', '<sc>', 'e', '<sc>', '+', '<sc>', '4', ')', '`l', '{', '//', '`<caps>', 'fixme', 
'print', '<cc>', 'word', '(', '"', '.', '.', '.', '<cap>', 'überraschung', '"', ')', ';', 
'}', 'l`', 
'}']
----

00411
[source, python]
----
['void', '<cc>', 'test', '<us>', '<cap>', 'word', '<cc>', 'u', 'e', 'b', 'e', 'r', 'r', 'a', 's', 'c', 'h', 'u', 'n', 'g', '<cc>', 'printer', '</w>', '(', ')', '{', 
'if', '(', '<cc>', 'ep', 's', '</w>', '>=', '<cc>', '0', '.', '3', '4', '5', 'e', '+', '4', '</w>', ')', '`l', '{', '//', '<cc>', '`<caps>', 'fix', 'me', '</w>', 
'<cc>', 'print', '<cc>', 'word', '</w>', '(', '"', '.', '.', '.', '<cc>', '<cap>', 'ü', 'b', 'e', 'r', 'r', 'a', 's', 'c', 'h', 'u', 'n', 'g', '</w>', '"', ')', ';',
'}', 'l`', 
'}']
----

00511
[source, python]
----
['void', '<cc>', 'test', '<us>', '<cap>', 'word', '<cc>', 'u', 'e', 'b', 'e', 'r', 'r', 'a', 's', 'c', 'h', 'u', 'n', 'g', '<cc>', 'pr', 'inter', '</w>', '(', ')', '{', 
'if', '(', '<cc>', 'ep', 's', '</w>', '>=', '<cc>', '0', '.', '3', '4', '5', 'e', '+', '4', '</w>', ')', '`l', '{', '//', '<cc>', '`<caps>', 'fix', 'me', '</w>', 
'<cc>', 'print', '<cc>', 'word', '</w>', '(', '"', '.', '.', '.', '<cc>', '<cap>', 'ü', 'b', 'e', 'r', 'r', 'a', 's', 'c', 'h', 'u', 'n', 'g', '</w>', '"', ')', ';', 
'}', 'l`', 
'}']
----

00611
[source, python]
----
['void', '<cc>', 'test', '<us>', '<cap>', 'word', '<cc>', 'u', 'e', 'b', 'e', 'r', 'r', 'a', 's', 'c', 'h', 'u', 'n', 'g', '<cc>', 'printer', '</w>', '(', ')', '{', 
'if', '(', 'eps', '>=', '<cc>', '0', '.', '3', '4', '5', 'e', '+', '4', '</w>', ')', '`l', '{', '//', '`<caps>', 'fixme', 
'<cc>', 'print', '<cc>', 'word', '</w>', '(', '"', '.', '.', '.', '<cc>', '<cap>', 'ü', 'b', 'e', 'r', 'r', 'a', 's', 'c', 'h', 'u', 'n', 'g', '</w>', '"', ')', ';', 
'}', 'l`', 
'}']
----