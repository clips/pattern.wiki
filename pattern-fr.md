<span class="big">The pattern.fr module contains a fast part-of-speech
tagger for French (identifies nouns, adjectives, verbs, etc. in a
sentence), sentiment analysis, and tools for French verb conjugation and
noun singularization & pluralization.</span>

It can be used by itself or with
other [pattern](https://github.com/clips/pattern/wiki/pattern) modules: [web](https://github.com/clips/pattern/wiki/pattern-web) | [db](https://github.com/clips/pattern/wiki/pattern-db) |
[en](https://github.com/clips/pattern/wiki/pattern-en) | [search](https://github.com/clips/pattern/wiki/pattern-search) | [vector](https://github.com/clips/pattern/wiki/pattern-vector) | [graph](https://github.com/clips/pattern/wiki/pattern-graph).

![](media/pattern_schema_fr.gif)

------------------------------------------------------------------------

Documentation
-------------

The functions in this module take the same parameters and return the
same values as their counterparts in [pattern.en](https://github.com/clips/pattern/wiki/pattern-en).
Refer to the documentation there for more details.  

### Noun singularization & pluralization

For French nouns there is `singularize()`
and `pluralize()`. The implementation
uses a statistical approach with 93% accuracy for singularization and
92% for pluralization.

    >>> from pattern.fr import singularize, pluralize
    >>>  
    >>> print singularize('chats')
    >>> print pluralize('chat')

    chat
    chats 

### Verb conjugation

For French verbs there is `conjugate()`,
`lemma()`, `lexeme()` and `tenses()`. The lexicon for verb conjugation
contains about 1,750 common French verbs (constructed with Bob Salita's
verb conjugation rules). For unknown verbs it will fall back to regular
expressions with an accuracy of about 83%. 

French verbs have more tenses than English verbs. In particular, the
plural differs for each person, and there are additional forms for
the `FUTURE` tense, the `IMPERATIVE`, `CONDITIONAL` and `SUBJUNCTIVE` mood and the `PERFECTIVE` aspect:

    >>> from pattern.fr import conjugate
    >>> from pattern.fr import INFINITIVE, PRESENT, PAST, SG, SUBJUNCTIVE, PERFECTIVE
    >>>  
    >>> print conjugate('suis', INFINITIVE)
    >>> print conjugate('suis', PRESENT, 1, SG, mood=SUBJUNCTIVE)
    >>> print conjugate('suis', PAST, 3, SG) 
    >>> print conjugate('suis', PAST, 3, SG, aspect=PERFECTIVE) 

    être
    sois
    était 
    fut   

For `PAST` tense + `PERFECTIVE` aspect we can also use `PRETERITE` (*passé simple*). For `PAST` tense + `IMPERFECTIVE` aspect we can also use `IMPERFECT` (*imparfait*):

    >>> from pattern.fr import conjugate
    >>> from pattern.fr import IMPERFECT, PRETERITE
    >>>  
    >>> print conjugate('suis', IMPERFECT, 3, SG)
    >>> print conjugate('suis', PRETERITE, 3, SG)

    était
    fut   

 The `conjugate()` function takes the
following optional parameters:

<table>
<tbody>
<tr class="odd">
<td>Tense</td>
<td>Person</td>
<td>Number</td>
<td>Mood</td>
<td>Aspect</td>
<td>Alias</td>
<td>Example</td>
</tr>
<tr class="even">
<td>INFINITVE</td>
<td>None</td>
<td>None</td>
<td>None</td>
<td>None</td>
<td>"inf"</td>
<td><em>être</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>1</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sg"</td>
<td><em>je __suis__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sg"</td>
<td><em>tu __es__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sg"</td>
<td><em>il __est__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl"</td>
<td><em>nous __sommes__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl"</td>
<td><em>vous __êtes__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3pl"</td>
<td><em>ils __sont__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>None</td>
<td>None</td>
<td>INDICATIVE</td>
<td>PROGRESSIVE</td>
<td>"part"</td>
<td><em>étant</em></td>
</tr>
<tr class="even">
<td> </td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>2</td>
<td>SG</td>
<td>IMPERATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sg!"</td>
<td><em>sois</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>1</td>
<td>PL</td>
<td>IMPERATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl!"</td>
<td><em>soyons</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>IMPERATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl!"</td>
<td><em>soyez</em></td>
</tr>
<tr class="even">
<td> </td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>1</td>
<td>SG</td>
<td>CONDITIONAL</td>
<td>IMPERFECTIVE</td>
<td>"1sg-&gt;"</td>
<td><em>je __serais__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>2</td>
<td>SG</td>
<td>CONDITIONAL</td>
<td>IMPERFECTIVE</td>
<td>"2sg-&gt;"</td>
<td><em>tu __serais__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>3</td>
<td>SG</td>
<td>CONDITIONAL</td>
<td>IMPERFECTIVE</td>
<td>"3sg-&gt;"</td>
<td><em>il __serait__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>1</td>
<td>PL</td>
<td>CONDITIONAL</td>
<td>IMPERFECTIVE</td>
<td>"1pl-&gt;"</td>
<td><em>nous __serions__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>CONDITIONAL</td>
<td>IMPERFECTIVE</td>
<td>"2pl-&gt;"</td>
<td><em>vous __seriez__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>3</td>
<td>PL</td>
<td>CONDITIONAL</td>
<td>IMPERFECTIVE</td>
<td>"3pl-&gt;"</td>
<td><em>ils __seraient__</em></td>
</tr>
<tr class="odd">
<td> </td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>1</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sg?"</td>
<td><em>je __sois__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>2</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sg?"</td>
<td><em>tu __sois__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>3</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sg?"</td>
<td><em>il __soit__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>1</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl?"</td>
<td><em>nous __soyons__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl?"</td>
<td><em>vous __soyez__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>3</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3pl?"</td>
<td><em>ils __soient__</em></td>
</tr>
<tr class="even">
<td> </td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>1</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sgp"</td>
<td><em>j' __étais__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sgp"</td>
<td><em>tu __étais__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sgp"</td>
<td><em>il __était__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1ppl"</td>
<td><em>nous __étions__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2ppl"</td>
<td><em>vous __étiez__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3ppl"</td>
<td><em>ils __étaient__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>None</td>
<td>None</td>
<td>INDICATIVE</td>
<td>PROGRESSIVE</td>
<td>"ppart"</td>
<td><em>été</em></td>
</tr>
<tr class="even">
<td> </td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>1</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"1sgp+"</td>
<td><em>je __fus__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"2sgp+"</td>
<td><em>tu __fus__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"3sgp+"</td>
<td><em>il __fut__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"1ppl+"</td>
<td><em>nous __fûmes__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"2ppl+"</td>
<td><em>vous __fûtes__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"3ppl+"</td>
<td><em>ils __furent__</em></td>
</tr>
<tr class="odd">
<td> </td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>1</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sgp?"</td>
<td><em>je __fusse__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>2</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sgp?"</td>
<td><em>tu __fusses__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>3</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sgp?"</td>
<td><em>il __fût__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>1</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"1ppl?"</td>
<td><em>nous __fussions__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>2</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2ppl?"</td>
<td><em>vous __fussiez__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>3</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3ppl?"</td>
<td><em>ils __fussent__</em></td>
</tr>
<tr class="even">
<td> </td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>FUTURE</td>
<td>1</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sgf"</td>
<td><em>je __serai__</em></td>
</tr>
<tr class="even">
<td>FUTURE</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sgf"</td>
<td><em>tu __seras__</em></td>
</tr>
<tr class="odd">
<td>FUTURE</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sgf"</td>
<td><em>il __sera__</em></td>
</tr>
<tr class="even">
<td>FUTURE</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1plf"</td>
<td><em>nous __serons__</em></td>
</tr>
<tr class="odd">
<td>FUTURE</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2plf"</td>
<td><em>vous __serez__</em></td>
</tr>
<tr class="even">
<td>FUTURE</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3plf"</td>
<td><em>ils __seron__</em></td>
</tr>
</tbody>
</table>

Instead of optional parameters, a single short alias, or `PARTICIPLE` or `PAST+PARTICIPLE` can also be given. With no
parameters, the infinitive form of the verb is returned.

__Reference__: Salita, B.
(2011). *French Verb Conjugation Rules*. Retrieved
from: <a href="http://fvcr.sourceforge.net/" class="noexternal">http://fvcr.sourceforge.net</a>.

### Attributive & predicative adjectives 

French adjectives inflect with an `-e`, `-s` 
or `-es` suffix depending on gender.
There are many irregular cases (e.g., *curieux* → *une fille curieuse*).
You can get the base form with the `predicative()` function. A statistical
approach is used with an accuracy of 95%.

    >>> from pattern.fr import predicative
    >>> print predicative('curieuse') 

    curieux  

### Sentiment analysis

For opinion mining there is `sentiment()`, which returns a (`polarity`, `subjectivity`)-tuple, based on a lexicon of
adjectives. Polarity is a value between `-1.0` and `+1.0`, subjectivity between `0.0` and `1.0`.
The accuracy is around 74% (P 0.77, R 0.73) for book reviews:

    >>> from pattern.fr import sentiment
    >>> print sentiment('Un livre magnifique!')

    (1.0, 1.0) 

### Parser

For parsing there is `parse()`, `parsetree()` and `split()`. The `parse()` function annotates words in the given
string with their part-of-speech
<a href="https://github.com/clips/pattern/wiki/mbsp-tags" class="link-maintenance">tags</a> (e.g.,
`NN` for nouns and `VB` for verbs). The `parsetree()` function takes a string and
returns a tree of nested objects (`Text` → `Sentence` → `Chunk` → `Word`). The `split()` function takes the output of `parse()` and returns a `Text`. See the `pattern.en` documentation (<span
class="link-maintenance"
style="color: #78aaff;">[here](https://github.com/clips/pattern/wiki/pattern-en#tree)</span>) how to
manipulate `Text` objects. 

    >>> from pattern.fr import parse, split
    >>>  
    >>> s = parse(u"Le chat noir s'était assis sur le tapis.")
    >>> for sentence in split(s):
    >>>     print sentence

    Sentence('Le/DT/B-NP/O chat/NN/I-NP/O noir/JJ/I-NP/O'
             "s'/PRP/B-NP/O était/VB/B-VP/O assis/VBN/I-VP/O"
             'sur/IN/B-PP/B-PNP le/DT/B-NP/I-PNP tapis/NN/I-NP/I-PNP ././O/O')

The parser is based on
[Le*fff*](http://alpage.inria.fr/~sagot/lefff-en.html). For words in
Le*fff* that can have multiple part-of-speech tags, we used
[Lexique](http://www.lexique.org/) to find the most frequent POS-tag. 

__References__: 

Sagot, B. (2010). The Le*fff*, a freely available and large-coverage
morphological and syntantic lexicon for French. *Proceedings of
LREC'10*.

New, B., Pallier, C., Ferrand, L. & Matos, R. (2001). A lexical database
for contemporary french: LEXIQUE. *L'année Psychologique*. 