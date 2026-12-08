
# Reduction routines for the “Observational Techniques using the Nordic Optical Telescope” course


These notebooks are meant for the specific course.

---
Please make sure to create a new clean virtual environment in the root of this repository 
and install the library versions listed in the requirements. The routines have only been tested with these library versions.

In the main project directory you need to create another directory/ies containing the raw files 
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


### Example Structure
```text
project-root/
├── .venv/
├── imaging_reduction.ipynb
├── spectroscopy_reduction.ipynb
├── Object_1_imaging/          <-- One folder per object
│   ├── science_1.fits         <-- Science .fits for all filters used for this object
│   ├── flats.fits             <-- All Flats for the filters used for this object 
│   └── biases.fits            <-- All Bias (usually around 11)
└── Object_2_spectroscopy/     <-- Separate folder for another object
    ├── science.fits           <-- Science .fits 
    ├── std_star.fits          <-- Standard Star .fits 
    ├── arc_lamp.fits          <-- Arc Lamp .fits 
    ├── flats.fits             <-- All Flats (usually around 5)
    └── biases.fits            <-- All Bias (usually around 11)
```

---
**ALSO!**

Make sure to visit
- https://github.com/astropy/specreduce-data/tree/main/specreduce_data/reference_data/onedstds
- https://docs.astropy.org/projects/specreduce/en/latest/specphot_standards.html

To find if the selected Standard Stars appear in the catalogues 
