This is a placeholder, for the time being.
This space will contain the prose for the feature request concerning the `@norm` attribute from [att.lexicographic](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.lexicographic.html) to be made available in corpus encoding, for the purpose of holding information on regularized spelling, to be used among others in historical corpora. This is part of a LingSIG project (https://github.com/orgs/LingSIG/projects/8), and the corresponding repository branch is located at https://github.com/LingSIG/TEI/tree/normAttribute

More scratchpadding...

What we want to re-use is the `@norm` attribute from att.lexicographic. It has a very general purpose there, and we want part of its functionality, namely the area where it regularizes/normalizes expressions in natural language. An example from the Lex-0 document, due to Toma Tasovać, follows:
```xml
<orth norm="дангубица">да̀нгубица</orth>
```
(normalization concerns the vowel here)

The question is not even how to conflate the formal definitions, because the data type is identical. More challenging is the placement of the definition, so that the existing class structure is not changed too much. Potential options involve:
* separate definitions; this is the same situation as that concerning e.g. `@type` (now being amended, whereby all the separate definitions of `@type` slowly get unified; the use of att.typed is the preferred solution
* inclusion of att.linguistic into att.lexicographic, or the other way round; this is probably not an option that the Council would agree to (unless we could convince ourselves and produce convincing arguments for others)
* creation of a new attribute class, att.xxxxxxx, containing `@norm` and (a) included into att.lexicographic (and either included into att.linguistic or (b) with `<w>` included into it, the way it's included into att.linguistic


