There have been multiple approaches making use of ML in the context of turbulence modeling and one of the most promising stems from the assumption that the biggest errors originate from the RANS models calculation of the anisotropy tensor, given by the following equation:

$$
\begin{equation}
    {a = \tau - \frac{2}{3}kI}
\end{equation}
$$

A key milestone in this area of research is the Tensor Based Neural Network (TBNN) architecture proposed by Ling *et al.*, as it was the first time a deep neural network was used to model the anisotropy tensor. The novelty of this approach is the use of a multiplicative layer with an invariant tensor basis to embed Galilean invariance into the predicted anisotropy tensor. The TBNN provided more accurate predictions than generical NN architectures that do not guarantee invariance. The anisotropy predictions are then propagated through a traditional CFD solver to evaluate its effect on the velocity field, showing significant improvement versus traditional RANS linear and nonlinear eddy viscosity models.

![TBNN architecture](https://github.com/BrunoV21/IDeaL_RCF/blob/main/docs/TBNN/TBNN_arch.png)

The TBNN architecture shown above embeds rotational invariance as the predicted tensor lies on a basis of isotropic tensors. The term rotational invariance means that the physical interactions of the flow are not dependent on the orientation of the coordinate frame. As the goal will be to predict the full anisotropy tensor and not just its eigenvalues, it is necessary to construct an integrity basis for the input tensors. The key behind building that basis is considering that when the coordinate frame is rotated, the anisotropy tensor should be rotated by the same angle, thus ensuring Galilean invariance.

## References
[Reynolds Averaged Turbulence Modeling using Deep Neural
Networks with Embedded Invariance](https://www.osti.gov/servlets/purl/1333570)

