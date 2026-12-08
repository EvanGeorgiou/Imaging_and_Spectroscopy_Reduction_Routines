
# Reduction routines for the “Observational Techniques using the Nordic Optical Telescope” course


These notebooks are meant for the specific course.

---
Please make sure to create a new clean .venv to install the requirements. 
The routines have only been tested with these library versions.

In the new .venv directory you need to create another directory containing the raw files 
(Science, Standard Star, Flats, Bias and Arc-Lamp). 
You need to have a different directory for each different object accompanied by all the calibration files necessary. 

For example, 

The Imaging reduction routine requires 1 raw directory, per object, containing:
- Science files (from all the filters used)
- Flat files (usually 3 Flats per filter)
- Bias files 


The Spectroscopy reduction routine requires 1 raw directory, per object, containing:
- Science file
- Standard Star file
- Arc-Lamp (HeNe) file
- Flat files
- Bias files

---
**ALSO!**

Make sure to visit
- https://github.com/astropy/specreduce-data/tree/main/specreduce_data/reference_data/onedstds
- https://docs.astropy.org/projects/specreduce/en/latest/specphot_standards.html

To find if the selected Standard Stars appear in the catalogues 
