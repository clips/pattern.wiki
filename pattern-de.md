<span class="big">The pattern.de module contains a fast part-of-speech
tagger for German (identifies nouns, adjectives, verbs, etc. in a
sentence) and tools for German verb conjugation and noun singularization
& pluralization.</span>

It can be used by itself or with
other [pattern](https://github.com/clips/pattern/wiki/pattern) modules: [web](https://github.com/clips/pattern/wiki/pattern-web) | [db](https://github.com/clips/pattern/wiki/pattern-db) |
[en](https://github.com/clips/pattern/wiki/pattern-en) | [search](https://github.com/clips/pattern/wiki/pattern-search) | [vector](https://github.com/clips/pattern/wiki/pattern-vector) | [graph](https://github.com/clips/pattern/wiki/pattern-graph).

<img src="media/pattern_schema_de.gif" width="620" height="180" />

------------------------------------------------------------------------

Documentation
-------------

The functions in this module take the same parameters and return the
same values as their counterparts in [pattern.en](https://github.com/clips/pattern/wiki/pattern-en).
Refer to the documentation there for more details. 

### Gender

German nouns and adjectives inflect according to gender. The `gender()` function predicts the gender (`MALE`, `FEMALE`, `NEUTRAL`) of a given noun with about 75%
accuracy: 

    >>> from pattern.de import gender, MALE, FEMALE, NEUTRAL
    >>> print gender('Katze')

    FEMALE

### Article

The `article()` function returns the
article (`INDEFINITE` or `DEFINITE`) inflected by gender and role (`SUBJECT`, `OBJECT`, `INDIRECT` or `PROPERTY`). In the following example, `role=OBJECT` means that the article is used in
front of a noun that is the object of the sentence, as in: *Ich sehe
__die Katze__* (*I see the
cat* – what do I see? → the cat).

    >>> from pattern.de import article, DEFINITE, FEMALE, OBJECT
    >>> print article('Katze', DEFINITE, gender=FEMALE, role=OBJECT)

    die

### Noun singularization & pluralization

For German nouns there is `singularize()`
and `pluralize()`. The implementation
uses a statistical approach with 84% accuracy for singularization and
72% for pluralization.

    >>> from pattern.de import singularize, pluralize
    >>> print singularize('Katzen')
    >>> print pluralize('Katze')

    Katze
    Katzen 

### Verb conjugation

For German verbs there is `conjugate()`,
`lemma()`, `lexeme()` and `tenses()`. The lexicon for verb conjugation
contains about 2,000 common German verbs. For unknown verbs it will fall
back to a rule-based approach with an accuracy of about 87%.

    >>> from pattern.de import conjugate
    >>> from pattern.de import INFINITIVE, PRESENT, SG, SUBJUNCTIVE
    >>>  
    >>> print conjugate('war', INFINITIVE)
    >>> print conjugate('war', PRESENT, 1, SG, mood=SUBJUNCTIVE) 

    sein
    sei  

German verbs have more tenses than English verbs. In particular, the
plural differs for each person and there are additional forms for the
`IMPERATIVE` and `SUBJUNCTIVE` mood. The `conjugate()` function takes the following
optional parameters:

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
<td><em>sein</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>1</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1sg"</td>
<td><em>ich __bin__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sg"</td>
<td><em>du __bist__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sg"</td>
<td><em>er __ist__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl"</td>
<td><em>wir __sind__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl"</td>
<td><em>ihr __seid__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3pl"</td>
<td><em>sie __sind__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>None</td>
<td>None</td>
<td>INDICATIVE</td>
<td>PROGRESSIVE</td>
<td>"part"</td>
<td><em>seiend</em></td>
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
<td><em>sei</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>1</td>
<td>PL</td>
<td>IMPERATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl!"</td>
<td><em>seien</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>IMPERATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl!"</td>
<td><em>seid</em></td>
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
<td><em>ich __sei__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>2</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sg?"</td>
<td><em>du __seiest__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>3</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sg?"</td>
<td><em>ihr __sei__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>1</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"1pl?"</td>
<td><em>wir __seien__</em></td>
</tr>
<tr class="odd">
<td>PRESENT</td>
<td>2</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2pl?"</td>
<td><em>ihr __seiet__</em></td>
</tr>
<tr class="even">
<td>PRESENT</td>
<td>3</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3pl?"</td>
<td><em>sie __seien__</em></td>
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
<td><em>ich __war__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>2</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sgp"</td>
<td><em>du __warst__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>3</td>
<td>SG</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sgp"</td>
<td><em>er __war__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>1</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"1ppl"</td>
<td><em>wir __waren__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>2</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"2ppl"</td>
<td><em>ihr __wart__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>3</td>
<td>PL</td>
<td>INDICATIVE</td>
<td>IMPERFECTIVE</td>
<td>"3ppl"</td>
<td><em>sie __waren__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>None</td>
<td>None</td>
<td>INDICATIVE</td>
<td>PROGRESSIVE</td>
<td>"ppart"</td>
<td><em>gewesen</em></td>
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
<td><em>ich __wäre__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>2</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2sgp?"</td>
<td><em>du __wärest__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>3</td>
<td>SG</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3sgp?"</td>
<td><em>er __wäre__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>1</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"1ppl?"</td>
<td><em>wir __wären__</em></td>
</tr>
<tr class="even">
<td>PAST</td>
<td>2</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"2ppl?"</td>
<td><em>ihr __wäret__</em></td>
</tr>
<tr class="odd">
<td>PAST</td>
<td>3</td>
<td>PL</td>
<td>SUBJUNCTIVE</td>
<td>IMPERFECTIVE</td>
<td>"3ppl?"</td>
<td><em>sie __wären__</em></td>
</tr>
</tbody>
</table>

Instead of optional parameters, a single short alias, or `PARTICIPLE` or `PAST+PARTICIPLE` can also be given. With no
parameters, the infinitive form of the verb is returned.

### Attributive & predicative adjectives 

German adjectives inflect with an `-e`, `-em` ,
`-en`, `-er`, or `-es`
suffix (e.g., *neugierig* → *die neugierige Katze*) depending on gender
and role. You can get the base form with the `predicative()` function, or vice versa
with `attributive()`. For predicative, a
statistical approach is used with an accuracy of 98%. For attributive,
you need to supply gender (`MALE`, `FEMALE`, `NEUTRAL`) and role (`SUBJECT`, `OBJECT`, `INDIRECT`, `PROPERTY`).

    >>> from pattern.de import attributive, predicative
    >>> from pattern.de import MALE, FEMALE, SUBJECT, OBJECT
    >>>   
    >>> print predicative('neugierige') 
    >>> print attributive('neugierig', gender=FEMALE)
    >>> print attributive('neugierig', gender=FEMALE, role=OBJECT)
    >>> print attributive('neugierig', gender=FEMALE, role=INDIRECT, article="die")

    neugierig
    neugierige 
    neugierige 
    neugierigen 

### Parser

For parsing there is `parse()`, `parsetree()` and `split()`. The `parse()` function annotates words in the given
string with their part-of-speech
<a href="https://github.com/clips/pattern/wiki/mbsp-tags" class="link-maintenance">tags</a> (e.g.,
`NN` for nouns and `VB` for verbs). The `parsetree()` function takes a string and
returns a tree of nested objects (`Text`
→ `Sentence` → `Chunk` → `Word`). The `split()` function takes the output of `parse()` and returns a `Text`. See the pattern.en documentation
(<a href="https://github.com/clips/pattern/wiki/pattern-en#tree" class="link-maintenance">here</a>) how
to manipulate `Text` objects. 

    >>> from pattern.de import parse, split
    >>>  
    >>> s = parse('Die Katze liegt auf der Matte.')
    >>> for sentence in split(s):
    >>>     print sentence 

    Sentence('Die/DT/B-NP/O Katze/NN/I-NP/O liegt/VB/B-VP/O'
             'auf/IN/B-PP/B-PNP der/DT/B-NP/I-PNP Matte/NN/I-NP/I-PNP ././O/O')

The parser is built on Gerold Schneider & Martin Volk's [German language
model](http://www.zora.uzh.ch/28579/). The accuracy is around 85%. The
original
[STTS](http://www.fi.muni.cz/~xnemcik/nlp/sarrebrugge/handout.pdf)
tagset is mapped to [Penn Treebank](https://github.com/clips/pattern/wiki/mbsp-tags) tagset. If you
need to work with the original tags you can also use `parse()` with an optional parameter `tagset="STTS"`.

__Reference__: Schneider,
G. & Volk, M. (1998).  
Adding manual constraints and lexical look-up to a Brill-tagger for
German. *Proceedings of ESSLLI-98*. 

### Sentiment analysis

There's no `sentiment()` function for
German yet.

__Note__: We did a test by
automatically assigning scores (`-1.0` →
+`1.0`) to adjectives translated from
English, but this approach only had 35% accuracy.