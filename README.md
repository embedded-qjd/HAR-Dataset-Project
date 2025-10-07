# HAR-mmWave-Dataset: A Millimeter-Wave Radar Dataset for Human Activity Recognition

This repository contains the **HAR-mmWave-Dataset**, a comprehensive dataset for Human Activity Recognition (HAR) captured using a 77 GHz millimeter-wave (mmWave) radar.

A key feature of this dataset is the provision of raw radar data at two distinct quantization levels:
* **High-Precision (16-bit):** Serves as the ground truth or upper bound for performance evaluation.
* **Extremely Low-Precision (1-bit):** Ideal for research into low-power radar systems, data compression, robust feature extraction, and cross-modality learning.

This dataset was created as part of the research for the paper *"CMR-Net: A Cross-Modality Reconstruction Network for High-Accuracy 1-Bit SAR Target Classification"*.

## Dataset Specifications

The data was collected using a Texas Instruments AWR2243 mmWave radar sensor and a DCA1000EVM capture card. The radar was mounted on a tripod at a height of approximately 110 cm.

| Parameter              | Value         |
| :--------------------- | :------------ |
| Start Frequency        | 77 GHz        |
| Frequency Slope        | 45 MHz/µs     |
| Sampling Rate          | 2200 ksps     |
| Transmit Antennas (Tx) | 1             |
| Receive Antennas (Rx)  | 4             |
| Samples per Chirp      | 128           |
| Chirps per Frame (CPI) | 64            |
| Frames (CPIs) per Sample | 128           |
| Sample Duration        | 1.024 seconds |

## Data Collection Protocol

The dataset was collected with the participation of three male subjects aged 20-24.

### Activity Classes

A total of **10** distinct human activities were recorded. The classes are as follows:

1.  Waving up and down
2.  Waving left and right
3.  Waving
4.  Circling with the right hand
5.  Circling with the left hand
6.  Circling with both hands
7.  Kicking
8.  Sitting down
9.  Standing up
10. Turning back

### Collection Conditions

To ensure data diversity, each activity was performed under a combination of conditions:
* **Subjects**: 3 male participants.
* **Environments**: 3 different indoor scenarios (an office, a corridor, and a laboratory).
* **Distances**: 3 distinct distances from the radar sensor: 1.5m, 3.5m, and 5.5m.
* **Repetitions**: Each subject repeated each activity 20 times for every condition.

This protocol resulted in a total of 5,978 paired samples (1-bit and 16-bit) after data cleaning and processing.

## File and Folder Structure

The dataset is organized into two main folders:

* `Human activity recognition V2.0_Clipping/`: Contains the 16-bit high-precision data.
* `Human Activity_1bit v2.0_Clipping/`: Contains the 1-bit low-precision data.

The files are named according to the following convention:
`S<Subject_ID>_H<Environment_ID>_A<Action_ID>_D<Distance_ID>_<Repetition_ID>.npy`

* **S<1-3>**: Subject ID
* **H<1-3>**: Environment ID (1: office, 2: corridor, 3: laboratory)
* **A<1-10>**: Action ID (corresponding to the class list above)
* **D<1-3>**: Distance ID (1: 1.5m, 2: 3.5m, 3: 5.5m)
* **<1-20>**: Repetition ID

## Data Format and Preprocessing

All data files are in the `.npy` format, readable by NumPy in Python. The raw radar data has been pre-processed into a 4D tensor with the shape `(channels, frames, range_bins, doppler_bins)`.

## How to Cite

Our paper introducing this dataset and the CMR-Net framework is currently under review. If you use this dataset in your research, we kindly ask that you cite our paper once it is published.

In the meantime, you can cite this dataset repository directly. We also provide a placeholder BibTeX entry for the upcoming paper.

**To cite the dataset repository:**
> Jundong Qi, Weize Sun, & Lei Huang. (2025). *HAR-mmWave-Dataset: A Millimeter-Wave Radar Dataset for Human Activity Recognition*. GitHub Repository. https://github.com/embedded-qjd/HAR-Dataset-Project

**Placeholder BibTeX for the paper:**
```bibtex
@article{qi2025cmrnet,
  title={CMR-Net: A Cross-Modality Reconstruction Network for High-Accuracy 1-Bit SAR Target Classification},
  author={Qi, Jundong and Sun, Weize and Huang, Lei},
  journal={*Submitted for publication*},
  year={2025}
}
```

## Contact

For any questions regarding this dataset, please contact Jundong Qi.
