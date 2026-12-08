# Phase-unwrapping-using-basic-unet-deep-learning
Benchmarking deep-learning-based phase-unwrapping algorithms is essential for objectively evaluating their accuracy, reliability, and performance against established phase-unwrapping techniques. This repository presents a single-input baseline U-Net model for InSAR phase unwrapping and provides a framework for benchmarking its performance against other widely used phase-unwrapping methods. The publicly available InSAR-DLPU dataset, used for training and evaluation, can be accessed at:
https://github.com/zhoulifan/InSAR-DLPU
The Root Mean Square Error (RMSE) values reported for different phase-unwrapping methods on the InSAR-DLPU dataset are presented below.
    
RMSE Benchmark Results in Ascending Order
Rank 1: Baseline UNet, RMSE = 5.90 in this repository
Rank 2: MoDL-MBPU, RMSE = 6.81
Rank 3: ResUCTransNet, RMSE = 8.863
Rank 4: Res_UNet, RMSE = 9.17
Rank 5: DLPU, RMSE = 9.25
Rank 6: GAMMA_mcf, RMSE = 9.47
Rank 7: MoDL-SBPU, RMSE = 10.80
Rank 8: VURNet, RMSE = 12.86
Rank 9: PhuN, RMSE = 13.40
Rank 10: TSPA, RMSE = 23.48
Rank 11: PUDIP, RMSE = 26.68
Rank 12: PU-GAN, RMSE = 28.60
Rank 13: MCF, RMSE = 56.39

References
Chen, Y., Han, Y., Huang, P., Tan, W., Wang, Z., & Qi, Y. (2026). ResUCTransNet: An InSAR phase unwrapping network combining residual structure and channel transformer. Remote Sensing, 18(5), 705. DOI: https://doi.org/10.3390/rs18050705
Zhou, L., & Yu, H. (2025). MoDL-PU: Model-based deep learning for InSAR phase unwrapping. IEEE Transactions on Geoscience and Remote Sensing, 63, 1–11. DOI: https://doi.org/10.1109/TGRS.2025.3549607
Dataset are available at https://figshare.com/articles/dataset/InSARDLPU_datasets/33067826?file=66910289 
