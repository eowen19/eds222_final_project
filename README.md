# EDS222 Final Project: 
A repo to house the work for the final project of EDS222: Statistics for Environmental Data Science

# About
The blog page for this analysis can be found [here](https://eowen19.github.io/eds222_final_project/reports/blog-post.html). The topic of this analysis is acreage burnt in wildfires and how the method of mapping each fire influences the total accuracy of the acreage burnt value. The analysis looks at the relationship between GIS acres, as an accepted metric of fire size, comparative to other interpretations of acreage (auto-calculated, incident size) when compared to different mapping methods. 

# Organisation
This repo is organised in the following manner:
    README.md
    .gitignore
        data
            WFIGS_Perimeters_-803925530261361386572.csv
    docs
    reports
        blog-post.qmd
    _quarto.yml
    R
        final_project.qmd

# Data
- The WFIGS Wildfire Perimeters were sourced from the National Interagency Fire Center, Open Data Site. The data is fully accessible online and is publicly available; however, the data does routinely update and may differ slightly over time. The data can be accessed [here](https://data-nifc.opendata.arcgis.com/datasets/5e72b1699bf74eefb3f3aff6f4ba5511/explore?location=82.888831%2C158.620605%2C5)

# References
WFIGS. _Wildfire Interagency Fire Perimeters_ (2026). [NIFC](https://data-nifc.opendata.arcgis.com/datasets/5e72b1699bf74eefb3f3aff6f4ba5511/explore?location=82.888831%2C158.620605%2C5)

