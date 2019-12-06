Welcome to the Mask_RCNN-Detectron2 wiki!

1. Install Conda -  https://www.digitalocean.com/community/tutorials/how-to-install-anaconda-on-ubuntu-18-04-quickstart

conda install pytorch torchvision cudatoolkit=10.1 -c pytorch

**Quick conda installation**

To create env: Create env - conda create --name MY_ENV python=3.7

To remove env: conda remove --name Myenv--all

To list installed packages in an env : conda env list


**Packages required for maskrcnn **
* Tensorboard:

        TensorboardX - conda install -c conda-forge tensorboardx
* Scipy - conda install -c anaconda scipy
* Numpy - conda install -c anaconda numpy
* Tqdm - conda install -c conda-forge tqdm
* Pycotools - conda install -c conda-forge pycocotools
* Tensorflow - conda install -c anaconda tensorflow-gpu==1.8 (deeplabv3+)
* Pytorch - conda install pytorch torchvision cudatoolkit=10.1 -c pytorch
* OpenCv - conda install -c conda-forge opencv
  [if gtk-2 issue thorws up, use this -> conda install -c conda-forge opencv=4.1.0 ]
* Setuptools - conda install -c anaconda setuptools
* CloudPickle - conda install -c anaconda cloudpickle
* Matplotlib - conda install -c conda-forge matplotlib
* Tabulate - conda install -c conda-forge tabulate
* Cudatoolkit - conda install -c anaconda cudatoolkit=X.X (ex: 10.1)
* Shapely - conda install -c conda-forge shapely
* Jupyter (optional) - conda install -c anaconda jupyter 

      Note: To add conda env to jupyter

     a. python -m ipykernel install --user (inside activated env)

     b. conda install nb_conda_kernels (check - https://stackoverflow.com/questions/39604271/conda-environments-not-showing- up-in-jupyter-notebook)


* pip install 'git+https://github.com/facebookresearch/fvcore'

Note: if sudo is used to run local_test_kitti.sh, local python env is loaded instead of conda env


**Training**

1. Instance segmentation - Cityscapes:

python tools/train_net.py --config-file /.../detectron2/configs/Cityscapes/mask_rcnn_R_50_FPN.yaml

2. Sem Seg - Cityscapes:

python tools/train_net.py --config-file /.../detectron2/configs/Misc/semantic_R_50_FPN_1x.yaml


**Inference**

1. Instance Segmentation:

*Infernce from Pre-trained Model -*

python demo/demo.py -config-file /.../detectron2/configs/Cityscapes/mask_rcnn_R_50_FPN.yaml              --input ./inference/data/1280px-Korea-Gyeongju-Cityscape-Street_and_cars-02.jpg --output ./inference/data/output/  --opts MODEL.WEIGHTS detectron2://COCO-InstanceSegmentation/mask_rcnn_R_50_FPN_3x/137849600/model_final_f10217.pkl


*Inference from Trained model -*

python demo/demo.py --config-file /.../detectron2/configs/Cityscapes/mask_rcnn_R_50_FPN.yaml   --input ./inference/data/img_01.jpg --output ./inference/data/output/  --opts MODEL.WEIGHTS /.../detectron2/output/model_final.pth

2. Semantic Segmentation

a. Inference from the trained model -

 python demo/demo_SemSeg.py --config-file /.../detectron2/configs/Misc/semantic_R_50_FPN_1x.yaml --input ./inference/data/img_03.jpg --output ./inference/data/output_SemSeg/ --opts MODEL.WEIGHTS /.../detectron2/output_SemSeg_/model_final.pth


**Note: There might be some issues with the paths since I have tried to work with relative paths and not absolute paths. Nevertheless, it should be easy to get around with it easily.**