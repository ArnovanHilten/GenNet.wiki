# **GenNet**
**Framework for Interpretable Neural Networks for genetics**

1. What is GenNet?
2. How to use the GenNet from command line
3. GenNet.py convert
4. GenNet.py train
5. GenNet.py plot


## What is GenNet?
<img align = "right" src="https://github.com/ArnovanHilten/GenNet/blob/master/figures/figure1_github.PNG" width="450">
GenNet is a command line tool that can be used to create neural networks for (mainly) genetics. GenNet gives the opportunity to let you decide what should be connected to what. Any information that groups knowledge can therefore be used to define connections in the network. For example, gene annotations can be used to group genetic variants into genes, as seen in the first layer of the image. This creates meaningful and interpretable connections. When the network is trained the network learns which connections are important for the predicted phenotype and assigns these connections a higher weight. For more information about the framework and the interpretation read the 
[paper](https://www.biorxiv.org/content/10.1101/2020.06.19.159152v1.full.pdf)

GenNet comes with a layer in TensorFlow that lets you decide what to connect to what.







