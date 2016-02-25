# Built-in Indexes
SpatialHadoop ships with several built-in spatial indexes. While advanced users can add their own spatial indexes in SpatialHadoop, this page only covers the use of the built-in spatial indexes.

# The General Indexing Command
The general command for building an index is:

	shadoop index <inpath> <outpath> sindex:<sindex> shape:<shape>
Where:

* <inpath> is the input file
* <outpath> is the output path where the index will be stored
* <sindex> is the type of index you can build which can take one of the values `grid`, `rtree`, `r+tree`, `str`, `str+`, `quadtree`, `kdtree`, `zcurve`, or `hilbert`, which are described shortly.
* <shape> the type of shapes stored in the input file. This should be either a fully-qualified class name that extends the type [Shape](http://spatialhadoop.cs.umn.edu/doc-2.3/edu/umn/cs/spatialHadoop/core/Shape.html), or one of the short names of basic shapes such as `point` or `rectangle`.

# Types of Indexes
SpatialHadoop ships with the following nine types of indexes.

## 1. Uniform Grid
This index partitions the space into a uniform grid with equi-sized cells. The size of the grid is determined based on the input size such that, if the data is uniform, each grid cell would be stored in one HDFS block. We recommend using the grid index only if the data is uniformly distributed.

## 2. STR
STR stands for Sort-Tile-Recursive which is a variation of R-tree described in:

S. T. Leutenegger, M. A. Lopez and J. Edgington, "STR: a simple and efficient algorithm for R-tree packing," Data Engineering, 1997. Proceedings. 13th International Conference on, Birmingham, 1997, pp. 497-506
[doi: 10.1109/ICDE.1997.582015](http://dx.doi.org/10.1109/ICDE.1997.582015)

We use STR to partition the data into several partitions such that each partition fits into an HDFS block. The records in each partition are stored as a simple text file in no particular order. Since STR does not replicate records, the boundaries of partitions might be expanded to completely enclose its contents which result in an overlap between partitions.

## 3. R-tree
An R-tree index is exactly the same as the STR tree with an additional level of *local-indexes* inside each partition. Each partition is stored as a local R-tree optimized for disk access.

## 4. STR+
STR+ is very similar to STR tree. However, instead of assigning each record to one partition and expanded the partition, STR+ might replicate some records to multiple partitions in order to keep all the partitions completely disjoint.

## 5. R+-tree
The R+-tree is exactly the same as STR+ with additional *R-tree* local indexes inside each partition.

## 6. Quad-tree
This index uses Quad-tree partitioning for the data which keeps partitioning the space into four quadrants of equal size until each partition fits into one HDFS block. Quad-tree does not provide any local indexes which means that each partition is stored as a text file.

## 7. K-d tree
This index uses the K-d tree partitioning scheme to partition the space into equi-sized partitions such that each partition roughly fits in one HDFS block. Partitions in K-d tree are disjoint which means that some records might be replicated. No local indexes are currently supported for K-d trees.

## 8. Z-Curve
The Z-curve index partitions the records according to their order in the Z space filling curve. If the records are not points, their centroids are used to determine their location on the Z-curve. Each record is assigned to only one partition, i.e., no-replication, which means that partitions might overlap.

## 9. Hilbert Curve
The Hilbert curve index is very similar to the Z-curve index but it uses a Hilbert space filling curve instead of Z-curve.

# Index Layout on Disk
In the latest version of SpatialHadoop, the index is stored as raw files in the file system which makes it portable to move between different file systems. Each index is stored as one directory with the following files.

* `\_master.grid`: Contains information about the global index, in other words, it contains meta information about the partitions.
* `\_grid.wkt`: Another file that contains the same information as `_master.grid` but in a standard format that can be visualized using GIS applications, e.g., [QGIS](http://qgis.org/).
* `part-xxxxx`: A set of files as one for each partition. 