14. Weed Research
=================

 **Description:**

-   Weed pictures will not be stored in this database and the `weed_research` table was designed as a place holder which can used to facilitate linkage between weed pictures and other data collected at PSA on-farm sites. This table is presently empty. There are no validation columns in this table. Data in the `weed_research` table could be imported automatically with a script that automatically parse through the directories containing weed research pictures.

 **Relational Diagram:**

 ![](images/RD_weed_research.png)

**Data dictionary by table:**

`codes`:

| Columns | Data Type | Unit | Description                    |
|---------|:---------:|:----:|--------------------------------|
| code    |  char(3)  | *NA* | Lists all possible site codes. |

`treatments`:

| Columns   | Data Type | Unit | Description           |
|-----------|:---------:|:----:|-----------------------|
| treatment |  char(3)  | *NA* | Lists all treatments. |

`quadrats`:

| Columns | Data Type | Unit | Description         |
|---------|:---------:|:----:|---------------------|
| quadrat |  char(3)  | *NA* | Lists all quadrats. |

`times`:

| Columns | Data Type | Unit | Description                                     |
|---------|:---------:|:----:|-------------------------------------------------|
| time    |  integer  | *NA* | List all numeric/relative data collection time. |

`weed_research`:

| Columns   |  Data Type  | Unit | Description                            |
|-----------|:-----------:|:----:|----------------------------------------|
| cid       |    serial   | *NA* | Unique row id (ignore).                |
| code      |   char(3)   | *NA* | Site code.                             |
| treatment |   char(1)   | *NA* | Treatment in site.                     |
| quadrat   |   integer   | *NA* | Quadrat in treatment.                  |
| time      |   integer   | *NA* | Numeric/relative data collection time. |
| date      |     date    | *NA* | Picture data collection date.          |
| filename  | charvar(30) | *NA* | Picture filename.                      |
