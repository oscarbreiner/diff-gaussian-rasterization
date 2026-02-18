# Differential Gaussian Rasterization

Used as the rasterization engine for the paper "3D Gaussian Splatting for Real-Time Rendering of Radiance Fields". If you can make use of it in your own research, please be so kind to cite us.

## Adaptations in this fork

We adapt the differentiable Gaussian renderer to expose per-Gaussian usage and per-pixel winner information during forward splatting: besides RGB and radii, the kernel now returns an `is_used` indicator for Gaussians that contribute and a `max_id` map that stores, for each pixel, the Gaussian with maximum transmittance-weighted alpha contribution. We additionally integrate a CUDA relocation operator implementing the MCMC-3DGS relocation update (joint opacity/scale transform), enabling efficient in-graph parameter relocation driven by renderer-derived visibility statistics.

<section class="section" id="BibTeX">
  <div class="container is-max-desktop content">
    <h2 class="title">BibTeX</h2>
    <pre><code>@Article{kerbl3Dgaussians,
      author       = {Kerbl, Bernhard and Kopanas, Georgios and Leimk{\"u}hler, Thomas and Drettakis, George},
      title        = {3D Gaussian Splatting for Real-Time Radiance Field Rendering},
      journal      = {ACM Transactions on Graphics},
      number       = {4},
      volume       = {42},
      month        = {July},
      year         = {2023},
      url          = {https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/}
}</code></pre>
  </div>
</section>
