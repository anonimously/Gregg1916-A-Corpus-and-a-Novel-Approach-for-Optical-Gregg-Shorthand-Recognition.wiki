**Gregg Shorthand Corpus and Recognition**  

Gregg shorthand is the most popular form of pen stenography in the United States; it has also been adapted for many other languages. Being able to recognize Gregg shorthand is very important in verbatim reporting, the electronic office, and can also behave as an aid for the deaf.

This repository collects our code and corpus for Gregg shorthand recognition.  

Gregg shorthand is one of the shorthand languages that allows fast recording of information. Check this page for the details:  
https://en.wikipedia.org/wiki/Gregg_shorthand

In order to thoroughly study optical recognition of Gregg shorthand, we built a medium-sized corpus from ``Gregg Shorthand Dictionary'', a dictionary published in the 1916 US. The dictionary provides scripts for words whose Gregg shorthand script is ``not obvious for students of Gregg shorthand'. We acquired the scan of the book at 150 ppi, which yielded 15,711 images labelled with their corresponding words. The corpus is in 3 files (data.z01, data.z02, data.zip).  

The method admits some novelty by assembling methodologies from NLP and CV. The ingredients include:  
* A CNN-based feature extractor;  
* A character level RNN language model; 
* Image augmentation including scaling, shifting and rotation; 
* Information retrieval with Levenshtein distance;  
* The use of bleu score for information retrieval;  
* A 'bidirectionally weighted bleu' which takes into account two candidates.

The architecture goes as follows:  
* Feature extractor: a CNN extracts features from images;
* Sequence Generator: initialized by the extracted features, two RNNs decodes from the forward and the backward direction respectively to yield a forward hypothesis and a backward hypothesis;
* Word retrieval: combining both hypotheses to retrieve the most promising word from the full vocabulary.  

A more fine-grained technical report will be added soon.
