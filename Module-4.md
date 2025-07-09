## Data Warehousing ##
- A subject-oriented, integrated, time-variant and non volatile collection of data in support of management's decision-making process
- Subject-oriented:focused on specific subject, ignore unrelated data
- Integrated:Heterogeneous sources, integrated and cleaned
- Time-variant:Historical data, longer time span and timestamped data
- Nonvolatile: separated from operational data, not updated in place for operational change

### OLTP vs OLAP ###
- Online Transactional Processing (OLTP): Transaction-oriented task, daily operations:insert, update, delete
- Online Analytical Processing (OLAP): Complex queries on historical data and decision making


  |     | OLTP | OLAP |
  |     | (Operational System) | (Data Warehose) |
  |-----|-----|-----|
  |**Source of data**  | Operational data; OLTP's are the original source of the data  | Consolidation data   |
  |**Purpose of data**  | To control and run fundamental business tasks   | To help with planning, problem solving, and decision support   |
  |**What the data Reveals**  | A snapshot of ongoing business process | Multi-dimensional views of various  kinds of business activities|