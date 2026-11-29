# lung-ct-segmentation
Description:`3D Lung CT Image Segmentation using Deep Learning, U-Net, and MONAI to identify and segment lung infections.`



1. تم
    Data Inspection – فحص البيانات والتأكد من تطابق CT والـMask.
2. تم تجريبيًا
    Resampling – توحيد X/Y spacing إلى 0.75.
3. تم تجريبيًا
    Normalization – تحويل قيم CT إلى نطاق [0,1].
4. Data Quality Check – عرض الصور والـMasks بعد المعالجة والتأكد من جودتها.
5. Data Splitting – تقسيم الحالات إلى Training وValidation وTesting.
6. 2D Slice Extraction – استخراج الشرائح من الصور ثلاثية الأبعاد.
7. Resize / Padding – توحيد أبعاد الشرائح إذا احتاج النموذج ذلك.
8. Data Augmentation – زيادة تنوع بيانات التدريب مثل التدوير والقلب.
9. DataLoader – تجهيز البيانات لإدخالها إلى U-Net.
ملاحظة: لا نحتاج نطبق كل الخطوات على الـMask بنفس طريقة CT؛ مثلًا Normalization لا يُطبق على الـMask، وAugmentation لازم يطبق على الصورة والـMask بنفس التحويلات المكانية.

يعني حاليًا بعد إكمال المعالجة وحفظ البيانات، أهم خطوة هي Data Quality Check، وبعدها ننتقل لتقسيم البيانات.
