This is a placeholder, for the time being.
This space will contain the prose for the feature request concerning the `@norm` attribute from [att.lexicographic](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.lexicographic.html) to be made available in corpus encoding, for the purpose of holding information on regularized spelling, to be used among others in historical corpora. This is part of a LingSIG project (https://github.com/orgs/LingSIG/projects/8), and the corresponding repository branch is located at https://github.com/LingSIG/TEI/tree/normAttribute

More scratchpadding...

What we want to re-use is the `@norm` attribute from att.lexicographic. It has a very general purpose there, and we want part of its functionality, namely the area where it regularizes/normalizes expressions in natural language. An example from the Lex-0 document, due to Toma Tasovac, follows:
```xml
<orth norm="дангубица">да̀нгубица</orth>
```
(normalization concerns the vowel here)

Consult also our versions of chapters 9 ("[Dictionaries](http://jenkins-paderborn.tei-c.org/view/LingSIG/job/TEIP5-LingSIG-normAttribute/lastSuccessfulBuild/artifact/P5/release/doc/tei-p5-doc/en/html/DI.html)") and 17 ("[Simple Analytic Mechanisms](http://jenkins-paderborn.tei-c.org/view/LingSIG/job/TEIP5-LingSIG-normAttribute/lastSuccessfulBuild/artifact/P5/release/doc/tei-p5-doc/en/html/AI.html)") for the basic discussion.
The essence of our proposal is to create a new class, [att.normalized]( http://jenkins-paderborn.tei-c.org/view/LingSIG/job/TEIP5-LingSIG-normAttribute/lastSuccessfulBuild/artifact/P5/release/doc/tei-p5-doc/en/html/ref-att.normalized.html), and to make the existing classes, [att.linguistic](http://jenkins-paderborn.tei-c.org/view/LingSIG/job/TEIP5-LingSIG-normAttribute/lastSuccessfulBuild/artifact/P5/release/doc/tei-p5-doc/en/html/ref-att.linguistic.html) and [att.lexicographic](http://jenkins-paderborn.tei-c.org/view/LingSIG/job/TEIP5-LingSIG-normAttribute/lastSuccessfulBuild/artifact/P5/release/doc/tei-p5-doc/en/html/ref-att.lexicographic.html) members of it. Formally, the new class is defined in module "dictionaries", for historical reasons (it originated in this module).




