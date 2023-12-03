# Verbal representations of compounds
General text-trained LLMs are not chemistry experts. To let LLMs understand the chemical reaction information better, we need to use the language that general LLMs would understand. Small differences in the elements of chemical reactions impact the reaction significantly. Therefore, chemists describe the elements (functional groups) that might impact reactions in a descriptive chemistry language. Thus, here, we translate the chemical representation as 'verbal representation,' composed of descriptive names of chemical functional groups. 

This conversion is done by `src/preprocessing/annotator.py`

Here is an example: 
* Brand name: Paracetamol
* Chemical formula: C8H9NO2
* Chemical name: N-acetyl-para-aminophenol
* Verbal representation: aromatic alcohol - aromatic amide - etc.

![image](https://github.com/Ohyeon5/syn-search/assets/37698036/266fff46-585e-4e41-9e69-0a8d50699f31)
