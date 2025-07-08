##  Data Understanding ##

- Data objects and attributes
- Data statistics
- Data visualization
- Data  similarity

###  Data Attributes Types ###
- Categorical (Nominal, Binary, Ordinal)
- Numeric (Discrete, Continuous)

###  Data Statistics ###

- Categorical: % of each value

- Numeric: 
  - Central tendency (Mean, Median, Mode, Midrange $\frac{Max-Min}{2}$)
    - Positive Skew, Negative Skew, Symmetrical

  - Dispersion
    - Range, Quartiles (Q1-25%,Q3-75%), IQR($\frac{Q3-Q1}{2}$), Variance(standard deviation)

###  Data Visualization ###

- Boxplot
  - Box(Q1,Q2,Q3,IQR)
  - Whiskers $1.5 \times IQR$ (default of Python ```matplotlib```)
  - Outliers 

- Histogram
  - x:bin grouping, y:frequency

- Quantile Plot
  - x:percent, y:quantile

- Quantile-Quantile Plot (QQ-plot)

- Scatter Plot, Pairwise Scatter Plot 

###  Data Similarity ###

- Object Similarity/Dissimilarity
  - Object matrix: n rows of object x p columns of attributes
  - Similarity/Dissimilarity matrix: n rows of object x n columns of matrix, each entry is $d(i,j)$ or $ds(i,j)$ to denote similarity or dissimilarity

- Similarity for Norminal Attributes

    - Similarity $s(i,j)=1$ if $i=j$; otherwise $s(i,j)=0$, diagonal of Similarity Matrix will be always 1
    - Dissimilarity $d(i,j)=1$ if $i \ne j$; otherwise $d(i,j)=0$, , diagonal of Dissimilarity Matrix will be always 0
    - Customized Similarity, e.g. white is similar to silver but not similar to red. Customized Similarity may applicable depends on different application settings

- Similarity for Binary Attributes
    - if the Attribute is Symmetric (equal chance of Y or N), Similarity can be calculated same as Nominal Attributes or using **Hamming Distance**, the number of attributes at which the values are different, smaller Hamming Distance the data objects are more similar.
    - if the Attribute is Asymmetric (not equal chance of Y or N),

        Given

        |     | B=Y | B=N | sum |
        |-----|-----|-----|-----|
        |**A=Y**  | q   |  r  | q+r |
        |**A=N**  | s   |  t  | s+t |
        |**sum**  | q+s |  r+t| s+t |

        - If Symmetric variable, $d(i,j)=\frac{r+s}{q+r+s+t}$
        - If Asymmetric variable, $d(i,j)=\frac{r+s}{q+r+s}$, where we encode 'Y' is the case we are interested and the 'N' case as the norm (usually dominant in number) case
        - If Asymmetric variable, $s(i,j)=\frac{q}{q+r+s}=1-d(i,j)$, $s(i,j)$ is also known as **Jaccard Coefficient**


- Similarity for Ordinal Attributes
    - Encode ordinal rank to rank score according to rank order $r \in \\{1,\cdots,max_{rank}\\}$
    - Normalize rank score $z=\frac{r-1} {max_{rank}-1}$, $z$ is between 0 and 1
    - Use difference of normalized rank score to determine similarity between attributes

- Similarity for Numeric Attributes
    - dissimilarity can be measured by **Minkowski distance**(l_p norm)

      $d(i,j)=\left(\left|x_{i1} - x_{j1}\right|^p + \left|x_{i2} - x_{j2}\right|^p + \cdots + \left|x_{in} - x_{jn}\right|^p \right)^{\frac{1}{p}}$
 
      - $p=1$: Manhattan distance
      - $p=2$: Euclidean distance
    - Minkowski distance is always positive and obeys is triangular inequality : $d(i,j) \le d(i,k) + d(k,j)$
    
    - **Cosine Similarity/Angular Similarity** 

      $cos(\theta)=cos(A,B)=\frac{A \cdot B}{\left|A\right|\ \left|B\right|}=\frac{\sum_i A_iB_i}{\sqrt{\sum_i A_i^2}\sqrt{\sum_i B_i^2}}$

      - $A,B$: vector form of two data points
      - $cos(\theta)$ is between -1 and 1. The more $cos(\theta)$ closer to zero, A and B are more similar.

- Mixed Attribute Types
    - Weighted sum across attributes, there are different technique to determine weight $w_i$, such as attribute selection,...etc.  

      $d_{weight}(i,j)=\frac{\sum_i w_i\ d(i,j)}{\sum_i w_i}$


- Sequential Data, Time Series Data Similarity
    - Euclidean distance matching (same Date/time period attribute)
    - Dynamic Time wrapping matching
    - Minimum jump cost

