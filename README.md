# Sun to Earth: 15 Years of Solar Wind in 3D

Interactive 3D view of 5,362 days of NASA OMNIWeb daily data (2010 to 2024). Each dot is one day, placed by its first three principal components and colored by k-means group (quieter vs. more active days).

- **PC1:** solar wind speed and temperature plus geomagnetic activity (Kp, AE, Dst)
- **PC2:** solar activity (sunspots, F10.7)
- **PC3:** wind type (density vs. speed)

Main finding: the two groups touch along one boundary with no gap, so geomagnetic activity behaves like a continuum rather than two distinct types of days.

Built with R (PCA, MDS, Ward and k-means clustering) and Plotly.js.
Course project for ISQS 6350 Multivariate Analysis, Texas Tech University, Fall 2026.

Data: NASA Goddard Space Flight Center, Space Physics Data Facility, [OMNIWeb](https://omniweb.gsfc.nasa.gov/).
