# Module functions
The top level functions are described here (in approximate order of importance). Each can be invoked as `rmtable.<function>()`.

**read_FITS(filename)**  
Creates a new rmtable object by reading in data from a FITS file.  
Note that this function does not verify that the data is in the RMTable format -- it will attempt to read any FITS table.

**read_tsv(filename)**
Creates a new rmtable object by reading in data from a TSV (tab-separated values) file.  
Note that this function does not verify that the data is in the RMTable format -- it will attempt to read any TSV table.

input_numpy(array,verbose=False,verify=True,keep_cols=[],coordinate_system='icrs')
Creates a new rmtable from a Numpy ndarray (Numpy's version of a table).  
Requires that array has named columns matching standard column names. Will automatically fill in missing columns with default values. Non-standard columns listed in keep_cols will be kept, otherwise they will be discarded.  
verbose (Boolean): report missing columns
verify (Boolean): check if values conform to standard.
keep_cols (list): List of extra columns to keep.
coordinate_system (str): name of coordinate frame for ra and dec columns (typically 'fk5' or 'icrs')

from_table()

merge_tables()

convert_angles()

calculate_missing_coordinates_column()




# rmtable class methods

update_details()

copy()

write_FITS()

read_FITS()

write_tsv()

read_tsv()

to_numpy()

input_numpy()

to_pandas()

verify_columns()

verify_limits()

verify_standard_strings()

append_to_table()

add_column()

add_missing_columns()

remove_column()




