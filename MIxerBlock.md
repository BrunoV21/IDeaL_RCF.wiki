The MixerBlock was implemented with the goal of using spatial information from each geometry to augment the set of invariant features.

It takes inspiration from an all-MLP architecture for time series forecasting proposed by Chen *et al.* The mixer concept was first introduced by Tolstikhin *et al.*, to provide an alternative to convolutional neural networks (CNNs) and Transformer based models for computer vision, using an all-MLP implementation. The idea behind said implementation consists of utilizing an MLP to independently process image patches (mixing the per-location features), and another one applied across patches (mixing spatial information). 

Chen *et al.* took inspiration from the MLP-Mixer and developed the TSMixer which takes a set of multivariate time series and applies batch normalization on the time and features domain which are then fed through MLP modules with residual connections. The concept of mixing algorithmically is nothing more than transposing a matrix, TSMixer for example transposes a matrix where each column has a feature that varies in time through the rows. 

Furthermore, dropout is used and residual connections ensure that the learning is facilitated. That architecture also makes use of a temporal projection module responsible for mapping a given time series from its original input length to the desired one, while incorporating temporal patterns.
The novelty of TSMixer lies in its normalization approach as two dimensions represent features and time steps, and normalization is applied to maintain scale across both dimensions. 

For the current invariant problem, the MLP module was altered to function as a series of residual blocks, acting according to the principles of TSMixer, where instead of temporal and features spaces, the first one is replaced by the spatial space. The mixer block which is at the core of the 
architecture can be seen bellow.

![MixerBlock](https://github.com/BrunoV21/IDeaL_RCF/blob/main/docs/MixerBlock/MixerBlock.png)

Contrary to the original TSMixer implementation, no Dropout was used but SELU activation functions and LeCun weight initialization as well as L2 regularizers were included. 

The Spatial MLP made use of a single layer (as suggested by Chen *et al.*) with neurons applied to the transpose of the normalized input of the mixer block, while the number of layers in the Features MLP was set as a hyperparameter. To understand that choice, it is important to first understand the contributions of each module, while the first module only performs a spatial transformation the second one makes use of those transformations when processing the features.

While capturing spatial dynamics is important, there is no interest in becoming too dependent on them, as the Galilean invariance of the framework must be preserved. The single layer of neurons that makes up the Spatial MLP works as an encoder that transforms the spatial dynamics into a state space that is then utilized inside the Features MLP from which a new representation of the input tensor is generated. 

The normalization scheme is also adopted from the original TSMixer implementation by Chen \emph{et al.} \cite{chen2023tsmixer}, but that is where the similarities end, as the original temporal projection scheme was replaced with an invariant selection one. 

Temporal projection works as a mapping (processed by a single layer of neurons) between the original input length and the prediction length while capturing temporal dynamics, which although very useful for time series forecasting, is pointless in the current application. In the context of an invariant framework, the quantities of interest can only be a function of invariant quantities, see equation \ref{invar_form}. 

Invariant selection is nothing more than considering only the invariant features resulting from the mixing procedure when predicting the quantities of interest, which can either be a given region of flow, the effective viscosity, or the invariant coefficients. In practical terms, the invariant selection operation is nothing more than dropping the green and yellow columns from the output of the final mixer block , while retaining only the invariant features column (the blue one) which will be fed to a layer of neurons that will output the final prediction. 

## References
[MLP-Mixer: An all-MLP Architecture for Vision](https://arxiv.org/abs/2105.01601)

[TSMixer: An All-MLP Architecture for Time Series Forecasting](https://arxiv.org/abs/2303.06053)