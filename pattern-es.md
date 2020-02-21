<span class="big">The pattern.es module contains a fast part-of-speech
tagger for Spanish (identifies nouns, adjectives, verbs, etc. in a
sentence) and tools for Spanish verb conjugation and noun
singularization & pluralization.</span>

It can be used by itself or with
other [pattern](https://github.com/clips/pattern/wiki/pattern) modules: [web](https://github.com/clips/pattern/wiki/pattern-web) | [db](https://github.com/clips/pattern/wiki/pattern-db) |
[en](https://github.com/clips/pattern/wiki/pattern-en) | [search](https://github.com/clips/pattern/wiki/pattern-search) | [vector](https://github.com/clips/pattern/wiki/pattern-vector) | [graph](https://github.com/clips/pattern/wiki/pattern-graph).

<img src="media/pattern_schema_es.gif" width="620" height="180" />

------------------------------------------------------------------------

Documentation
-------------

The functions in this module take the same parameters and return the
same values as their counterparts in [pattern.en](https://github.com/clips/pattern/wiki/pattern-en).
Refer to the documentation there for more details.  

### Noun singularization & pluralization

For Spanish nouns there is `singularize()` and `pluralize()`. The implementation is slightly
less robust than the English version (accuracy 94% for singularization
and 78% for pluralization).

    >>> from pattern.es import singularize, pluralize
    >>>  
    >>> print singularize('gatos')
    >>> print pluralize('gato')

    gato
    gatos 

### Verb conjugation

For Spanish verbs there is `conjugate()`,
`lemma()`, `lexeme()` and `tenses()`. The lexicon for verb conjugation
contains about 600 common Spanish verbs, composed by Fred Jehle. For
unknown verbs it will fall back to a rule-based approach with an
accuracy of about 84%. 

Spanish verbs have more tenses than English verbs. In particular, the
plural differs for each person, and there are additional forms for
the `FUTURE` and `CONDITIONAL` tense, the `IMPERATIVE` and `SUBJUNCTIVE` mood and the `PERFECTIVE` aspect:

    >>> from pattern.es import conjugate
    >>> from pattern.es import INFINITIVE, PRESENT, PAST, SG, SUBJUNCTIVE, PERFECTIVE
    >>>  
    >>> print conjugate('soy', INFINITIVE)
    >>> print conjugate('soy', PRESENT, 1, SG, mood=SUBJUNCTIVE)
    >>> print conjugate('soy', PAST, 3, SG) 
    >>> print conjugate('soy', PAST, 3, SG, aspect=PERFECTIVE) 

    ser
    sea
    era 
    fue   

For `PAST` tense + `PERFECTIVE` aspect we can also use `PRETERITE`. For `PAST` tense + `IMPERFECTIVE` aspect we can also use `IMPERFECT`:

    >>> from pattern.es import conjugate
    >>> from pattern.es import IMPERFECT, PRETERITE
    >>>  
    >>> print conjugate('soy', IMPERFECT, 3, SG)
    >>> print conjugate('soy', PRETERITE, 3, SG)

    era
    fue   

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
<td><em>ser</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>1</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sg"</td>
<td><em>yo __soy__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sg"</td>
<td><em>tú __eres__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sg"</td>
<td><em>el __es__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl"</td>
<td><em>nosotros __somos__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl"</td>
<td><em>vosotros __sois__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3pl"</td>
<td><em>ellos __son__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>None</td>
<td>None</td>
<td>INDICATIVE</td>
<td>PROGRESSIVE</td>
<td>"part"</td>
<td><em>siendo</em></td>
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
<td><em>sé</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>IMPERATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl!"</td>
<td><em>sed</em></td>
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
<td><em>yo __sea__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>2</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sg?"</td>
<td><em>tú __seas__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>3</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sg?"</td>
<td><em>el __sea__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>1</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl?"</td>
<td><em>nosotros __seamos__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl?"</td>
<td><em>vosotros __seáis__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>3</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3pl?"</td>
<td><em>ellos __sean__</em></td>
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
<td><em>yo __era__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sgp"</td>
<td><em>tú __eras__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sgp"</td>
<td><em>el __era__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1ppl"</td>
<td><em>nosotros __éramos__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2ppl"</td>
<td><em>vosotros __erais__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3ppl"</td>
<td><em>ellos __eran__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>None</td>
<td>None</td>
<td>INDICATIVE</td>
<td>PROGRESSIVE</td>
<td>"ppart"</td>
<td><em>sido</em></td>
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
<td><em>yo __fui__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"2sgp+"</td>
<td><em>tú __fuiste__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"3sgp+"</td>
<td><em>el __fue__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"1ppl+"</td>
<td><em>nosotros __fuimos__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"2ppl+"</td>
<td><em>vosotros __fuisteis__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>PERFECTIVE</td>
<td>"3ppl+"</td>
<td><em>ellos __fueron__</em></td>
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
<td><em>yo __fuera__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>2</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sgp?"</td>
<td><em>tú __fueras__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>3</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sgp?"</td>
<td><em>el __fuera__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>1</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"1ppl?"</td>
<td><em>nosotros __fuéramos__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>2</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2ppl?"</td>
<td><em>vosotros __fuerais__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>3</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3ppl?"</td>
<td><em>ellos __fueran__</em></td>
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
<td><em>yo __seré__</em></td>
</tr>
<tr class="even">
<td>FUTURE</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sgf"</td>
<td><em>tú __serás__</em></td>
</tr>
<tr class="odd">
<td>FUTURE</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sgf"</td>
<td><em>el __será__</em></td>
</tr>
<tr class="even">
<td>FUTURE</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1plf"</td>
<td><em>nosotros __seremos__</em></td>
</tr>
<tr class="odd">
<td>FUTURE</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2plf"</td>
<td><em>vosotros __seréis__</em></td>
</tr>
<tr class="even">
<td>FUTURE</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3plf"</td>
<td><em>ellos __serán__</em></td>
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
<td>CONDITIONAL</td>
<td>1</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sg-&gt;"</td>
<td><em>yo __sería__</em></td>
</tr>
<tr class="odd">
<td>CONDITIONAL</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sg-&gt;"</td>
<td><em>tú __serías__</em></td>
</tr>
<tr class="even">
<td>CONDITIONAL</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sg-&gt;"</td>
<td><em>el __sería__</em></td>
</tr>
<tr class="odd">
<td>CONDITIONAL</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl-&gt;"</td>
<td><em>nosotros __seríamos__</em></td>
</tr>
<tr class="even">
<td>CONDITIONAL</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl-&gt;"</td>
<td><em>vosotros __seríais__</em></td>
</tr>
<tr class="odd">
<td>CONDITIONAL</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3pl-&gt;"</td>
<td><em>ellos __serían__</em></td>
</tr>
</tbody>
</table>

Instead of optional parameters, a single short alias, or `PARTICIPLE` or `PAST+PARTICIPLE` can also be given. With no
parameters, the infinitive form of the verb is returned.

__Reference__: Jehle, F.
(2012). *Spanish Verb Forms*. Retrieved
from: <a href="http://users.ipfw.edu/jehle/verblist.htm" class="noexternal">http://users.ipfw.edu/jehle/verblist.htm</a>.

### Attributive & predicative adjectives 

Spanish adjectives inflect with an `-o`, `-a` ,
`-os`, `-as`, or `-es`
suffix (e.g., *curioso* → *los gatos curiosos*) depending on gender. You
can get the base form with the `predicative()` function, or vice versa
with `attributive()`. For predicative, a
statistical approach is used with an accuracy of 93%. For attributive,
you need to supply gender (`MALE`, `FEMALE`, `NEUTRAL` and/or `PLURAL`).

    >>> from pattern.es import attributive, predicative
    >>> from pattern.es import FEMALE, PLURAL 
    >>>  
    >>> print predicative('curiosos') 
    >>> print attributive('curioso', gender=FEMALE)
    >>> print attributive('curioso', gender=FEMALE+PLURAL)

    curioso
    curiosa 
    curiosas  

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

    >>> from pattern.es import parse, split
    >>>  
    >>> s = parse('El gato negro se sienta en la estera.')
    >>> for sentence in split(s):
    >>>     print sentence

    Sentence('El/DT/B-NP/O gato/NN/I-NP/O negro/JJ/I-NP/O'
             'se/PRP/B-NP/O sienta/VB/B-VP/O'
             'en/IN/B-PP/B-PNP la/DT/B-NP/I-PNP estera/NN/I-NP/I-PNP ././O/O')

The parser is trained on the Spanish portion of
[Wikicorpus](http://www.lsi.upc.edu/~nlp/wikicorpus/)  using 1.5M words
from the tagged sections 10,000–15,000. The accuracy is around 92%. The
original
[Parole](http://www.lsi.upc.edu/~nlp/SVMTool/parole.html) tagset is
mapped to [Penn Treebank](https://github.com/clips/pattern/wiki/mbsp-tags) tagset. If you need to work
with the original tags you can also use `parse()` with an optional parameter `tagset="parole"`.

__Reference__: Reese, S.,
Boleda, G., Cuadros, M., Padró, L., Rigau, G (2010).   
Wikicorpus: A Word-Sense Disambiguated Multilingual Wikipedia
Corpus. *Proceedings of LREC'10*. 

### Sentiment analysis

There's no `sentiment()` function for
Spanish yet.