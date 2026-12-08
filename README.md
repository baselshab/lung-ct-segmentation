# lung-ct-segmentation
Description:`3D Lung CT Image Segmentation using Deep Learning, U-Net, and MONAI to identify and segment lung infections.`



## 1. Data Preprocessing

**Notebook:** `01_Data_Preprocessing.ipynb`

- معالجة 199 حالة من CT Images والـ Infection Masks المقابلة لها.
- تطبيق Resampling لتوحيد X وY Spacing إلى 0.75 mm، مع الحفاظ على Original Z Spacing.
- تطبيق Clipping لقيم HU ضمن النطاق [-1000, 1000].
- تطبيق Normalization لتحويل قيم الصور إلى النطاق [0, 1].
- استخدام Linear Interpolation للـ CT Images وNearest Neighbor Interpolation للـ Masks.
- التحقق من Image-Mask Alignment والـ Binary Masks.
- اجتازت جميع الحالات الـ199 فحوص Quality Control بنجاح.

## 2. Dataset Analysis

**Notebook:** `02_Dataset_Splitting.ipynb`

تم تحليل خصائص الـ Dataset قبل تقسيمها، وكانت النتائج كالتالي:

- Total Cases: 199
- Total Slices: 13,705
- Positive Slices: 4,981 (36.34%)
- Negative Slices: 8,724 (63.66%)
- Positive Voxels: 0.41%
- Background Voxels: 99.59%

كما تم تحليل Lesion Volume وClass Imbalance وتوزيع Z Spacing.

## 3. Dataset Splitting

تم تقسيم البيانات باستخدام Case-Level Splitting بدلاً من Slice-Level Splitting لتجنب Data Leakage.

تم استخدام Modified Stratified 5-Fold Cross Validation بالاعتماد على Lesion Volume، مع تخصيص Independent Test Set ثابتة.

| Dataset Split | Cases |
|---|---:|
| Total Dataset | 199 |
| Development Set | 169 |
| Training per Fold | 136 |
| Validation per Fold | 33 |
| Independent Test Set | 30 |
| Number of Folds | 5 |
| Random Seed | 42 |

تم تخصيص الـ 4 Pilot Cases للتدريب فقط في جميع الـ Folds.

تم إجراء Data Leakage Verification والتأكد من عدم وجود Overlap بين Case IDs في مجموعات Training وValidation وTest داخل كل Fold.

## 4. Shared Dataset

تم حفظ البيانات المعالجة والتقارير وملفات التقسيم على Google Drive المشترك.

[Google Drive – Lung Datasets](https://drive.google.com/drive/folders/1RPCPGqRLaArrcDwPMBsdngIS2XPwhK0w)

**Dataset Structure:**

```
COVID-19-20_Preprocessed/
├── images/
├── masks/
├── metadata/
└── splits/
    ├── dataset_splits.json
    ├── case_assignments.csv
    ├── fold_summary.csv
    ├── split_distribution.csv
    ├── spacing_distribution.csv
    ├── lesion_distribution.csv
    └── leakage_verification.csv
```

تم حفظ جميع الملفات والتحقق من صحتها بنجاح.

يجب استخدام ملف `dataset_splits.json` نفسه في كل من 2D Model و2.5D Model لضمان Fair Comparison وReproducibility.

## 5. Dataset Limitations

تم تحديد عدة تحديات أثناء Dataset Analysis:

- Class Imbalance بين Lesion Voxels وBackground Voxels.
- عدم توازن توزيع Positive Slices وNegative Slices.
- Variable Z Spacing، مما يؤثر على Spatial Context في 2.5D Model.

سيتم التعامل مع هذه التحديات خلال مراحل Dataset Preparation وModel Training وEvaluation.

