# 3D Face Reconstruction from a Single 2D Image (MICA)
This repository is a fork of the original MICA repository :  https://github.com/Zielon/MICA.git. 

## 1. Method chosen
I chose **MICA method** (Zielonka, Bolkart, Thies, ECCV 2022). Its main output is to reconstructs the individual facial geometry, which fits the assignment goal : comparing the reconstructed geometry with the observed image. That is why I choose this method and not DECA (expression and fine details) or FaceLift (generative 3D face reconstruction). The outputs of MICA is an untextured FLAME head mesh (5,023 vertices, neutral expression, no hair, no skin colour).

## 2. Environment
- Cloud environment : Google Colab, GPU runtime Tesla T4, NVIDIA driver 580.82.07
- Colab system : Python 3.13, PyTorch 2.14.1
- MICA environment (conda 26.3.2, installed in Colab with `condacolab`, created from `environment.yml`) : Python 3.9.15, PyTorch 1.13.0 (CUDA available: True).

## 3. Installation and execution
I ran everything in a Google Colab notebook. The steps are:

**1. Get the code**
I forked the MICA repository and cloned my fork in my Google Colab notebook :
```bash
git clone https://github.com/axellejln/MICA.git
cd MICA
```

**2. Create the environment** 
Colab does not come with conda, so I installed it first with `condacolab` (the kernel restarts after this, which is normal). Then I created the MICA environment from the authors' `environment.yml`, without changing it:
```bash
pip install -q condacolab
conda env create -f environment.yml
```
After this, I had to update one library, otherwise InsightFace crashed with the error `GLIBCXX_3.4.32 not found`:
```bash
conda install -n MICA -c conda-forge "libstdcxx-ng>=13" -y
```

**3. Download the models** 
The authors' `install.sh` asks for the FLAME login with an interactive prompt, which does not work in a Colab cell, so I did its steps by hand.
- *FLAME 2020* : I registered at https://flame.is.tue.mpg.de/ and downloaded FLAME2020, and put `generic_model.pkl` in `data/FLAME2020/`. 
- *MICA weights and InsightFace models* are downloaded with `gdown` (identifiers from `install.sh`:
```bash
mkdir -p data/pretrained ~/.insightface/models
gdown 1bYsI_spptzyuFmfLYqYkcJA6GZWZViNt -O data/pretrained/mica.tar
gdown 16PWKI_RjjbE4_kqpElG-YFqe8FpXjads -O ~/.insightface/models/antelopev2.zip
unzip -q -o ~/.insightface/models/antelopev2.zip -d ~/.insightface/models/antelopev2
gdown 1navJMy0DTr1_DHjLWu1i48owCPvXWfYc -O ~/.insightface/models/buffalo_l.zip
unzip -q -o ~/.insightface/models/buffalo_l.zip -d ~/.insightface/models/buffalo_l
```

**4. Reconstruct a face** 
I created a folder for my photos and manually put them in it. 
```bash
mkdir -p my_photos/input_frontal my_photos/input_profile my_photos/originals
```
`demo.py` processes every image of the input folder, so I put each photo in its own folder. This keeps the two results separate :
```bash
conda run -n MICA --no-capture-output python demo.py -i my_photos/input_frontal -o my_photos/output_frontal -a my_photos/arcface_frontal
conda run -n MICA --no-capture-output python demo.py -i my_photos/input_profile -o my_photos/output_profile -a my_photos/arcface_profile
```
For each photo, the mesh (`mesh.ply`, `mesh.obj`) and `.npy` files are saved in `my_photos/output_<name>/<name>/`, and the face crop given to MICA is saved in `my_photos/arcface_<name>/`.

**5. Show the different views** 
`demo.py` does not produce any picture, so I wrote a small function, `render_views`, to draw the mesh from three angles (0°, 45°, 90°). It is in the notebook. The images are in `results/`.

## 4. Changes compared with the original project
I did not change the MICA code. I only modified the procedure to fit with my Google Colab notebook. 
1. Colab : conda installed with `condacolab`.
2. `install.sh` was not run as is (it asks for the FLAME login with an interactive `read`, impossible in a Colab cell); its download steps were run by hand.
3. `gdown <id>` instead of `gdown --id <id>` 
4. `libstdcxx-ng>=13` installed from conda-forge : the environment's libstdc++ was too old for InsightFace (error `GLIBCXX_3.4.32 not found`).
5. I added the `render_views` function (matplotlib + trimesh) and the display of the cropped inputs. MICA's `demo.py` saves no images, and its own renderer needs PyTorch3D, which is not in `environment.yml`.

## 5. Input photographs
I took two photos of me with my iPhone, against a plain wall, indoors : `frontal.jpg` and `profile.jpg` (head turned about 90°, same orientation, similar distance). I did not do any preprocessing (no manual cropping, resizing or filtering).

## 6. Results
Input given to MICA (crop made by `demo.py`):
![inputs](results/arcface_inputs.png)

Mesh reconstructed from **frontal.jpg** (views at 0°, 45°, 90°):
![frontal](results/frontal_views.png)

Mesh reconstructed from **profile.jpg** (views at 0°, 45°, 90°):
![profile](results/profile_views.png)

The profile photo did not cause a detection or reconstruction failure : the face was detected and a mesh was produced.

## 7. Analysis
- **Preserved features :** compared with my pictures, the results from the frontal and the profile photo seem coherent. The global shape of the nose, eyes, lips, chin and ears appear preserved.
- **Differences and defects :** the meshes show no obvious differences and defects, but it is hard to see differences in details as the views are untextured, without hair and with a neutral expression. As the ears were partly hidden by my hair, they might be less reliable. The lateral lighting and the profile pose could also influence the result. 
- **Frontal vs profile :** no failure occured for the profile view. Both inputs are plausible and both heads look similar. I can see differences in the shape of the chin or the forehead. My chin this the profile view appear larger than the one is the frontal view and my forehead seems smaller.
- **Regions not visible :** the region not visible in the photos were the back and top of the head, the ears (partly), the neck, and in the profile photo the far side of the face (second eye and cheek). These regions depend on the method prediction.
- **Proposed check :** I could take a third photo from another viewpoint (about 45°), then compare it with the mesh rendered at the same angle (face outline and landmarks). A stronger check would be a calibrated 3D scan of my face used as reference.

## 8. Sources and AI assistance
MICA : Zielonka, W., Bolkart, T., Thies, J., "Towards Metrical Reconstruction of Human Faces", European Conference on Computer Vision (ECCV), 2022. Code : https://github.com/Zielon/MICA

Use of AI assistance (Claude) : assistance with adapting the model for a Google Colab notebook and render_views function
