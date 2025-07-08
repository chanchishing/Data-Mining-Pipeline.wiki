## Data Preprocessing ##
Prepare your data so that they are ready suitable for downstream analysis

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

- Nominal attributes: chi-square test [More Details on test of Indepenence](https://github.com/chanchishing/Statistics-Class/wiki/Test-For-Homogeneity-and-Independence)

  $\chi_{df=(r-1)\ (c-1)}^2=\sum_{i=1}^c \sum_{i=1}^r \dfrac {(o_{ij}-e_{ij})^2} {e_{ij}}$
 
  $c$ and $r$ are no. of rows and columns count of confusion table
 
  The chi-square statistic is used to calculate a p-value. The p-value represents the probability of observing the data (or more extreme data) if the variables were truly independent. A small p-value (typically less than 0.05) suggests that the observed relationship is not likely due to chance, and we reject the null hypothesis of independence (**not corelated**). 

- Correlation does **NOT** imply causality

## Data Transformation ##

- Smoothing: noise removal/reduction
- Aggregation e.g. cites => states (n-to-1)
- Generalization e.g. city => state (1-to-1)
- Normalization: feature scaling
- Discretization: continuous => intervals
- Attribute construction: new attribute from existing ones

### Normalization ###

- Min-max normalization

  Map attribute values from attribute [min, max] to [min',max']; Depends on application, $max'$ and $min'$ are often 1 and 0

  $v'=\dfrac{v-min}{max-min} \ (max'-min')+min'$

- Mean normalization

  $v'=\dfrac{v-mean}{max-min}$

  mean value will be scaled to zero, scaled +ve value are data points above mean; scaled -ve value are data points below mean 

- z-score normalization (Standardization)

  $v'=\dfrac{v-mean}{standard\ deviation}$

### Discretization ###

- Continuous => intervals
- Split or merge
- Supervised or unsupervised
   - Unsupervised Discretization (without pre-determined class labels)
     - Binning and histogram analysis (equal width, equal frequency)
     - Clustering analysis
     - Intuitive partitioning 

   - Supervised Discretization  (with pre-determined class labels)
     - Entropy-based interval splitting (lower entropy mean "purer" class distribution)
     - $\chi^2$ analysis-based interval merging (lower $\chi^2$ means class intervals are independent to each other)

### Data Reduction ###

Reduce data size to make it more efficient to run and analyzed

- Dimensionality reduction: reduce no. of attributes (only use attributes that are informative) 
    - Forward selection: keep adding (most informative) attributes
    - Backward elimination: keep removing (least informative) attributes
    - Feature engineering: use domain knowledge, decision tree induction
    - Principle Component Analysis (PCA): transform multi-dimensional data to a fewer dimension by using the first few orthogonal vectors(principle components) identified from the data
    - Wavelet Transformation: mathematical method used to analyze signals by breaking them down into different frequency components and only stores the strongest wavelet coefficients


- Numerosity reduction: reduce no. of data objects (rows)
    - Parametric methods
        - Assume the data fits a certain model
        - Estimate model parameters using regression methods (linear, multi-linear, log-linear)
    - Non-parametric methods
        - Do not assume a cetain model
        - Use fewer/smaller data representations

    - Sampling
        - Select representative subset of data points, there are different sampling methods for differen scenaarios
          - Random sampling with replacement
          - Random sampling wihtout replacement
          - Cluster sampling (only sample from a sub-class)
          - Stratified sampling (make sure every sub-class is sampled/represented)

    - Aggregation/Histogram bucket/Clustering: combine multiple data points into one data point (e.g. group by state, group by age range)
