# GenNet
## Framework for Interpretable Neural Networks
[The bioRxiv paper](https://www.biorxiv.org/content/10.1101/2020.06.19.159152v1)

[Run the demo online!](https://tinyurl.com/y8hh8rul)

## Principle
GenNet comes with a layer in Tensorlfow that lets you decide what to connect to what. Any information that groups knowledge can therefore be used to define interpretable connections. For example, gene annotations are used to group genetic variants into genes in the first layer. This creates meaningful and interpretable connections, the learned weights represent the importance of the connections. 

<img src="https://github.com/ArnovanHilten/GenNet/blob/master/figures/figure1_github.PNG" width="500">


## Prerequisites:


- GenNet uses [CUDA](https://developer.nvidia.com/cuda-10.1-download-archive-base). Please make sure you have the correct version of CUDA installed. GenNet has been tested for:

  * CUDA  9.1 & Tensorflow 1.12.0 
  * CUDA 10.0 & Tensorflow 1.13.1
  * CUDA 10.0 & Tensorflow 2.0.0-beta1
  * CUDA 10.1 & Tensorflow 2.2.0

## Command Line Interface