If you want to run experiments, you will need datasets. We have made use of a couple of datasets which are publicly available to test our library with. More information about this is also available in the documentation on the repo of our accompanying app: [FairRecKit app](https://github.com/TheMinefreak23/fair-rec-kit-app)

With dataset we mean a set of multiple files which contain different information, e.g. a file containing user-item ratings, user info, item info, artist info, etc. We have made use of MovieLens and LastFM datasets, containing data related to movies and music, with explicit and implicit ratings respectively. 

The raw data you can download from the links below can be corrupted or malformed in some way. We have pre-processed all data before using them in our pipelines.

A list of the datasets we have worked with and where to find them:
* [LastFM-360k](https://www.upf.edu/web/mtg/lastfm360k)
* [LastFM-1b](http://www.cp.jku.at/datasets/LFM-1b/)
* [LastFM-2b](http://www.cp.jku.at/datasets/LFM-2b/)
* [MovieLens-100k](https://grouplens.org/datasets/movielens/100k/)
* [MovieLens-25m](https://grouplens.org/datasets/movielens/25m/)

# Adding datasets
The following section will describe how to use the sets listed above, but also any other sets you would like to use in combination with the FairRecKit. If you have trouble following any of the steps, be sure to check out the existing code.
An important thing to note: the lib supports accessing tables dynamically based on the keys of a dataset matrix. However, as of now, only tables that have a direct one-to-one relation between keys are supported. This means that it is not possible to dynamically link between tables using foreign keys that have (indirect) one-to-one relations.

## Processor
The processer (template) does 3 things:
1. Process event tables to a `List[DatasetTableConfig]`
2. Process matrices to a `List[DatasetMatrixConfig]`
3. Process tables to a `List[DatasetTableConfig]`

In order for the template to succeed, at least one configuration from steps 1 and 2 combined needs to succeed. The reason for this is that you will need at least one matrix in order for it to be used in an experiment. If this fails but an event table succeeds, it is possible to generate your own matrices.
Processors are dynamically inferred in the `DataRegistry` by scanning the data directory of the registry for the following keywords in the sub-directories: `ML-100K`, `ML-25M`, `LFM-360K`, `LFM-1B`, `LFM-2B`. In turn, this runs the processor automatically when no configuration file can be found. This only needs to happen once, as long as the configuration file exists.
The difference between step 1 and 3 is that in step 1 the tables are user events, which can be used to generate another matrix by counting the amount of times a specific user-item event has happened for each user; whereas the tables in step 3 are available for all the matrices in the dataset to get extra information from (and also to generate the previously mentioned matrix).

## DatasetTableConfig
```
primary_key: List[str]                  combined form the primary key of the table.
foreign_keys: Optional[List[str]]       individual keys that can be used to access other tables (as primary key).
columns: List[str]                      individual column names that are accessible in the table.
num_records: int                        needs to be > 0 to succeed (obviously as otherwise the table is empty).
file: DatasetFileConfig
```
The table configuration is expected to be structered as: `primary_key + columns + foreign_keys`. Any entries in the `foreign_keys` that are already present in the `primary_keys` are neglected.

An example of what the configuration could look like:
```
primary_key: ['user_id']
columns: ['user_name']
foreign_keys: ['item_id']
```
which results in `['user_id', 'user_name', 'item_id']` as the table header. This should match the structure of the file on disk.

Moreover, the `_` is the delimiter which is used to separate the keys/columns values. The first half is expected to be a prefix that differentiates the entire value to be unique within the dataset when duplicates exist for the second half. The second half of the split is the actual name of the key/column (e.g. `user_id` and `item_id` are both named `id` but the prefix is different, making them unique). Of course, keys don't *have* to be unique as they can be used to link tables together (like in an SQL database). Lastly, the values of the primary key are expected to be unique for all rows in the table.

## FileOptionsConfig
```
sep: Optional[str]              None (default) which is the '\t', other possible values are ',' and '|'
compression: Optional[str]      None (default), other possible value is 'bz2' 
                                  (when you need to re-export the file this is advised as it saves ~70% of memory)
encoding: Optional[str]         None (default) which is 'utf-8', other possible values are 'ISO-8859-1'.
header: bool                    False (default), whether the file contains a header on the first line 
                                  (when True, this header is ignored as the header is inferred from the keys and columns as explained before)
```

## DatasetFileConfig
```
name: str                       the file name (required for obvious reasons)
options: FileOptionsConfig      the file options
```

## DatasetMatrixConfig
All four of these configurations need to succeed:
```
table: DatasetTableConfig
ratings: RatingMatrixConfig
user: DatasetIndexConfig
item: DatasetIndexConfig
```

## RatingMatrixConfig
```
rating_min: (float) needs to be > 0.0
rating_max: (float) needs to be >= rating_min
rating_type: (str) needs to be either 'explicit' or 'implicit'
```

## DatasetIndexConfig
```
file_name: (str)            None is allowed (default)
                              optional when there is a need for an indirection array that maps the matrix indices to their original indices 
                              (which are used to connect them to the tables from step 3)
key:                        the name of the key (to connect them to the tables from step 3)
num_records: (int)          needs to be > 0 to succeed
```
