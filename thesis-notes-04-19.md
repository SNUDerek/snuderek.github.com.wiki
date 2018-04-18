THESIS - OUTLINE
========================

outline to be filled in

outline from [this page](https://www.unk.edu/academics/gradstudies/admissions/grad-files/Grad%20Files/ThesisGdlnsFinal08.pdf)

# abstract

# Introduction

## Purpose of Study

previous approaches to named entity recognition relied on heavy feature engineering. however, these features were often language and format-specific. for example, capitalization is a significant feature for identifying named entities in English, as names, dates and places are often capitalized, but other languages rely on this feature less, if at all.

agglutinative languages pose an even greater problem to word-based tagging approaches, as word boundaries may not align with entity boundaries ('boundary clash', Misawa et al. 2017). how does one even define a 'word' boundary in languages such as Korean (which has a spacing orthography that is not strictly adhered to) or Japanese (which has no spacing at all)? often, pre-trained taggers such as mecab, using HMMs or other systems, are relied on to tokenize sentences. however, their performance is not perfect, and as they are pre-trained they cannot adapt do specific domains or language changes. finally, if the input to the tagger is lacking common features (such as exhibiting poor spacing), the output is likewise malformed.

more recent approaches, involving recurrent or convolutional neural networks, have begun gaining favor for entity detection. while many operate at the character level (with HMM for English NER - Klein et al 2003; NER in a variety of European languages + Arabic and Turkish - Kuru, Can & Yuret 2016; Korean POS-tagging in Choi, Youn and Lee 2016, and Japanese NER in Misawa et al. 2017), significant gains have been achieved by incorporating higher-order information such as word or morpheme context (Misawa et al, 2017). however, this method is susceptible to the problems outlined above for pretrained tagging systems. 

this approach also faces a computational problem; as the training corpus expands, its vocabulary also expands. while modern networks have relied on pretrained word/morpheme embeddings to provide extra information to the network, these networks must necessarily limit their vocabulary size. one approach is to fix a vocabulary size, and replace any low-frequency words with a generic 'OOV' or out-of-vocabulary tag. however, this limits the ability of the network to generalize, as the generic 'OOV' or 'UNK' (unknown) tag provides no additional information.

one approach from the domain of Neural Machine Translation (NMT) may provide a tool. in their *zero-shot* translation system, Google uses a data-driven vocabulary of fixed size. their tool can examine a large amount of text and identify statistically common patterns, using these patterns to segment the text rather than dividing the text along purely linguistic boundaries. by using this system, an arbitrary amount of text can be broken down into a fixed set of elements. by creating an embedding space on these elements, rather than on linguistic components, we can perhaps capture information about that segment's "meaning" to provide benefit to the network.

## Hypothesis / Research Question

the goal of this research is to investigate whether an entirely data-driven network can achieve performance equal to other modern NER systems in the text domain, and whether this performance can be carried over to a new domain (ASR-type output without spacing).

## Significance of Study

an entirely data-driven approach to entity recognition that can adapt to new domains and formats such as unprocessed Automatic Speech Recognition (ASR)/Speech-To-Text (STT) output would provide an important benefit for speech-powered devices of the IOT age.

## Definitions

**named entity** : part of information extraction / term extraction; 'named entity' comes from MUC-6 (source that it is first: Nadaeu and Sekine 2007) which specifies People, Organizations and Locations, as well as Time, Currency and Percentages.

**boundary clash** : when an entity boundary does not coincide with a word/morpheme boundary. coined by Misawa et al. 2017. Common phenomenon in agglutinative languages such as Japanese and Korean.

**tokenization** : act of splitting text into discrete elements (usually words or morphemes). often done with pretrained models.

**word embeddings** : dense vector representations of words trained with a shallow neural network based on the distributive hypothesis - words that appear in similar contexts share similar meanings. word vectors allow representations of discrete combinatorial elements (words) in a continuous multidimensional space: two words of similar contextts and thus meanings will be close in the space. using unsupervised pretrained embeddings has been shown to improve performance in sequence-labeling tasks such as NER (Ma and Hovy 2016).

**LSTM** : Long Short-Term Memory. A variation of recurrent neural network that uses additive gating to reduce the effect of exploding/vanishing gradients during backprobpagation through time (BPTT).

**CRF** : the Conditional Random Field. particularly the Linear-chain CRF is used here. It is a sequential model and the discriminative counterpart to the HMM, as Logistic Regession is to the Naive Bayes model (a 'generative-discriminative-pair' from Ng and Jordan 2002, from Sutton and McCallum)

## Delimitations, Limitations and Assumptions

# Literature Review / Related Works

## Approaches to NER

see *A Survey of Named Entity Recognition and Classification*, Nadeau and Sekine (2007)

## Approaches to sequence tagging in Agglutinative Languages

## Neural Approaches to NER

*Bidirectional LSTM-CRF Models for Sequence Tagging*  
Huang, Xu and Yu (2015)

**Conclusions**: (engineered word-level features) bLSTM-CRF outperforms LSTM, CRF models for NER and POS-tagging in English.
**Influence on me**: use of bLSTM-CRF

*End-to-End Sequence Labeling via Bi-directional LSTM-CNN-CRFs*  
Ma and Hovy (2016)

**Conclusions**: (word-level) bLSTM-CRF outperforms HMM model for NER in English. Pretrained embeddings accelerate learning
**Influence on me**: use of bLSTM-CRF, pretrained embeddings, but on different language

*CharNER: Character-Level Named Entity Recognition*   
Kuru, Can and Yuret (2016)

**Conclusions**: character-based LSTM with viterbi decoding on multiple languages
**Influence on me**: like them, seek to reduce dependencies outside of data-driven solutions

*Character-based Bidrectional LSTM-CRF with words and characters for Japanese Named Entity Recognition*  
Misawa, Taniguchi, Miura and Ohkuma (2017)   

**Conclusions**: CNN  models insufficient for Japanese; char+morpheme model outperforms CNN
**Influence on me**: still using pre-trained tokenizer for word segmentation

## other

*Google's Multilingual Neural Machine Translation System: Enabling Zero-Shot Translation*  
Johnson et al. (2016)

**Conclusion**: use of word-parts to enable computationally tractable translation from/to any number of languages

# Methods / Experiments

## Layman's Explanation

1. the LSTM cell is notable for it's *memory* (the 'M' of LSTM). it is a *recurrent* cell, meaning that it reads data sequentially, much as we do.
2. to help it read, we *index* the inputs into numbers that the network can read. at least *time-step* (each "moment"), the network gets the next character of the sequence, and also the "chunk" that it came from. this is roughly analogous to reading while focusing on each chracter, while still recalling the overall word. 
3. the bidirectional LSTM "reads" the sentence from both ends; it's like one LSTM is moving backwards in time. so at any "timestep", one LSTM is 'remembering' the contents up to this point, and the other is remembering the content backwards from the end to this point. at each step, the LSTM examines the new input, compares it with their old memory, chooses to forget some previous information, and *adds* the new information to its memory state. (this adding is what differentiates the LSTM from say, the basic RNN)
4. the two 'states' of these LSTMs are concatenated at each point, combining their memories at this point in time. We do this for each step, resulting in a sequence of memories. each step's conjoined memory captures the essence of the sentence but with a strong emphasis on that point's input.
5. after the LSTMs read the entire sequence, we take their sequence of memories and put it into a Linear-chain CRF. this CRF basically looks at the memory 'snapshots' and using the *entire sequence* of memories, decides at which points the network was looking at an entity. because the CRF is a sequential model, it can consider both the context and the current memory to make its decision.
6. during the *training phase*, we can compare the LSTM-CRF's guesses with the true guesses, and adjust their *weight (and bias) vectors*, which is their decision-making tool. we do this by defining a formal function that measures how incorrect the network is. using calculus, we can determine how to adjust each weight so that the network is more likely to give the correct answer given this example (or examples, in regards to mini-batch gradient descent)
7. after the network *converges* onto a good way of thinking, we can use it to predict on new information. we judge its performance by giving it novel sentences, not seen during training, and measuring its performance on this data.

## Data

### unsupervised corpus

for preparing pretrained character, morpheme and wordpiece embeddings, 11,871,025 lines of *Chosun Ilbo* text was used (private; crawled from web with assistance of Kim Junseong). word vectors of size 300 were trained.

### supervised NER corpus

for supervised learning, the 10,000-line EXOBrain NER corpus (publically available upon request) from ETRI and the 3,555-line 2016 국립국어원 contest (creative commons licence) were combined for a total of 13555 sentences. this was split into an 85-15 split of 11521 train and 2034 test sentences. these were both selected from news articles (check EXOBrain...) as well.

## Model

### model architecture

a maximum sequence length of 178 + BOS, EOS tokens, which covers 98.92% of the spaced corpus, was selected. longer sentences were post-truncated.

models accept character inputs, e.g.`[안, 녕, 하, 세, 요 ...]` and optional second inputs of the morpheme from which each character belonged: `[안녕, 안녕, 하세요, 하세요, 하세요 ...]`. these secondary inputs were either from pretrained mecab model or from a data-driven model.

# Results

### on unnormalized text

first experiment was done on minimally-processed korean text, including spaces

division	| vocabulary  
---| ---
mecab	| 23280  
speices	| 13038  
chars		| 1615  

due to size discrepancy, sentences were also indexed with a *fixed chunk vocabulary* of 12000 based on frequency; and elements of lower-frequency were assigned a general 'OOV' (out-of-vocabulary) tag.

**model results**

input						| model				| weighted F1 (tagged chars only)			| model name for below
---| --- | --- |---
char						| CRF					| 0.545223716718658								| -
char+mecab			| CRF					| 0.7819920102367821								| -
char+wordp 			| CRF					| 0.7478110358207808								| -
char						| bLSTM-CRF	| 0.9233869270285434								| A
char+mecab			| bLSTM-CRF	| 0.9215710746864845								| B
char+mecab12K	| bLSTM-CRF	| 0.9155267043473069								| C
char+wordpc		| bLSTM-CRF	| 0.9335658279651093								| D
char+wordpc12k	| bLSTM-CRF	| **0.9323346660643285**								| E

prelim thoughts: looks like LSTM boosts performance across the board, presumably by adding context. strangely, adding linguistic parts did little to impact performance, whereas the unsupervised chunks did raise performance (presumably by adding more relevant context)

**per-tag results (precision, recall, f1)**

Tag		| Count	| A										| B										| C										| D										| E
---| ---| ---| ---| ---| ---| ---
DT		| 4105 	| 0.97      0.97      0.97		| 0.97      0.97      0.97		| 0.97      0.97      0.97		| **0.98**      0.95      **0.97**		| 0.97      **0.98**      **0.97**
LC		| 2854	| 0.93      0.85      0.89		| 0.93      0.89      0.91		| 0.93      0.86      0.89		| **0.93**      **0.89**      **0.91**		| 0.92      **0.89**      **0.91**
OG		| 6996	| 0.92      0.90      0.91		| 0.92      0.86      0.89		| 0.94      0.84      0.89		| **0.95**      **0.90**      **0.93**		| 0.93      **0.90**      0.91
PS		| 5007	| 0.93      0.90      0.92		| **0.96**      0.89      0.92		| **0.96**      0.87      0.91		| 0.94      0.92      0.93		| 0.93      **0.94**      **0.94**
TI			|  717		| 0.97      **0.97**      **0.97**		| 0.97      0.96      0.96		| 0.97      0.94      0.95		| **0.98**      0.95      0.96		| 0.97      0.92      0.95

NB: non-tagged characters comprise 112293 characters

prelim thoughts: TI (time) suffers slightly with unsupervised compared to supervised tokenization. all other tags are identified correctly at a higher rate.

### on ASR output-simulated text (no spaces)

*to-train, discovered error in preprocessing that affected results - above should not be affected*

## in a multi-lingual setting

*need to add conll2003, train sentencepiece and remake embeddings

# Conclusions & Discussion

thoughts:

creeping suspicion that on space-less inputs, the difference may shrink. however, on multilingual corpus, a benefit will be clear. especially due to need for alternate tokenization for each language. focus should be altered to test *restricted vocabulary* effect == unsupervised works better given *same network size*. wanted to test but need to fix preprocessing glitch due to accidentally rolling back due to github schenanigans.
