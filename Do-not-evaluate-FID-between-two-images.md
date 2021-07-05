FID is used for evaluating the quality of generative models.

To be specific, we model a multivariate Gaussian model A from source images (e.g., real images), and also a multivariate Gaussian model B from target images (e.g., generated images). Then we measure the distance between two models as FID score.

If the generative model is good, then the generated images are realistic; thus the distance is small, so as the FID score.

This way, we do not evaluate the FID score between two images, but two folders of images instead.