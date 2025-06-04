# A study of water quality in a particular Placer County, California. 

I wanted to study how, based on chemical analyses of water, it is possible, for example, to identify areas of surface water pollution with precise geodata. In the future, based on the available data, it is possible to conduct a sanitary and environmental inspection of these areas.

This project is based on open sources https://data.cnra.ca.gov/dataset/water-quality-data

Special thanks to the 
### California Department of Water Resources 
(https://data.cnra.ca.gov/organization/dwr/portal/home) for updating this database periodically.

Several stages of analysis were worked out using the R language:
- Loading and cleaning data
- Identifying outliers
- Analysis of the distribution of different chemical elements in water
- Visualization on the map
- Comparison with standards


When cleaning and preparing data for analysis, several erroneous indicators in geographic coordinates were identified (there are some coordinates of water intake far beyond California, on the eastern side of the United States in the Atlantic Ocean :) )

Also, the recorded pH indicators of water were checked, which have too large deviations from the standard corridor of this indicator.


![Снимок экрана 2025-06-04 105648](https://github.com/user-attachments/assets/fd47f798-7412-4ef3-ae7e-2423f8cf4226)
![Снимок экрана 2025-06-04 105842](https://github.com/user-attachments/assets/bc562cd6-c81f-492f-96bb-5288a935c5a9)
![Снимок экрана 2025-06-04 105736](https://github.com/user-attachments/assets/f0a096b7-a0f4-42ad-9d85-39357f01572a)
