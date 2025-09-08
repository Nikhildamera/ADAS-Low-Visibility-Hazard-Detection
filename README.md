# ADAS Low-Visibility Hazard Detection System

An **Advanced Driver Assistance System (ADAS)** designed for enhanced object detection in low-visibility conditions and sudden hazard scenarios. This project implements a state-of-the-art computer vision system optimized for autonomous vehicle applications using deep learning techniques.

## Project Overview

This dissertation project focuses on developing a robust object detection system that maintains high accuracy (>85%) in challenging conditions including:
- Low-visibility scenarios (fog, rain, night conditions)
- Sudden hazard detection
- Real-time processing requirements
- Resource-efficient deployment

The system is specifically designed to detect critical objects for autonomous vehicles: **cars, pedestrians, cyclists, trucks, vans, trams, and other road participants**.

## Dataset

**KITTI Dataset** (1042x475 augmented version)
- **Classes**: 8 object categories
  - Car, Cyclist, Pedestrian, Person_sitting
  - Truck, Van, Tram, Misc
- **Source**: [Roboflow KITTI Dataset](https://universe.roboflow.com/sebastian-krauss/kitti-9amcz)
- **License**: CC BY 4.0
- **Format**: YOLO format with train/validation/test splits

## Architecture

### Key Components

1. **Enhanced Preprocessing Pipeline**
   - Low-visibility image enhancement
   - Weather condition augmentations
   - Contrast and brightness normalization

2. **Advanced Augmentation System**
   - TensorFlow-native augmentation pipeline
   - Weather-specific transformations (fog, rain simulation)
   - Dynamic contrast adjustment for visibility changes

3. **Detection Framework**
   - State-of-the-art object detection model
   - Optimized for real-time performance
   - Maximum 100 detections per frame
   - Configurable confidence thresholds

4. **Configuration Management**
   - Centralized `ADASConfig` class
   - JSON-based checkpoint system
   - Flexible parameter tuning

## Features

- **Real-time Object Detection**: Optimized for autonomous vehicle deployment
- **Low-Visibility Enhancement**: Advanced preprocessing for challenging conditions
- **Multi-class Detection**: Comprehensive road participant recognition
- **Resource Efficient**: Balanced accuracy and computational requirements
- **Configurable Pipeline**: Easy parameter adjustment and experimentation
- **Checkpoint Management**: Automatic model state saving and loading

## Requirements

```
tensorflow>=2.10.0
keras>=2.10.0
opencv-python>=4.6.0
numpy>=1.23.0
pandas>=1.4.0
matplotlib>=3.5.0
seaborn>=0.11.0
scikit-learn>=1.1.0
albumentations>=1.2.0
Pillow>=9.2.0
tqdm>=4.64.0
psutil>=5.9.0
gputil>=1.4.0
tensorboard>=2.10.0
```

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ADAS-Low-Visibility-Hazard-Detection.git
   cd ADAS-Low-Visibility-Hazard-Detection
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Prepare the dataset**
   - The KITTI dataset is included in the `KITTI/` directory
   - Verify the data structure matches the `data.yaml` configuration

## Usage

### Running the Main Notebook

Open and execute `ADAS-LVHD.ipynb` in Jupyter Notebook or JupyterLab:

```bash
jupyter lab ADAS-LVHD.ipynb
```

### Key Configuration Parameters

The system uses a centralized configuration approach through the `ADASConfig` class:

- **Detection Settings**: Max detections, confidence thresholds
- **Image Processing**: Low-visibility enhancement parameters
- **Training Parameters**: Learning rates, batch sizes, epochs
- **Augmentation Settings**: Weather simulation intensities

### Model Checkpoints

Training checkpoints are automatically saved in the `checkpoints/` directory with timestamp-based naming and JSON configuration files.

## Performance Targets

- **Accuracy**: >85% detection accuracy for critical objects
- **Real-time Processing**: Optimized for autonomous vehicle requirements
- **Robustness**: Enhanced performance in low-visibility conditions
- **Efficiency**: Resource-conscious design for deployment scenarios

## Technical Approach

### Low-Visibility Enhancement
- Adaptive contrast adjustment
- Fog and rain simulation during training
- Brightness normalization techniques

### Detection Pipeline
- Pre-trained backbone with fine-tuning
- Multi-scale feature extraction
- Non-maximum suppression optimization

### Data Augmentation
- Weather-specific augmentations
- Geometric transformations
- Photometric variations

## Project Structure

```
ADAS-Low-Visibility-Hazard-Detection/
├── ADAS-LVHD.ipynb          # Main notebook with complete implementation
├── requirements.txt          # Python dependencies
├── checkpoints/             # Model checkpoints and configurations
├── KITTI/                   # Dataset directory
│   ├── data.yaml           # Dataset configuration
│   ├── train/              # Training images and labels
│   ├── valid/              # Validation images and labels
│   └── test/               # Test images and labels
└── README.md               # This file
```

## Academic Context

This project represents a comprehensive approach to solving critical challenges in autonomous vehicle perception systems. The focus on low-visibility conditions addresses real-world deployment scenarios where traditional computer vision systems may fail.

### Research Contributions
- Enhanced preprocessing pipeline for adverse weather conditions
- Balanced approach between accuracy and computational efficiency
- Comprehensive evaluation framework for ADAS applications

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**Dataset License**: This project uses the KITTI dataset under CC BY 4.0 license. Please refer to the original dataset licensing terms for commercial usage and ensure proper attribution.

## Contributing

This is a dissertation project. For academic collaborations or questions, please reach out through the university channels.

## Support

For technical questions or issues related to this implementation, please refer to the documentation within the notebook or contact the project maintainer.

---

*Developed as part of a dissertation project focusing on Advanced Driver Assistance Systems and autonomous vehicle perception in challenging environmental conditions.*