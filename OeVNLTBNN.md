Wu *et al.* noted that the RANS equations are potentially ill-conditioned with Reynolds stress closure, and as a result, even with improved predictions for the anisotropy tensor significant discrepancies could arise in the mean flow properties. To improve the conditioning and taking inspiration from the general form of algebraic Reynolds stress models,} the anisotropy tensor was separated into its linear and nonlinear components in relation to the normalozed strain rate.

$$
\begin{equation}
	{a = \nu_t^*\hat{S}+a^\perp}
\end{equation}
$$

The previous formulation provides no guarantee of non-negative eddy viscosity. McConkey *et al.* proposed a new formulation for the optimal eddy viscosity (OEV) given by the equations bellow}, such that it is always non-negative, considering that for practical purposes the eddy viscosity should always be non-negative, as a negative eddy viscosity has the potential to destabilize convergence in an iterative RANS solver. 

$$
\begin{equation}
	{\nu_t^* = argmin_{\nu_t}||a-(-2\nu_tS)||}
\end{equation}
$$

$$
\begin{equation}
	{\nu_t^* = -\frac{1}{2}\frac{a:S}{||S||\,||S||}}
\end{equation}
$$

## References
[Deep structured neural networks for turbulence closure modeling ](https://pubs.aip.org/aip/pof/article-abstract/34/3/035110/2845436/Deep-structured-neural-networks-for-turbulence?redirectedFrom=PDF)