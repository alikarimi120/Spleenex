

# 📊 Access to the UT Spleen Dataset

The UT Spleen dataset comprises 450 ultrasound images. Each image in the dataset includes the following files:

- DICOM file: Original DICOM file for each ultrasound image. 
- Original PNG file: PNG format of the original ultrasound image. 
- Label NRRD file: NRRD format of the labeled ultrasound image. 
- Label PNG file: PNG format of the labeled ultrasound image. 
- Segmented points TXT file: Text file containing segmented points for each image.

## 📋 Dataset Specification

- **Task:** Spleen ultrasound segmentation and length measurement
- **Ultrasound systems:** Philips Affinity 70 and Supersonic Aixplorer

## 🔬 Dataset Features

Images have corresponding spleen masks and segmentation points. The paper reports that two radiologists and four computer engineering master's students annotated the images using 3D Slicer; a radiologist verified the labels and length measurements.

![Spleen ultrasound examples with segmentation masks and overlays](images/sample.png)

*Spleen ultrasound images, segmentation masks, and overlays from the study.*

## 📊 Dataset Statistics


- Total images: 450
- Total patients: 450
- The local records CSV contains 450 records; its patient-code column has 438 distinct nonempty values.
- Local files: 450 DICOM images, 450 PNG images, and 450 each of PNG masks, NRRD masks, and TXT segmentation files
- Ultrasound systems: Philips Affinity 70 and Supersonic Aixplorer

### Dataset Structure

Below is a overview of the UT Spleen dataset.

```bash
spleenex/
├── spleenex_records.csv
├── images/
│   ├── 1/1.dcm
│   ├── 1/1.png
│   └── ...
└── masks/
    ├── 1/1.nrrd
    ├── 1/1.png
    ├── 1/1.txt
    └── ...
```

The CSV indexes image and mask paths and patient codes. Numbered directories group each image record and its corresponding masks and segmentation points.

### Annotation and Study Evaluation

The paper reports that two radiologists and four computer engineering master's students segmented the spleen using 3D Slicer and measured spleen length; a radiologist verified the labels and measurements. Images were assigned coded identifiers and shared with patient consent.

The study describes an 80:20 patient-level train/test split and five-fold cross-validation. Its proposed segmentation method reports mean Dice of 96.82%, mean IoU of 94.17%, and mean percentage length error of 3.64%. The local files are not organized into the paper's train/test splits.

## 💻 Code & Resources

See [Dataset Structure](#dataset-structure) for the available files and their organization.

## 📥 How to Access

To request access to the UT Spleen dataset, please complete the following form:

**🔗 [Access Request Form via Google Forms](https://forms.gle/iCbGzxiCwW9oyNMcA)**

## 🏥 Ethical Considerations

The study was approved by the Physical Education and Sport Sciences at the University of Tehran (approval code: **IR.UT.SPORT.REC.1402.127**). Participants provided written informed consent; images were assigned coded identifiers and shared with patient consent.

## 📜 Usage Policy

By accessing the dataset, you agree to:

✅ Use the dataset **solely for academic and non-commercial research purposes**

✅ Properly **cite the related publication** in any resulting research outputs

✅ **Not redistribute** the dataset to third parties without explicit permission

✅ Comply with all **ethical standards and regulations** regarding medical data usage

✅ Protect patient privacy and **not attempt to re-identify individuals**

## 📧 Official Contact

**Ali Karimi**

School of Electrical and Computer Engineering, College of Engineering, University of Tehran, Tehran, Iran

- 📧 **Email:** [aliiikarimi@ut.ac.ir](mailto:aliiikarimi@ut.ac.ir), [alikarimi120@gmail.com](mailto:alikarimi120@gmail.com)
- 🐙 **GitHub:** [@alikarimi120](https://github.com/alikarimi120)
- 💼 **LinkedIn:** [alikarimi120](https://www.linkedin.com/in/alikarimi120/)

## 📚 Citation

If you use this dataset in your research, please cite the following paper:

```bibtex
@article{karimi2025improving,
  title={Improving spleen segmentation in ultrasound images using a hybrid deep learning framework},
  author={Karimi, Ali and Seraj, Javad and Mirzadeh Sarcheshmeh, Fatemeh and Fazli, Kasra and Seraj, Amirali and Eslami, Parisa and Khanmohamadi, Mohamadreza and Sajjadian Moosavi, Helia and Ghattan Kashani, Hadi and Sajjadian Moosavi, Abdoulreza and others},
  journal={Scientific Reports},
  volume={15},
  number={1},
  pages={1670},
  year={2025},
  publisher={Nature Publishing Group UK, London}
}
```

## 📄 License

Academic use is permitted. For commercial use, please contact us for permission.
