The effective viscosity TBNN, is a unified and modular framework where both the linear and non-linear terms are trained simultaneously against the DNS anisotropy tensor, while using a tensor-based architecture. 

To preserve Galilean invariance, the eddy viscosity in this framework relates the RANS normalized strain rate to the anisotropy tensor, making it possible to access the predicted anisotropy tensor a prior, as well as its linear and non-linear terms. Changing to an approach similar to the one mentioned in the first paragraph can be done simply by passing the DNS strain rate to the model instead of the RANS normalized strain rate.

$$
\begin{equation}
	{a_{33} = -(a_{11}+a_{22})}
\end{equation}
$$

![eVTBNN](https://github.com/BrunoV21/IDeaL_RCF/blob/main/docs/eVTBNN/ev_TBNN_framework.png)