Relevant article from the Stanford NLP mailing list: [PCFG training data](https://mailman.stanford.edu/pipermail/java-nlp-user/2014-October/006448.html).

### Obtain the necessary data
- [Original QuestionBank](http://www.computing.dcu.ie/~jjudge/qtreebank/)
- [QuestionBank corpus improvements done at Stanford]
(http://nlp.stanford.edu/data/QuestionBank-Stanford.shtml) - towards the end, the Downloads section
- ...

### Commands

##### Prepare [QuestionBank](http://nlp.stanford.edu/data/QuestionBank-Stanford.shtml) data

```sh
cd ~ && mkdir stanford && cd stanford
curl -O http://www.computing.dcu.ie/~jjudge/qtreebank/4000qs.txt
curl -O http://nlp.stanford.edu/software/stanford-tregex-2015-04-20.zip
unzip stanford-tregex-2015-04-20.zip && rm -f stanford-tregex-2015-04-20.zip
curl -O http://nlp.stanford.edu/data/QuestionBank-Stanford-1.0.1.zip
unzip QuestionBank-Stanford-1.0.1.zip && rm -f QuestionBank-Stanford-1.0.1.zip

```