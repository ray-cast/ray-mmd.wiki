###### 　　[English](tutorial-getting-started) &nbsp; [中文文档](tutorial-入门教程)
# Getting Started

## Before the Tutorial

This tutorial does not assume any existing Ray-MMD knowledge.

We will teach you how to render a picture with MikuMikuDance and Ray-MMD in this tutorial. You will learn the basics of how to install and use Ray-MMD in this tutorial. After mastering this knowledge, you will have a deeper understanding of Ray-MMD.

```markdown
hint
This tutorial is for users who prefer to learn while doing. If you prefer to learn some concepts from scratch, please refer to other documents.
You will find that this tutorial and the documentation are complementary.
```

## Pre-knowledge

We assume that you are already familiar with basic computer usage, including how to browse the web, download files, and decompress compressed packages. In addition, we assume that you are already familiar with MikuMikuDance and MikuMikuEffect.

Hereinafter, we referred to as MikuMikuDance as MMD, and referred to as MikuMikuEffect as MME.

## Environmental preparation

First, make sure that the operating system installed on your computer is the 64-bit version of Windows 7 and above, and install MikuMikuDance (64-bit 926 and above) and the MikuMikuEffect plug-in. Ray-MMD can only pass the test on the 64-bit version 926 and above of mikumiudance, other versions are not guaranteed to run perfectly. Therefore, if your MikuMikuDance version does not meet the requirements, we recommend that you re-download [MikuMikuDance](http://www.geocities.jp/higuchuu4/index_e.htm) and install [MikuMikuEffect](https://bowlroll.net/file/35012).

## Overview

At this point, you are ready, let us first get a general understanding of Ray-MMD!

### What is Ray-MMD?

Ray-MMD is a real-time rendering special effect tool set developed for MikuMikuDance. The rendering special effect tool set mainly uses physically-based rendering and adds as many user-configurable parameters as possible to meet the style and effect needs of different users. Physically Based Rendering (PBR) refers to the use of shading/lighting models based on physical principles and micro-plane theory modeling, and the use of surface parameters measured from reality to accurately represent the rendering concept of real-world materials.

### Install Ray-MMD

First, visit the main code [repository](https://github.com/ray-cast/ray-mmd) of Ray-MMD located on GitHub, the page is as follows:

![](images/getting_started/RayMMD_download_page.png)

Click the code button, and then click download to download the Ray-MMD body. If you cannot find the file download location, please check the download page of your browser.

The downloaded Ray-MMD is a compressed package, the name is similar to `ray-mmd-master.zip`, please unzip it to any path first, and the folder name is similar to `ray-mmd-master`.

### Load Ray-MMD

First run `MikuMikuDance.exe` to open MikuMikuDance software.

![](images/getting_started/MikuMikuDanceUI.png)

Then import the following three files:

| File name | Function |
| -------------------------------------- | ----- |
| ray.x | Render body |
| ray_controller.pmx | Global Controller |
| Skybox/Sky Hemisphere/Sky with box.pmx | Sky Ball |

Since Ray's anti-aliasing and reflection will conflict when MMD's built-in anti-aliasing and reflection are turned on at the same time, we will turn it off first.

![](images/getting_started/close_anti_aliasing.png)

### Load model and scene

In this step, we can import the model and scene we want to render into MikuMikuDance.

![](images/getting_started/import_model.png)

Drag the pmx file directly into MikuMikuDance to complete the import

## Ray-MMD panel and parameter configuration

Although we loaded Ray-MMD and imported the scene and model, the whole scene still seemed unnatural.

We need to complete the parameter configuration in the Ray-MMD panel to correctly display the entire scene.

![](images/getting_started/open_mmeffect.png)

Click the MMEffect button in the upper right corner to expand the drop-down box.

```
Note: If there is no button in the upper right corner, it means that MMEffect is not installed or is not installed correctly. Please try again after installation.
```

Click the Effect Mapping button to enter the Ray-MMD parameter panel.

![](images/getting_started/effect_mapping.png)

The panel is shown in the figure below:

![](images/getting_started/map_effect_file_panel.png)

Refer to - for detailed explanation of each parameter on the panel.

First, we need to assign main.fx to each pmx object in the Main panel, double-click (None) under the Effect File column to open the file selection dialog box, and select the file `Main/main.fx` in the Ray-MMD directory. Can. As shown in the figure after allocation:

![](images/getting_started/assign_main_fx.png)

![](images/getting_started/after_assign_main.png)

But our model is still very dark because of the lack of ambient light. Next, add ambient light to our scene.

![envlight_panel](images/getting_started/envlight_panel.png)

After clicking the EnvLightMap panel, select Effect File for the Sky with box. For example, here we choose `Skybox/Sky Hemisphere/Sky with lightning.pmx`

![envlight_loaded](images/getting_started/envlight_loaded.png)

Finally we get this result:

![after_assign_envlight](images/getting_started/after_assign_envlight.png)

## Ending

At this point, congratulations on completing this introductory tutorial! In this tutorial, you should have learned how to install Ray-MMD and use Ray-MMD to render a scene of your dreams.

Please refer to the advanced tutorial and other documents for the implementation principle of the parameter configuration of Ray-MMD.

## Thanks

Tribute to Yu Higuchi, the developer of MikuMikuDance

The model in this article comes from Kagamine Len_10th_v1.0 of YYB

Thanks to M.Liang's excellent introductory tutorial for inspiration [nagongze](https://hackmd.io/@nagongze/MMDtutorials/https%3A%2F%2Fhackmd.io%2F%40nagongze%2Fr1ZFyqLIY)