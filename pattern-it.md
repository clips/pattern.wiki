<span class="big">The pattern.it module contains a fast part-of-speech
tagger for Italian (identifies nouns, adjectives, verbs, etc. in a
sentence) and tools for Italian verb conjugation and noun
singularization & pluralization.</span>

It can be used by itself or with
other [pattern](https://github.com/clips/pattern/wiki/pattern) modules: [web](https://github.com/clips/pattern/wiki/pattern-web) | [db](https://github.com/clips/pattern/wiki/pattern-db) |
[en](https://github.com/clips/pattern/wiki/pattern-en) | [search](https://github.com/clips/pattern/wiki/pattern-search) | [vector](https://github.com/clips/pattern/wiki/pattern-vector) | [graph](https://github.com/clips/pattern/wiki/pattern-graph).

![](media/pattern_schema_it.gif)

------------------------------------------------------------------------

Documentation
-------------

The functions in this module take the same parameters and return the
same values as their counterparts in [pattern.en](https://github.com/clips/pattern/wiki/pattern-en).
Refer to the documentation there for more details.  

### Gender

Italian nouns and adjectives inflect according to gender. The `gender()` function predicts the gender (`MALE`, `FEMALE`, `PLURAL`) of a given noun with about 92%
accuracy: 

    >>> from pattern.it import gender, MALE, FEMALE, PLURAL
    >>> print gender('gatti')

    (MALE, PLURAL)

### Article

The `article()` function returns the
article (`INDEFINITE` or `DEFINITE`) inflected by gender (e.g., *__il__ gatto* → *__i__ gatti*).

    >>> from pattern.it import article, DEFINITE, MALE, PLURAL
    >>> print article('gatti', DEFINITE, gender=(MALE, PLURAL))

    i

### Noun singularization & pluralization

For Italian nouns there is `singularize()` and `pluralize()`. The implementation is slightly
less robust than the English version (accuracy 84% for singularization
and 93% for pluralization).

    >>> from pattern.it import singularize, pluralize
    >>>  
    >>> print singularize('gatti')
    >>> print pluralize('gatto')

    gatto
    gatti 

### Verb conjugation

For Italian verbs there is `conjugate()`,
`lemma()`, `lexeme()` and `tenses()`. The lexicon for verb conjugation
contains about 1,250 common Italian verbs, mined from Wiktionary. For
unknown verbs it will fall back to a rule-based approach with an
accuracy of about 86%. 

Italian verbs have more tenses than English verbs. In particular, the
plural differs for each person, and there are additional forms for
the `FUTURE` tense, the `IMPERATIVE`, `CONDITIONAL` and `SUBJUNCTIVE` mood and the `PERFECTIVE` aspect:

    >>> from pattern.it import conjugate
    >>> from pattern.it import INFINITIVE, PRESENT, PAST, SG, SUBJUNCTIVE, PERFECTIVE
    >>>  
    >>> print conjugate('sono', INFINITIVE)
    >>> print conjugate('sono', PRESENT, 1, SG, mood=SUBJUNCTIVE)
    >>> print conjugate('sono', PAST, 3, SG) 
    >>> print conjugate('sono', PAST, 3, SG, aspect=PERFECTIVE) 

    essere
    sia
    era 
    fu   

For `PAST` tense + `PERFECTIVE` aspect we can also use `PRETERITE` (*passato remoto*) For `PAST` tense + `IMPERFECTIVE` aspect we can also use `IMPERFECT` (*imperfetto*).

    >>> from pattern.it import conjugate
    >>> from pattern.it import IMPERFECT, PRETERITE
    >>>  
    >>> print conjugate('sono', IMPERFECT, 3, SG)
    >>> print conjugate('sono', PRETERITE, 3, SG)

    era
    fu   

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
<td><em>essere</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>1</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sg"</td>
<td><em>io __sono__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sg"</td>
<td><em>tu __sei__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sg"</td>
<td><em>lui __è__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl"</td>
<td><em>noi __siamo__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl"</td>
<td><em>voi __siete__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3pl"</td>
<td><em>loro __sono__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>None</td>
<td>None</td>
<td>INDICATIVE</td>
<td>PROGRESSIVE</td>
<td>"part"</td>
<td><em>essendo</em></td>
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
<td><em>sii</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>3</td>
<td>SG</td>
<td>IMPERATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sg!"</td>
<td><em>sia</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>1</td>
<td>PL</td>
<td>IMPERATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl!"</td>
<td><em>siamo</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>IMPERATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl!"</td>
<td><em>siate</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>3</td>
<td>PL</td>
<td>IMPERATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3pl!"</td>
<td><em>siano</em></td>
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
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sg?"</td>
<td><em>io __sia__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>2</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sg?"</td>
<td><em>tu __sia__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>3</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sg?"</td>
<td><em>lui __sia__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>1</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl?"</td>
<td><em>noi __siamo__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl?"</td>
<td><em>voi __siate__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>3</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3pl?"</td>
<td><em>loro __siano__</em></td>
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
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sgp"</td>
<td><em>io __ero__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sgp"</td>
<td><em>tu __eri__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sgp"</td>
<td><em>lui __era__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1ppl"</td>
<td><em>noi __e____ravamo__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2ppl"</td>
<td><em>voi __eravate__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3ppl"</td>
<td><em>loro __erano__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>None</td>
<td>None</td>
<td>INDICATIVE</td>
<td>PROGRESSIVE</td>
<td>"ppart"</td>
<td><em>stato</em></td>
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
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"1sgp+"</td>
<td><em>io __fui__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"2sgp+"</td>
<td><em>tu __fosti__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"3sgp+"</td>
<td><em>lui __fu__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"1ppl+"</td>
<td><em>noi __fummo__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"2ppl+"</td>
<td><em>voi __foste__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"3ppl+"</td>
<td><em>loro __furono__</em></td>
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
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sgp?"</td>
<td><em>io __fossi__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>2</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sgp?"</td>
<td><em>tu __fossi__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>3</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sgp?"</td>
<td><em>lui __fosse__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>1</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"1ppl?"</td>
<td><em>noi __fossimo__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>2</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2ppl?"</td>
<td><em>voi __foste__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>3</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3ppl?"</td>
<td><em>loro __fossero__</em></td>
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
<td>FUTURE</td>
<td>1</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sgf"</td>
<td><em>io __sarò__</em></td>
</tr>
<tr class="odd">
<td>FUTURE</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sgf"</td>
<td><em>tu __sarai__</em></td>
</tr>
<tr class="even">
<td>FUTURE</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sgf"</td>
<td><em>lui __sarà__</em></td>
</tr>
<tr class="odd">
<td>FUTURE</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1plf"</td>
<td><em>noi __saremo__</em></td>
</tr>
<tr class="even">
<td>FUTURE</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2plf"</td>
<td><em>voi __sarete__</em></td>
</tr>
<tr class="odd">
<td>FUTURE</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3plf"</td>
<td><em>loro __saranno__</em></td>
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
<td>CONDITIONAL</td>
<td>1</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sg-&gt;"</td>
<td><em>io __sarei__</em></td>
</tr>
<tr class="even">
<td>CONDITIONAL</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sg-&gt;"</td>
<td><em>tu __saresti__</em></td>
</tr>
<tr class="odd">
<td>CONDITIONAL</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sg-&gt;"</td>
<td><em>lui __sarebbe__</em></td>
</tr>
<tr class="even">
<td>CONDITIONAL</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl-&gt;"</td>
<td><em>noi __saremmo__</em></td>
</tr>
<tr class="odd">
<td>CONDITIONAL</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl-&gt;"</td>
<td><em>voi __sareste__</em></td>
</tr>
<tr class="even">
<td>CONDITIONAL</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3pl-&gt;"</td>
<td><em>loro __sarebbero__</em></td>
</tr>
</tbody>
</table>

Instead of optional parameters, a single short alias, or `PARTICIPLE` or `PAST+PARTICIPLE` can also be given. With no
parameters, the infinitive form of the verb is returned.

### Attributive & predicative adjectives 

Italian adjectives inflect with suffixes `-o` → `-i` (masculine) and `-a` → `-e` (feminine), with some exceptions  (e.g.,
*grande* → *i grandi felini*). You can get the base form with the `predicative()` function. A statistical
approach is used with an accuracy of 88%.

    >>> from pattern.it import attributive
    >>> print predicative('grandi') 

    grande  

### Parser

For parsing there is <span class="inline_code"
style="font-family: Courier, monospace; font-size: 12px;">parse()</span>,
`parsetree()` and <span
class="inline_code"
style="font-family: Courier, monospace; font-size: 12px;">split()</span>.
The `parse()` function annotates words in
the given string with their part-of-speech
<a href="https://github.com/clips/pattern/wiki/mbsp-tags" class="link-maintenance">tags</a> (e.g.,
`NN` for nouns and `VB` for verbs). The `parsetree()` function takes a string and
returns a tree of nested objects (`Text` → `Sentence` → `Chunk` → `Word`). The `split()` function takes the output of `parse()` and returns a `Text`. See the `pattern.en` documentation (<span
class="link-maintenance"
style="color: #78aaff;">[here](https://github.com/clips/pattern/wiki/pattern-en#tree)</span>) how to
manipulate `Text` objects. 

    >>> from pattern.it import parse, split
    >>>  
    >>> s = parse('Il gatto nero faceva le fusa.')
    >>> for sentence in split(s):
    >>>     print sentence

    Sentence('Il/DT/B-NP/O gatto/NN/I-NP/O nero/JJ/I-NP/O'
             'faceva/VB/B-VP/O'
             'le/DT/B-NP/O fusa/NN/I-NP/O ././O/O')

The parser is mined from Wiktionary. The accuracy is around 92%.

### Sentiment analysis

There's no `sentiment()` function for
Italian yet.