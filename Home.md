# Home

Welcome to **Rf-PIQA**, a reference-less panorama image quality assessment toolkit!

The toolkit supports two types of panorama image quality assessment (IQA):
- **reference mode**: The model sees both a high-resolution panorama and its low‐resolution constituents.
- **reference-free mode**: The model only sees a high-resolution panorama.

It also supports two types of regression head:
- **point estimate head**: A simple linear layer for regression.
- **PIVEN head**: prediction intervals along with a point estimate, using a specialized loss.

This documentation will cover installation, configuration, module overviews, and training and evaluation instructions.