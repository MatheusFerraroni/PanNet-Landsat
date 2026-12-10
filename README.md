# PanNet on Landsat 8

Pansharpening uses the spatial detail of a panchromatic band to sharpen lower-resolution color bands. This fork of [oyam/PanNet-Landsat](https://github.com/oyam/PanNet-Landsat) contains a Chainer implementation and the following example from the original project.

| RGB composite, 30 m | PanNet reconstruction, 15 m |
|---|---|
| ![Original Landsat RGB composite](imgs/gdal_merged_original.png) | ![Pansharpened color image](imgs/pansharpened_by_pannet.png) |

The original author combined the RGB bands with `gdal_merge` and captured both views in QGIS. The right image estimates color at a finer grid spacing.

## From patches to an image

[The network](pannet.py) implements the architecture below. [Training](train.py) and [prediction](predict.py) use Landsat patches. The prediction script loads a Chainer checkpoint and supports evaluation at reduced scale.

![PanNet network architecture](imgs/architecture.png)

The [original Colab notebook](examples/demo_on_colab.ipynb) illustrates the workflow. Check the legacy Landsat download endpoints and Chainer environment before running it. Model weights are supplied separately by the user.

The method comes from Yang et al., [PanNet, a deep network architecture for pan-sharpening](https://openaccess.thecvf.com/content_iccv_2017/html/Yang_PanNet_A_Deep_ICCV_2017_paper.html), ICCV 2017. See the [implementation license](LICENSE).
