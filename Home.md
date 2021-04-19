<span class="big">Pattern is a web mining module for the Python
programming language.</span>

<span class="big">It has tools for data mining (Google, Twitter and
Wikipedia API, a web crawler, a HTML DOM parser), natural language
processing (part-of-speech taggers, n-gram search, sentiment analysis,
WordNet), machine learning (vector space model, clustering, SVM),
network analysis and &lt;canvas&gt; visualization.</span>

The module is free, well-document and bundled with 50+ examples and 350+
unit tests.

<img src="media/pattern_schema.gif" width="620" height="180" />

------------------------------------------------------------------------

Download
--------

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td><a href="https://github.com/clips/pattern/archive/refs/heads/master.zip"><img src="/sites/all/themes/clips/g/download.gif" alt="download" /></a></td>
<td><strong>Pattern 3.6</strong> | <a href="media/pattern-3.6.zip">download 3.6 master</a> (.zip, 23MB)<br />
<td><strong>Pattern 2.7</strong> | <a href="media/pattern-2.7.zip">download 2.7</a> (.zip, 23MB)<br />

<ul>
<li>Requires: Python 3.6 (current version) or Python 2.5+ (previous version) on Windows | Mac | Linux</li>
<li>Licensed under <a href="http://www.linfo.org/bsdlicense.html">BSD</a></li>
<li>Latest releases: <a href="https://github.com/clips/pattern/archive/refs/heads/master.zip">3.6 master</a> | <a href="media/pattern-2.7.zip" class="noexternal">2.7</a> | <a href="media/pattern-2.6.zip" class="noexternal">2.6</a> | <a href="media/pattern-2.5.zip" class="noexternal">2.5</a> | <a href="media/pattern-2.4.zip" class="noexternal">2.4</a> | <a href="media/pattern-2.3.zip" class="noexternal">2.3</a> | <a href="media/pattern-2.2.zip" class="noexternal">2.2</a> | <a href="media/pattern-2.1.zip" class="noexternal">2.1</a> | <a href="media/pattern-2.0.zip" class="noexternal">2.0</a></li>
<li>Authors:<br />
 Tom De Smedt (<em>tom at organisms.be</em>)<br />
 Walter Daelemans </li>
</ul>
<p><span class="small">__Reference__: De Smedt, T. &amp; Daelemans, W. (2012)</span>.<br />
<span class="small">Pattern for Python. <em>Journal of Machine Learning Research</em>, 13: 2031–2035.</span></p>
<p><span class="small">__SHA256__ checksum of the .zip:<br />
003aa285adc23b72255ca8b9f052c6a2644b245b3a9666af007e086428a950be</span></p></td>
<td><a href="http://twitter.com/share" class="twitter-share-button">Tweet</a></td>
</tr>
</tbody>
</table>

 

------------------------------------------------------------------------

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><h2 id="modules">Modules</h2>
<ul>
<li><a href="https://github.com/clips/pattern/wiki/pattern-web">pattern.web</a></li>
<li><a href="https://github.com/clips/pattern/wiki/pattern-db">pattern.db</a></li>
<li><a href="https://github.com/clips/pattern/wiki/pattern-en">pattern.en</a> | <a href="https://github.com/clips/pattern/wiki/pattern-es">es</a> | <a href="https://github.com/clips/pattern/wiki/pattern-de">de</a> | <a href="https://github.com/clips/pattern/wiki/pattern-fr">fr</a> | <a href="https://github.com/clips/pattern/wiki/pattern-it">it</a> | <a href="https://github.com/clips/pattern/wiki/pattern-nl">nl</a></li>
<li><a href="https://github.com/clips/pattern/wiki/pattern-search">pattern.search</a></li>
<li><a href="https://github.com/clips/pattern/wiki/pattern-vector">pattern.vector</a></li>
<li><a href="https://github.com/clips/pattern/wiki/pattern-graph">pattern.graph</a> </li>
</ul>
<p>*Helper modules*</p>
<ul>
<li><a href="https://github.com/clips/pattern/wiki/pattern-metrics">pattern.metrics</a></li>
<li><a href="https://github.com/clips/pattern/wiki/pattern-canvas">canvas.js</a></li>
</ul>
<p>*Command-line*</p>
<ul>
<li><a href="https://github.com/clips/pattern/wiki/pattern-shell">Command-line interface</a></li>
</ul></td>
<td><h2 id="contribute"><span id="contribute"></span>Contribute</h2>
<ul>
<li><a href="https://github.com/clips/pattern/wiki/pattern-dev">Developer documentation</a></li>
<li><a href="https://github.com/clips/pattern">GitHub repository</a></li>
<li><a href="http://groups.google.com/group/pattern-for-python">Google group</a></li>
</ul>
<img src="https://www.paypalobjects.com/en_US/i/scr/pixel.gif" width="1" height="1" /></td>
</tr>
</tbody>
</table>

 

------------------------------------------------------------------------

Installation
------------

Pattern is written for Python 2.5+ and recently added support for Python 3.6 -- however, note that these wiki instructions have not yet been updated with the instructions for Python 3.6. 

The module has no external dependencies, except `LSA` in the pattern.vector module, which
requires [NumPy](http://numpy.scipy.org/) (installed by default on Mac
OS X). 

To install Pattern so that the module is available in all Python
scripts, from the command line do:

    > cd pattern-2.6
    > python setup.py install 

If you have pip, you can automatically download and install from the
PyPi repository:

    > pip install pattern

If none of the above works, you can make Python aware of the module in
three ways:

-   Put the `pattern` subfolder in the
    .zip archive in the same folder as your script.
-   Put the `pattern` subfolder in the
    standard location for modules so it is available to all scripts:  
    `c:\\python27\\Lib\\site-packages\\` (Windows),  
    `
    /Library/Python/2.7/site-packages/` (Mac),   
    `/usr/lib/python2.7/site-packages/` (Unix).<span
    style="font-family: Courier, monospace; font-size: small;"><span
    style="font-size: 12px;">  
    </span></span>
-   Add the location of the module to `sys.path` in your Python script, before
    importing it:

    >>> import sys; sys.path.append('/users/tom/desktop/pattern')
    >>> from pattern.web import Twitter 

 

------------------------------------------------------------------------

Quick overview
--------------

### pattern.web

The [pattern.web](https://github.com/clips/pattern/wiki/pattern-web) module is a web toolkit that
contains API's (Google, Gmail, Bing, Twitter, Facebook, Wikipedia,
Wiktionary, DBPedia, Flickr, ...), a robust HTML DOM parser and a web
crawler.

    >>> from pattern.web import Twitter, plaintext
    >>>
    >>> twitter = Twitter(language='en') 
    >>> for tweet in twitter.search('"more important than"', cached=False):
    >>>    print plaintext(tweet.text)

    'The mobile web is more important than mobile apps.'
    'Start slowly, direction is more important than speed.'
    'Imagination is more important than knowledge. - Albert Einstein'
    ... 

### pattern.en

The [pattern.en](https://github.com/clips/pattern/wiki/pattern-en) module is a natural language
processing (NLP) toolkit for English. Because language is ambiguous
(e.g., *I can* ↔ *a can*) it uses statistical approaches + regular
expressions. This means that it is fast, quite accurate and occasionally
incorrect. It has a part-of-speech tagger that identifies word types
(e.g., noun, verb, adjective), word inflection (conjugation,
singularization) and a WordNet API.

    >>> from pattern.en import parse
    >>>  
    >>> s = 'The mobile web is more important than mobile apps.'
    >>> s = parse(s, relations=True, lemmata=True)
    >>> print s

    'The/DT/B-NP/O/NP-SBJ-1/the mobile/JJ/I-NP/O/NP-SBJ-1/mobile' ... 

<table>
<tbody>
<tr class="odd">
<td style="text-align: right;">word</td>
<td style="text-align: center;">tag</td>
<td style="text-align: center;">chunk</td>
<td style="text-align: center;">role</td>
<td style="text-align: center;">id</td>
<td style="text-align: center;">pnp</td>
<td>lemma</td>
</tr>
<tr class="even">
<td style="text-align: right;">The</td>
<td style="text-align: center;">DT</td>
<td style="text-align: center;">NP </td>
<td style="text-align: center;">SBJ</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">-</td>
<td><em>the</em></td>
</tr>
<tr class="odd">
<td style="text-align: right;">mobile</td>
<td style="text-align: center;">JJ</td>
<td style="text-align: center;">NP^</td>
<td style="text-align: center;">SBJ</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">-</td>
<td><em>mobile</em></td>
</tr>
<tr class="even">
<td style="text-align: right;">web</td>
<td style="text-align: center;">NN</td>
<td style="text-align: center;">NP^</td>
<td style="text-align: center;">SBJ</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">-</td>
<td><em>web</em></td>
</tr>
<tr class="odd">
<td style="text-align: right;">is</td>
<td style="text-align: center;">VBZ</td>
<td style="text-align: center;">VP </td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">-</td>
<td><em>be</em></td>
</tr>
<tr class="even">
<td style="text-align: right;">more</td>
<td style="text-align: center;">RBR</td>
<td style="text-align: center;">ADJP </td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td><em>more</em></td>
</tr>
<tr class="odd">
<td style="text-align: right;">important</td>
<td style="text-align: center;">JJ</td>
<td style="text-align: center;">ADJP^</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td><em>important</em></td>
</tr>
<tr class="even">
<td style="text-align: right;">than</td>
<td style="text-align: center;">IN</td>
<td style="text-align: center;">PP </td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">PNP</td>
<td><em>than</em></td>
</tr>
<tr class="odd">
<td style="text-align: right;">mobile</td>
<td style="text-align: center;">JJ</td>
<td style="text-align: center;">NP </td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">PNP</td>
<td><em>mobile</em></td>
</tr>
<tr class="even">
<td style="text-align: right;">apps</td>
<td style="text-align: center;">NNS</td>
<td style="text-align: center;">NP^</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">PNP</td>
<td><em>app</em></td>
</tr>
<tr class="odd">
<td style="text-align: right;">.</td>
<td style="text-align: center;">.</td>
<td style="text-align: center;">- </td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td>.</td>
</tr>
</tbody>
</table>

The text has been annotated with word types, for example nouns (`NN`), verbs(`VB`), adjectives (`JJ`)
and determiners (`DT`), word types
(e.g., sentence subject `SBJ`) and
prepositional noun phrases (`PNP`). To iterate
over the parts in the tagged text we can construct a *parse tree*.

    >>> from pattern.en import parsetree
    >>>  
    >>> s = 'The mobile web is more important than mobile apps.'
    >>> s = parsetree(s) 
    >>> for sentence in s: 
    >>>     for chunk in sentence.chunks:
    >>>         for word in chunk.words:
    >>>             print word,
    >>>         print

    Word(u'The/DT') Word(u'mobile/JJ') Word(u'web/NN')
    Word(u'is/VBZ')
    Word(u'more/RBR') Word(u'important/JJ')
    Word(u'than/IN')
    Word(u'mobile/JJ') Word(u'apps/NNS')

Parsers for Spanish, French, Italian, German and Dutch are also
available:  
[pattern.es](https://github.com/clips/pattern/wiki/pattern-es) | [pattern.fr](https://github.com/clips/pattern/wiki/pattern-fr) |
[pattern.it](https://github.com/clips/pattern/wiki/pattern-it)
| [pattern.de](https://github.com/clips/pattern/wiki/pattern-de) | [pattern.nl](https://github.com/clips/pattern/wiki/pattern-nl)

### pattern.search

The [pattern.search](https://github.com/clips/pattern/wiki/pattern-search) module contains a search
algorithm to retrieve sequences of words (called *n-grams*) from tagged
text.

    >>> from pattern.en import parsetree
    >>> from pattern.search import search
    >>>  
    >>> s = 'The mobile web is more important than mobile apps.'
    >>> s = parsetree(s, relations=True, lemmata=True)
    >>>
    >>> for match in search('NP be RB?+ important than NP', s):
    >>>     print match.constituents()[-1], '=>', \
    >>>           match.constituents()[0]

    Chunk('mobile apps/NP') => Chunk('The mobile web/NP-SBJ-1')

The search pattern `NP` `be` `RB?+`
`important` `than` `NP`
means any noun phrase (`NP`) followed by the
verb *to be*, followed by zero or more adverbs (`RB`, e.g., *much*, *more*), followed by the words
*important than*, followed by any noun phrase. It will also match "*The
mobile web __will__ __be__ __much__ __less__ important than mobile
apps*" and other grammatical variations.

### pattern.vector

The [pattern.vector](https://github.com/clips/pattern/wiki/pattern-vector) module is a toolkit for
machine learning, based on a vector space model of bag-of-words
documents with weighted features (e.g., tf-idf) and distance metrics
(e.g., cosine similarity, infogain). Models can be used for clustering
(*k*-means, hierarchical), classification (Naive Bayes,
Perceptron, *k-*NN, SVM) and latent semantic analysis (LSA).

    >>> from pattern.web    import Twitter
    >>> from pattern.en     import tag
    >>> from pattern.vector import KNN, count
    >>> 
    >>> twitter, knn = Twitter(), KNN()
    >>> 
    >>> for i in range(1, 10):
    >>>     for tweet in twitter.search('#win OR #fail', start=i, count=100):
    >>>         s = tweet.text.lower()
    >>>         p = '#win' in s and 'WIN' or 'FAIL'
    >>>         v = tag(s)
    >>>         v = [word for word, pos in v if pos == 'JJ'] # JJ = adjective
    >>>         v = count(v) 
    >>>         if v:
    >>>             knn.train(v, type=p)
    >>> 
    >>> print knn.classify('sweet potato burger')
    >>> print knn.classify('stupid autocorrect')

    'WIN'
    'FAIL'   

This example trains a classifier on adjectives mined from Twitter.
First, tweets with hashtag \#win or \#fail are mined. For example: *"$20
tip off a __sweet__ __little__ __old__ lady today \#win"*. The
word part-of-speech tags are parsed, keeping only adjectives. Each tweet
is transformed to a vector, a dictionary of adjective → count items,
labeled `WIN` or `FAIL`. The classifier uses the vectors to
learn which other, unknown tweets look more like `WIN` (e.g., *sweet potato burger*) or more
like `FAIL` (e.g., *stupid autocorrect*).

### pattern.graph

The [pattern.graph](https://github.com/clips/pattern/wiki/pattern-graph) module provides a graph data
structure that represents relations between nodes (e.g., terms,
concepts). Graphs can be exported as HTML `&lt;canvas&gt;` animations (<span
class="link-maintenance">[demo](media/pattern-graph)</span>). In the
example below, more *central* nodes (= more incoming traffic) are
colored in blue.

<img src="media/pattern_graph5.jpg" class="border" width="610" height="198" />

    >>> from pattern.web    import Bing, plaintext
    >>> from pattern.en     import parsetree
    >>> from pattern.search import search
    >>> from pattern.graph  import Graph
    >>>  
    >>> g = Graph()
    >>> for i in range(10):
    >>>     for result in Bing().search('"more important than"', start=i+1, count=50):
    >>>         s = r.text.lower() 
    >>>         s = plaintext(s)
    >>>         s = parsetree(s)
    >>>         p = '{NP} (VP) more important than {NP}' 
    >>>         for m in search(p, s):
    >>>             x = m.group(1).string # NP left
    >>>             y = m.group(2).string # NP right
    >>>             if x not in g:
    >>>                 g.add_node(x)
    >>>             if y not in g:
    >>>                 g.add_node(y)
    >>>             g.add_edge(g[x], g[y], stroke=(0,0,0,0.75)) # R,G,B,A
    >>>  
    >>> g = g.split()[0] # Largest subgraph.
    >>>  
    >>> for n in g.sorted()[:40]: # Sort by Node.weight.
    >>>     n.fill = (0, 0.5, 1, 0.75 * n.weight)
    >>>  
    >>> g.export('test', directed=True, weighted=0.6) 

Some relations (= edges) could use some extra post-processing, e.g., in
*nothing is more important than life*, *nothing* is __not__ more important than
*life*.

 

------------------------------------------------------------------------

Case studies 
-------------

Case studies with hands-on source code examples.

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><a href="https://github.com/clips/pattern/wiki/modeling-creativity-with-a-semantic-network-of-common-sense"><img src="media/pattern_example_semantic_network.jpg" width="70" height="70" /><br />
</a></p></td>
<td> </td>
<td>*modeling creativity with a semantic network of common sense *<span class="small">(2013)</span> <br />
This case study offers a computational model of creativity, by representing the mind as a semantic network of common sense, using <a href="https://github.com/clips/pattern/wiki/pattern-graph" class="link-maintenance">pattern.graph</a> &amp; <a href="https://github.com/clips/pattern/wiki/pattern-web" class="link-maintenance">web</a>.<br />
<a href="https://github.com/clips/pattern/wiki/modeling-creativity-with-a-semantic-network-of-common-sense">read more »</a></td>
</tr>
<tr class="even">
<td><p><a href="https://github.com/clips/pattern/wiki/using-wiktionary-to-build-an-italian-part-of-speech-tagger" class="noexternal"><img src="media/pattern_example_italian.jpg" width="70" height="70" /><br />
</a></p></td>
<td> </td>
<td>*using wiktionary to build an italian part-of-speech tagger *<span class="small">(2013)</span><br />
This case study demonstrates how a part-of-speech tagger for Italian (see <a href="https://github.com/clips/pattern/wiki/pattern-it" class="link-maintenance">pattern.it</a>) can be built by mining Wiktionary and Wikipedia.  <br />
<a href="https://github.com/clips/pattern/wiki/using-wiktionary-to-build-an-italian-part-of-speech-tagger">read more »</a></td>
</tr>
<tr class="odd">
<td><p><a href="https://github.com/clips/pattern/wiki/using-wikicorpus-nltk-to-build-a-spanish-part-of-speech-tagger" class="noexternal"><img src="media/pattern_example_spanish.jpg" width="70" height="70" /><br />
</a></p></td>
<td> </td>
<td>*using wikicorpus and nltk to build a spanish part-of-speech tagger *<span class="small">(2012)</span><br />
This case study demonstrates how a part-of-speech tagger for Spanish (see <a href="https://github.com/clips/pattern/wiki/pattern-es" class="link-maintenance">pattern.es</a>) can be built by using NLTK and the freely available Wikicorpus.<br />
<a href="https://github.com/clips/pattern/wiki/using-wikicorpus-nltk-to-build-a-spanish-part-of-speech-tagger">read more »</a></td>
</tr>
<tr class="even">
<td><p><a href="https://github.com/clips/pattern/wiki/pattern-examples-elections" class="noexternal"><img src="media/pattern_example_elections.jpg" width="70" height="70" /><br />
</a></p></td>
<td> </td>
<td>*belgian elections**, twitter sentiment analysis *<span class="small">(2010)</span><br />
This case study uses sentiment analysis (e.g., positive or negative tone) on 7,500 Dutch and French tweets (see <a href="https://github.com/clips/pattern/wiki/pattern-web" class="link-maintenance">pattern.web</a> | <a href="https://github.com/clips/pattern/wiki/pattern-nl" class="link-maintenance">nl</a> | <a href="https://github.com/clips/pattern/wiki/pattern-fr" class="link-maintenance">fr</a>) in the weeks before the Belgian 2010 elections.<br />
<a href="https://github.com/clips/pattern/wiki/pattern-examples-elections">read more »</a></td>
</tr>
<tr class="odd">
<td><p><a href="https://github.com/clips/pattern/wiki/pattern-examples-100days" class="noexternal"><img src="media/pattern_example_100days.jpg" width="70" height="70" /><br />
</a></p></td>
<td> </td>
<td>*web mining and visualization *<span class="small">(2010)</span><br />
This case study uses a number of different approaches to mine, correlate and visualize about 6,000 Google News items and 70,000 tweets. <br />
<a href="https://github.com/clips/pattern/wiki/pattern-examples-100days">read more »</a></td>
</tr>
</tbody>
</table>