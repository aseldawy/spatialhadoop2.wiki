# Built-in Indexes
SpatialHadoop ships with several built-in spatial indexes. While advanced users can add their own spatial indexes in SpatialHadoop, this page only covers the use of the built-in spatial indexes.

# The General Indexing Command
The general command for building an index is:

	shadoop index <inpath> <outpath> sindex:<sindex> shape:<shape>
Where:

* <inpath> is the input file
* <outpath> is the output path where the index will be stored
* <sindex> is the type of index you can build which can take one of the values `grid`, `rtree`, `r+tree`, `r*tree`, `r*tree+`, `str`, `str+`, `quadtree`, `kdtree`, `zcurve`, or `hilbert`, which are described shortly.
* <shape> the type of shapes stored in the input file. This should be either a fully-qualified class name that extends the type [Shape](http://spatialhadoop.cs.umn.edu/doc-2.3/edu/umn/cs/spatialHadoop/core/Shape.html), or one of the short names of basic shapes such as `point` or `rectangle`.

# Types of Indexes
SpatialHadoop ships with the following nine types of indexes.

## 1. Uniform Grid
This index partitions the space into a uniform grid with equi-sized cells. The size of the grid is determined based on the input size such that, if the data is uniform, each grid cell would be stored in one HDFS block. We recommend using the grid index only if the data is uniformly distributed. The following picture gives an example of how a grid index looks like for a dataset of 10 million tweets. Notice that this picture shows the *MBR* of each partition which can be slightly smaller than the corresponding grid cell as the MBR has to be packed to contain the underlying data.

![Grid index of 10 million tweets](images/tweets_grid.png)

## 2,3. R*-tree, R*-tree+
This index uses the R*-tree splitting algorithm to divide the space into *good looking* partitions. This technique is adapted from the [R*-tree paper](https://doi.org/10.1145/93605.98741). It tries to create square partitions of equal sizes with a little overlap and overall area. To use the R*-tree index, add the parameter `sindex:r*tree` to the indexing command. A variation of this technique can be used with the parameter `sindex:r*tree+` which, in addition to using the R*-tree partitioning algorithm, ensures that the resulting partitions are non-overlapped by replicating the records that overlap multiple partitions. It is good to know that if the input dataset consists only of points, both `r*tree` and `r*tree+` will behave exactly in the same way. The picture below shows an example of an R*-tree-based index with 10 million points.

![R*-tree index of 10 million tweets](images/tweets_rstar.png)

## 4,5. STR, STR+
STR stands for Sort-Tile-Recursive which is a variation of R-tree described in:

S. T. Leutenegger, M. A. Lopez and J. Edgington, "STR: a simple and efficient algorithm for R-tree packing," Data Engineering, 1997. Proceedings. 13th International Conference on, Birmingham, 1997, pp. 497-506
[doi: 10.1109/ICDE.1997.582015](http://dx.doi.org/10.1109/ICDE.1997.582015)

We use STR to partition the data into several partitions such that each partition fits into an HDFS block. The records in each partition are stored as a simple text file in no particular order. Since STR does not replicate records, the boundaries of partitions might be expanded to completely enclose its contents which result in an overlap between partitions. A variation of this technique is called `str+` which ensures that partitions are non-overlapping by replicating records that overlap multiple partitions. The following picture gives an example of an STR index built for the same 10 million geo-tagged tweets mentioned earlier.

![STR index of 10 million tweets](images/tweets_str.png)

## 6,7. R-tree, R+-tree
An R-tree (R+-tree) index is exactly the same as the R*-tree (R*-tree+) index with an additional level of *local-indexes* inside each partition. Each partition is stored as a local R-tree optimized for disk access. The following picture gives an example to the R-tree index. Notice that this picture is exactly the same as the one shown above for R*-tree index because it only shows the global index.

![R-tree index of 10 million tweets](images/tweets_rstar.png)

## 8. Quad-tree
This index uses Quad-tree partitioning for the data which keeps partitioning the space into four quadrants of equal size until each partition fits into one HDFS block. Quad-tree does not provide any local indexes which means that each partition is stored as a text file. The example below gives an example of a Quad-tree index. Notice that some partitions are *packed* to contain the underlying data and they might look smaller than the expected boundaries of the corresponding Quad-tree node. In addition, Quad-tree typically generates a larger number of partitions than R-tree as the regular space partitioning causes some partitions to be nearly empty which results in a greater number of partitions. Finally, you can notice in this picture that no partitions are created for Quad-tree nodes that are completely empty.

![Quad-tree index of 10 million tweets](images/tweets_quadtree.png)

## 9. K-d tree
This index uses the K-d tree partitioning scheme to partition the space into equi-sized partitions such that each partition roughly fits in one HDFS block. Partitions in K-d tree are disjoint which means that some records might be replicated. No local indexes are currently supported for K-d trees. The following picture gives an example of a K-d tree for 10 million tweets.

![K-d tree index of 10 million tweets](images/tweets_kdtree.png)

## 10. Z-Curve
The Z-curve index partitions the records according to their order in the Z space filling curve. If the records are not points, their centroids are used to determine their location on the Z-curve. Each record is assigned to only one partition, i.e., no-replication, which means that partitions might overlap.

![Z-curve index of 10 million tweets](images/tweets_zcurve.png)

## 11. Hilbert Curve
The Hilbert curve index is very similar to the Z-curve index but it uses a Hilbert space filling curve instead of Z-curve.

![Hilbert curve index of 10 million tweets](images/tweets_hilbert.png)

# Index Layout on Disk
In the latest version of SpatialHadoop, the index is stored as raw files in the file system which makes it portable to move between different file systems. Each index is stored as one directory with the following files.

* `\_master.grid`: Contains information about the global index, in other words, it contains meta information about the partitions.
* `\_grid.wkt`: Another file that contains the same information as `_master.grid` but in a standard format that can be visualized using GIS applications, e.g., [QGIS](http://qgis.org/). For example, all the pictures displayed above were generated using QGIS using these WKT files.
* `part-xxxxx`: A set of files as one for each partition. If the index is a global-only index, e.g., K-d tree or grid, then each file is a text file with one object per line. If the index contains local indexes, e.g., R-tree and R+-tree, then each file contains an R-tree local index in addition to the data. The extension of each file indicates whether it is a text file (no extension) or R-tree (.rtree).

## Master file
The master file contains meta information about the partitions. Each line represents one partition and contains the following information separated by commas.
* `cell ID`: A unique ID for the cell that this partition represents.
* `x1`: The lowest x-coordinate of the minimum bounding rectangle (MBR) of the partition.
* `y1`: The lowest y-coordinate of the partition MBR.
* `x2`: The highest x-coordinate of the partition MBR.
* `y2`: The highest y-coordinate of the partition MBR.
* `record count`: Number of records in the partition.
* `partition size`: Total size of this partition in bytes. Notice that if the partition is compressed, this number represents the uncompressed size. If the file is locally indexed using an R-tree, this number represents the data size not including the index.
* `file name`: The name of the file, typically in the format `part-xxxxx`, which contains the data and, if exists, the local index of that partition.

## Master.WKT file
This file is never read by SpatialHadoop and is there for the sole reason of visualization of the global index. You can easily import this file into [QGIS](http://qgis.org/) or a similar GIS program to view how the global index looks like.

# Access the index programmatically
You can access both global and local indexes programmatically in case you write your own spatial operation. There are mainly two ways to access these indexes, in a MapReduce program, and in a standalone mode.

## Access the index in MapReduce
When you write a MapReduce job, you can access the global index in the job setup process, and the local index in the mapper.

To access the global index, you need to use the [SpatialInputFormat3](http://spatialhadoop.cs.umn.edu/doc-2.3/edu/umn/cs/spatialHadoop/mapreduce/SpatialInputFormat3.html). By default, this class parses the `rect` parameter in the configuration to run a range query against the index. In addition, you can supply your own `filter` function by supplying the class in the configuration parameter [SpatialSite.FilterClass](http://spatialhadoop.cs.umn.edu/doc-2.3/edu/umn/cs/spatialHadoop/core/SpatialSite.html#FilterClass). For example, the [Skyline](http://spatialhadoop.cs.umn.edu/doc-2.3/edu/umn/cs/spatialHadoop/operations/Skyline.html) operation defines a skyline filter using the command:

    job.setClass(SpatialSite.FilterClass, SkylineFilter.class, BlockFilter.class);

You can always define your own subclass of [BlockFilter](http://spatialhadoop.cs.umn.edu/doc-2.3/edu/umn/cs/spatialHadoop/mapred/BlockFilter.html) and supply it in the job configuration to access the global index as SpatialHadoop sets up the job.

In addition, you can access local indexes, if they exist, in the map function. If partitions are locally indexed using R-trees, SpatialHadoop will supply that tree to your map function. You can use the supplied R-trees for the query processing of the map function.

## Access in a standalone mode
You can also access both the global and local indexes without using the MapReduce engine. This can be useful if you are running interactive queries and do not want to pay the overhead of starting a MapReduce job. To access the global index, you can use the method [SpatialSite#getGlobalIndex](http://spatialhadoop.cs.umn.edu/doc-2.3/edu/umn/cs/spatialHadoop/core/SpatialSite.html#getGlobalIndex(FileSystem,%20Path)) which takes a file system and a path to the index, and retrieves the underlying global index as an instance of [GlobalIndex](http://spatialhadoop.cs.umn.edu/doc-2.3/edu/umn/cs/spatialHadoop/core/GlobalIndex.html). You can use that instance of GlobalIndex to decide which partitions you want to process.

Once you decide which partition you need to process, you can retrieve the corresponding local index using the following code snippet:

    FSDataInputStream in = fileSystem.open(rtree_path);
    in.skip(8); // Skip the first eight bytes which contain the signature of the R-tree
    RTree<Rectangle> rtree = new RTree<Rectangle>();
    rtree.setStockObject(new Rectangle());
    rtree.readFields(in);
    // ... Process the R-tree
    rtree.close(); // Automatically closes the underlying input stream

