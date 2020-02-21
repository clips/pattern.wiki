pattern.en parser
-----------------

The English parser can be invoked from the
command-line. The [pattern](https://github.com/clips/pattern/wiki/pattern) module should be installed
(i.e., located in `/site-packages`, see
installation instructions) or the current working directory should be
the one that contains the `pattern`
folder.

    > python -m pattern.en -f file.txt

If no options are given a full parse is executed (i.e. tokenization,
tagging, chunking, relations and lemmata). Otherwise, you need to
explicitly list every required option:

<table>
<tbody>
<tr class="odd">
<td>`-O`</td>
<td>`--tokenize`</td>
<td>Tokenize the input.</td>
</tr>
<tr class="even">
<td>`-T `</td>
<td>`--tags `</td>
<td>Parse part-of-speech tags.</td>
</tr>
<tr class="odd">
<td>`-C` </td>
<td>`--chunks `</td>
<td>Parse chunks and `PNP` tags. </td>
</tr>
<tr class="even">
<td>`-R` </td>
<td>`--relations` </td>
<td>Parse verb/predicate relations. </td>
</tr>
<tr class="odd">
<td>`-L` </td>
<td>`--lemmata `</td>
<td>Parse lemmata (<em>was</em> → <em>be</em>). </td>
</tr>
<tr class="even">
<td>`-f `</td>
<td>`--file` </td>
<td>Input file path. </td>
</tr>
<tr class="odd">
<td>`-s `</td>
<td>`--string `</td>
<td>Input string. </td>
</tr>
<tr class="even">
<td>`-e` </td>
<td>`--encoding` </td>
<td>Specify character encoding (utf-8 by default). </td>
</tr>
<tr class="odd">
<td>`-v `</td>
<td>--version</td>
<td>Print current version of Pattern.</td>
</tr>
</tbody>
</table>

Short options can be concatenated. Also note the `xml` option which produces XML output:

    > python -m pattern.en xml -OT -s 'The black cat sat on the mat.'

### pattern.es | de | fr | it | nl parsers

The parsers for other languages work in the same way. Note the `xml` option (produces XML output).

    > python -m pattern.es -s 'El gato negro se sienta en la estera.'

    > python -m pattern.de -s 'Die schwarze Katze liegt auf der Matte.'

    > python -m pattern.fr -s "Le chat noir s'était assis sur le tapis."

    > python -m pattern.it -s 'Il gatto nero faceva le fusa.'

    > python -m pattern.nl -s 'De zwarte kat zat op de mat.'