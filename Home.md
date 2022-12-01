# Diffusion models for motion
There are several diffusion models for motion.
- [MDM: Human Motion Diffusion Model](https://github.com/GuyTevet/motion-diffusion-model)
- [MotionDiffuse: Text-Driven Human Motion Generation with Diffusion Model](https://github.com/mingyuan-zhang/MotionDiffuse)

## Quantitative results
| Model | KIT-ML | HumanML3D |
| -- | -- | -- |
| MDM | ![image](https://user-images.githubusercontent.com/70152495/205027236-64d557d7-0996-4bb6-96f4-78502a354951.png) | ![image](https://user-images.githubusercontent.com/70152495/205027288-2ce5827e-a530-4bcf-ab8a-e0ed3c43dc4f.png) |
| MotionDiffuse | ![image](https://user-images.githubusercontent.com/70152495/205027149-30470cfc-8184-4b15-a40c-58c0512f81c4.png) | ![image](https://user-images.githubusercontent.com/70152495/205027035-e1fa59a8-e0d8-45b0-a940-fac4354f7c4b.png) |

# Motion datasets
- [HumanML3D: 3D Human Motion-Language Dataset](https://github.com/EricGuo5513/HumanML3D)

## SMPL Skeleton
![image](https://user-images.githubusercontent.com/70152495/205031770-1af629af-7992-491d-8aee-1ddca68050a6.png)

```python
SMPL_JOINT_NAMES = [
    'Pelvis',   # 0
    'L_Hip',    # 1
    'R_Hip',    # 2
    'Spine1',   # 3
    'L_Knee',   # 4
    'R_Knee',   # 5
    'Spine2',   # 6
    'L_Ankle',  # 7
    'R_Ankle',  # 8
    'Spine3',   # 9
    'L_Foot',   # 10
    'R_Foot',   # 11
    'Neck',     # 12
    'L_Collar', # 13
    'R_Collar', # 14
    'Head',     # 15
    'L_Shoulder',   # 16
    'R_Shoulder',   # 17
    'L_Elbow',  # 18
    'R_Elbow',  # 19
    'L_Wrist',  # 20
    'R_Wrist',  # 21
    'L_Hand',   # 22
    'R_Hand',   # 23
]
```

### References
- https://files.is.tue.mpg.de/black/talks/SMPL-made-simple-FAQs.pdf
- https://www.researchgate.net/figure/Layout-of-23-joints-in-the-SMPL-models_fig2_351179264
