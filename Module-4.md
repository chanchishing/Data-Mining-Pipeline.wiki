## Data Warehousing ##
- A subject-oriented, integrated, time-variant and non volatile collection of data in support of management's decision-making process
- Subject-oriented:focused on specific subject, ignore unrelated data
- Integrated:Heterogeneous sources, integrated and cleaned
- Time-variant:Historical data, longer time span and timestamped data
- Nonvolatile: separated from operational data, not updated in place for operational change

### OLTP vs OLAP ###
- Online Transactional Processing (OLTP): Transaction-oriented task, daily operations:insert, update, delete
- Online Analytical Processing (OLAP): Complex queries on historical data and decision making



  |     | OLTP (Operational System) | OLAP (Data Warehouse) |
  |-----|-----|-----|
  |**Source of data**  | Operational data; OLTP's are the original source of the data  | Consolidation data   |
  |**Purpose of data**  | To control and run fundamental business tasks   | To help with planning, problem solving, and decision support   |
  |**What the data Reveals**  | A snapshot of ongoing business process | Multi-dimensional views of various  kinds of business activities|
  |**Inserts and Updates**  | Short and fast inserts and updates initiated by end user | Periodic long-running|  batch jobs refresh the data |
  |**Queries**  | Relatively standardized and simple queries Returning relatively few records | Often complex queries involving aggregations |
  |**Processing Speed**  | Typically  very  fast | Depends on the amount of data involved; batch data refreshes and complex queries may take many hours; query speed can be improved by creating indexes |
  |**Space Requirements**  | Can be relatively small if historical data is archived  | Larger due to the existence of aggregation structures and history data; requires more indexes than OLTP |
  |**Database Design**  | Highly normalized with many tables  | Typically de-normalized with fewer tables; use of start and/or snowflake schemas |
  |**Backup and Recovery**  | Backup religiously: operational data is critical to run the  business, data loss is likely to entail significant monetary loss and legal liability  | Instead of regular backups, some environments may consider simply reloading the OLTP data as recovery method |


### Data Warehouse Model ###
- Fact table (e.g. sales) vs dimension table (e.g. item)
- Star Schema: one fact table multiple dimension tables
- Snowflake Schema: one fact table multiple levels of dimension tables
- Fact Constellation Schema: Multiple fact tables shared dimension tables, e.g. Sales, Shipping table (Fact table) shares the Item table (dimension table)

### Data Cube ###
- Multi-dimensional data model
  - Dimensions: cube attribute (e.g. year, product, color)
  - Facts: numeric measure (e.g. sales volume)
  - Data Cube Operations
     - roll-up: aggregation (daily=> monthly)
     - drill-down : reverse of roll-up (North America=> USA, Mexico,...)
     - pivot: rotate (<country, item> => <item, country>)
     - slicing: select along a single dimension (country="USA")
     - dicing: select along multiple dimensions (country="USA", year="2011-2020")

#### Cuboid ####
A cuboid is a multidimensional structure that aggregates data based on different combinations of dimensions. For example, if you have dimensions like time, product, and location, a cuboid could represent sales aggregated by time and product, another by time and location, and so on. 

#### Lattice Cuboids ####
A lattice, in this context, is a specific arrangement of these cuboids for multidimensional data analysis, where each "cuboid" represents a different combination of dimensions. It's essentially a way to organize and access pre-calculated aggregations (group-bys) of data, allowing for efficient online analytical processing (OLAP). 

#### Data Cube Materialization ####
- Full materialization: pre-compute all cuboids and cells
- No materialization: no precomputation, on-demand
- Partial materialization: heuristically pre-compute some cuboids and cells
   - Iceberg Cube: Provide minimum support, only compute cuboid cells that are above certain threshold (e.g. >$10K in sales)
   - Multiway Array Aggregation:
       - Bottom-up computation, start from base cuboid (ABC)
       - Simultaneously aggregate along multiple dimensions (ABC => AB, AC BC)
       - Until Full cube materialization (not suitable for high dimension) 
   - Top-down computation:
       - Starting from all
       - Iceberg pruning , divide dimensions into partitions while > threshold
   - Bottom-up computation & top-down expansion of shared dimensions

#### Data Warehouse Architecture ####

Data Sources => Staging area => Warehouse => Data Marts => Users

- Data Sources
   - Flat files
   - Operational systems
   - CRM, ERP
   - Structured, semi-structured, unstructured
- Staging (ETL)
   - **E**xtrct data from various data sources
   - **T**ransform data
   - **L**oad data into the data warehouse
- Warehouse
   - Raw data, meta-data, summary data
   - Data marts: subsets with specific focuses
   - Supports analysis, reports, data mining
   - Cloud-based Data Wareouse
      - Scalability, elasticity (e.g. Snowflake)
