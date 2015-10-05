### Table of Contents
This resource page contains several types of material for gaining a better understanding of Natural Language Processing (NLP), Sentiment Analytis, and/or Deep Learning techniques:
- [Resource Lists](#resource-lists)
- [Overviews & Blogs](#overviews--blogs)
- [Tutorials](#tutorials)
- [Books](#books)
- [Classes](#classes)



### Resource Lists
- [KDnuggets Tutorial List](http://www.kdnuggets.com/2014/05/learn-deep-learning-courses-tutorials-overviews.html): Deep Learning is a very hot Machine Learning techniques which has been achieving remarkable results recently. We give a list of free resources for learning and using Deep Learning.

- [deeplearning.net Deep Learning Tutorials](http://deeplearning.net/tutorial/): The tutorials presented here will introduce you to some of the most important deep learning algorithms and will also show you how to run them using Theano. Theano is a python library that makes writing deep learning models easy, and gives the option of training them on a GPU.

### Overviews & Blogs
- [Understanding LSTM Networks](http://colah.github.io/posts/2015-08-Understanding-LSTMs/), August 2015, Christopher Olah: Long Short Term Memory networks – usually just called “LSTMs” – are a special kind of RNN, capable of learning long-term dependencies. 

- [A Few Useful Things to Know about Machine Learning](https://homes.cs.washington.edu/~pedrod/papers/cacm12.pdf), 2012, Pedro Domingos, University of Washington CS Department: This article summarizes twelve key lessons that machine learning researchers and practitioners have learned. These include pitfalls to avoid, important issues to focus on, and answers to common questions.

- [Understanding Convolution in Deep Learning](https://timdettmers.wordpress.com/2015/03/26/convolution-deep-learning/): Convolution is probably the most important concept in deep learning right now. It was convolution and convolutional nets that catapulted deep learning to the forefront of almost any machine learning task there is. But what makes convolution so powerful? How does it work? In this blog post I will explain convolution and relate it to other concepts that will help you to understand convolution thoroughly.

- [Conv Nets: A Modular Perspective](http://colah.github.io/posts/2014-07-Conv-Nets-Modular/): In the last few years, deep neural networks have lead to breakthrough results on a variety of pattern recognition problems, such as computer vision and voice recognition. One of the essential components leading to these results has been a special kind of neural network called a convolutional neural network.

- [The Unreasonable Effectiveness of Recurrent Neural Networks] (http://karpathy.github.io/2015/05/21/rnn-effectiveness/): May 21, 2015 - Together with this post I am also releasing code on Github that allows you to train character-level language models based on multi-layer LSTMs. You give it a large chunk of text and it will learn to generate text like it one character at a time. You can also use it to reproduce my experiments below.



### Tutorials
- [Machine Learning with Torch7] (http://code.madbits.com/wiki/doku.php): This wiki provides multiple tutorials, with the overall objective of teaching you how to do machine learning with Torch7. Torch7 provides a Matlab-like environment for state-of-the-art machine learning algorithms. It is easy to use and provides a very efficient implementation, thanks to an easy and fast scripting language (LuaJIT) and an underlying C implementation.
  - Tutorial 1: Setup / Basics / Getting Started
  - Tutorial 2: Supervised Learning
  - Tutorial 3: Unsupervised Learning
  - Tutorial 4: Graphical Models
  - Tutorial 5: Creating New Modules
  - Tutorial 6: Using CUDA

- [DIY Deep Learning for Vision: a Hands-On Tutorial with Caffe](http://tutorial.caffe.berkeleyvision.org/): This is a hands-on tutorial intended to present state-of-the-art deep learning models and equip vision researchers with the tools and know-how to incorporate deep learning into their work. 

- [Stanford: Unsupervised Feature Learning and Deep Learning](http://ufldl.stanford.edu/wiki/index.php/UFLDL_Tutorial): escription: This tutorial will teach you the main ideas of Unsupervised Feature Learning and Deep Learning. By working through it, you will also get to implement several feature learning/deep learning algorithms, get to see them work for yourself, and learn how to apply/adapt these ideas to new problems.

- [Kaggle: Word2Vec Tutorial for Movie Reviews] (https://www.kaggle.com/c/word2vec-nlp-tutorial): This tutorial will help you get started with Word2Vec for natural language processing. It has two goals: 
  - Basic Natural Language Processing: Part 1 of this tutorial is intended for beginners and covers basic natural language processing techniques, which are needed for later parts of the tutorial.
  - Deep Learning for Text Understanding: In Parts 2 and 3, we delve into how to train a model using Word2Vec and how to use the resulting word vectors for sentiment analysis.

### Books
- [Deep Learning in Neural Networks: An Overview](http://arxiv.org/pdf/1404.7828v4.pdf) (2014): In recent years, deep artificial neural networks (including recurrent ones) have won numerous contests in pattern recognition and machine learning. This historical survey compactly summarises relevant work, much of it from the previous millennium. Shallow and deep learners are distinguished by the depth of their credit assignment paths, which are chains of possibly learnable, causal links between actions and effects. I review deep supervised learning (also recapitulating the history of backpropagation), unsupervised learning, reinforcement learning & evolutionary computation, and indirect search for short programs encoding deep and large networks.

- [Deep Machine Learning — A New Frontier in Artificial Intelligence Research](http://web.eecs.utk.edu/~itamar/Papers/DML_Arel_2010.pdf) (2010): This article provides an overview of
the mainstream deep learning approaches and research directions proposed over the past decade. It is important to emphasize that each approach has strengths and weaknesses, depending on the application and context in which it is being used. Thus, this article presents a summary on the current state of the
deep machine learning field and some perspective into how it may evolve. 

- [Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/index.html) (2014): Neural Networks and Deep Learning is a free online book. The book will teach you about:
  - Neural networks, a beautiful biologically-inspired programming paradigm which enables a computer to learn from observational data
  - Deep learning, a powerful set of techniques for learning in neural networks

- [Deep Learning](http://www-labs.iro.umontreal.ca/~bengioy/dlbook/) (2015, in Draft): Note: the book structure has been re-organized into three parts:
  - Applied math and machine learning basics (can be skipped by people with appropriate background)
  - Modern practical deep networks (used in industry currently, mostly supervised learning)
  - Deep learning research (looking forward, mostly unsupervised learning) and some chapters have moved around or been split accordingly. 

- [A Primer on Neural Network Models for Natural Language Processing](http://u.cs.biu.ac.il/~yogo/nnlp.pdf): A pamphlet/primer by Yoav Goldberg.
  - Introduces MLPs (including convolutional neural nets) and recurrent/recursive architectures for document classification as well as structured output prediction

### Classes
- Stanford CS231n: [Convolutional Neural Networks for Visual Recognition](http://cs231n.github.io): During the 10-week course, students will learn to implement, train and debug their own neural networks and gain a detailed understanding of cutting-edge research in computer vision. We will focus on teaching how to set up the problem of image recognition, the learning algorithms (e.g. backpropagation), practical engineering tricks for training and fine-tuning the networks and guide the students through hands-on assignments and a final course project.

- Stanford CS224d: Deep Learning for Natural Language Processing ([homepage](http://cs224d.stanford.edu), [syllabus](http://cs224d.stanford.edu/syllabus.html)) (2015): The course provides a deep excursion into cutting-edge research in deep learning applied to NLP. On the model side we will cover word vector representations, window-based neural networks, recurrent neural networks, long-short-term-memory models, recursive neural networks, convolutional neural networks as well as some very novel models involving a memory component. 

- Oxford [Machine Learning](https://www.cs.ox.ac.uk/people/nando.defreitas/machinelearning): Linear prediction , Maximum likelihood, Regularizers, Optimisation, Logistic regression, Back-propagation and layer-wise design of neural nets, Neural networks and deep learning with Torch, Convolutional neural networks, Max-margin learning and siamese networks, Recurrent neural networks and LSTMs, Hand-writing with recurrent neural networks, Variational autoencoders and image generation, Reinforcement learning with direct policy search, Reinforcement learning with action-value functions

- [statistics.com: 3-wk Sentiment Analysis Course](http://www.statistics.com/sentiment-analysis/): This online course, “Sentiment Analysis,” is designed to give you an introduction to the algorithms, techniques and software used in sentiment analysis. Their use will be illustrated by reference to existing applications, particularly product reviews and opinion mining. The course will try to make clear both the capabilities and the limitations of these applications. For real-world applications, sentiment analysis draws heavily on work in computational linguistics and text-mining. At the completion of the course, a student will have a good idea of the field of sentiment analysis, the current state-of-the-art and the issues and problems that are likely to be the focus of future systems. Course Program:
  - WEEK 1: Introduction and Subjectivity Analysis
  - WEEK 2: Sentiment Extraction
  - WEEK 3: Opinion Retrieval and Spam

- [Coursera: Natural Language Processing](https://class.coursera.org/nlp/lecture/preview): This course covers a broad range of topics in natural language processing, including word and sentence tokenization, text classification and sentiment analysis, spelling correction, information extraction, parsing, meaning extraction, and question answering, We will also introduce the underlying theory from probability, statistics, and machine learning that are crucial for the field, and cover fundamental algorithms like n-gram language modeling, naive bayes and maxent classifiers, sequence models like Hidden Markov Models, probabilistic dependency and constituent parsing, and vector-space models of meaning.
  - Week 1 - Basic Text Processing; Course Introduction; Edit Distance
  - Week 2 - Language Modeling; Spelling Correction
  - Week 3 - Sentiment Analysis; Text Classification
  - Week 4 - Discriminative classifiers: Maximum Entropy classifiers; Named entity recognition and Maximum Entropy Sequence Models; Relation Extraction
  - Week 5 - Advanced Maximum Entropy Models; Instructor Chat; Parsing Introduction; POS Tagging
  - Week 6 - Dependency Parsing; Lexicalized Parsing; Probabilistic Parsing
  - Week 7 - Information Retrieval; Ranked Information Retrieval
  - Week 8 - Instructor Chat II; Question Answering; Semantics; Summarization

- [Coursera: Neural Networks for Machine Learning](https://www.coursera.org/course/neuralnets): Neural networks use learning algorithms that are inspired by our understanding of how the brain learns, but they are evaluated by how well they work for practical applications such as speech recognition, object recognition, image retrieval and the ability to recommend products that a user will like. As computers become more powerful, Neural Networks are gradually taking over from simpler Machine Learning methods. They are already at the heart of a new generation of speech recognition devices and they are beginning to outperform earlier systems for recognizing objects in images. The course will explain the new learning procedures that are responsible for these advances, including effective new proceduresr for learning multiple layers of non-linear features, and give you the skills and understanding required to apply these procedures in many other domains. 