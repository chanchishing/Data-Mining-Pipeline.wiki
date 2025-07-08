## Data Preprocessing ##

### Potential Issues with Data ###
- Missing
- Errors
- Inconsistency
- Availability

## Data Cleaning ##
- Incomplete: Remove or fill in missing Value
  - Remove objects/attributes
  - Manually fill in missing values
  - Automated fill in missing values
     - Global constant, attribute mean, class mean
     - Estimated value: regression, kNN, probabilistic methods,...

- Noisy: Smooth noisy data, identify/remove errors/outliers
  - Regression (linear, polynomial, logistic)

    Fit data with regression functions

  - Clustering

    Group data into clusters, detect and remove outliers


- Inconsistent: Resolve inconsistencies
  - Semantic-based checking

    Metadata, attribute relationships (e.g. age vs DOB)

  - Data understanding

    statistical analysis, visualization (e.g. scatter plot)


## Data Integration ##
- Combines data from multiple sources
  - Entity identification (e.g. users, items)
  - Redundant data (e.g. correlation analysis)

### Correlation Analysis ###

- Numerical Attributes: Correlation Coefficient

  $r_{A,B}= \dfrac{\sum_{i=1}^N(a_i-\overline{A})(b_i-\overline{B})}{N\ \sigma_A\ \sigma_B}=\dfrac{\sum_{i=1}^N(a_i)(b_i)-N\ \overline{A}\ \overline{B}}{N\ \sigma_A\ \sigma_B}$

- Nominal attributes: chi-square test

- Correlation does **NOT** imply cauuseality