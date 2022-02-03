## Module functions
The top level functions are described here (in approximate order of importance). Each can be invoked as `rmtable.<function>`.

**read_FITS(filename)**  
Creates a new rmtable object by reading in data from a FITS file.  
Note that this function does not verify that the data is in the RMTable format -- it will attempt to read any FITS table.

**read_tsv(filename)**  
Creates a new rmtable object by reading in data from a TSV (tab-separated values) file.  
Note that this function does not verify that the data is in the RMTable format -- it will attempt to read any TSV table.

**input_numpy(array,verbose=False,verify=True,keep_cols=[],coordinate_system='icrs')**  
Creates a new rmtable from a Numpy ndarray (Numpy's version of a table).  
Requires that array has named columns matching standard column names. Will automatically fill in missing columns with default values. Non-standard columns listed in keep_cols will be kept, otherwise they will be discarded.  
verbose (Boolean): report missing columns  
verify (Boolean): check if values conform to standard.  
keep_cols (list): List of extra columns to keep.  
coordinate_system (str): name of coordinate frame for ra and dec columns (typically 'fk5' or 'icrs'). If the equatorial coordinates are not in 'icrs', they will be converted to 'icrs' when building the RMTable.  

**from_table(table)**  
Converts an Astropy table (as input, with the correct columns) into an RMTable. Useful when sub-selection of a larger RMTable has returned an astropy table. Returns an RMTable. Note that this routine does not verify that the supplied table fits all the criteria for an RMTable (i.e., the correct columns).

**merge_tables(table1,table2,join_type='exact')**  
Merges two RMTables into a single new RMTable, which is returned. The join_type parameter dictates how extra columns (beyond the standard) are handled: 'exact' requires that both tables have exactly the same columns, 'inner' will keep only columns common to both inputs, 'outer' will keep all columns from both and fill the missing entries with blanks.

**convert_angles(angles)**  
Converts angles (either a single value or any array-like compatible with numpy) in degrees to follow the RMTable convention ([0,180) degrees). Returns array of modified angles. Useful when you have angles in the (-90,90] convention.


**calculate_missing_coordinates_column(long,lat,to_galactic)**  
Converts a supplied set of coordinates (equatorial/ICRS or Galactic), and supplies the corresponding set. The to_galactic keyword (boolean) specifies if the conversion should be from ICRS to Galactic (True) or from Galactic to ICRS (False). This is used internally by `from_numpy()` to add a missing set of coordinates if necessary.

## RMTable class data attributes:
Each RMTable has the following attribute variables defined (in approximate order of relevance to the user):

table: An Astropy table containing all of the data in the RMTable. Astropy Table methods can be accessed for an RMTable by invoking RMTable.table.<method>.  
columns: a list of the column names present in the table.  
dtype: a list of the data types for each column present in the table.  
colcount: integer giving the number of columns present in the table.  
size: integer giving the number of rows present in the table.  
standard_columns: list of the names of the default columns in the RMTable standard.  
standard_dtypes: list of the data types of the default columns in the RMTable standard.  
standard_limits: list of the value limits (lower and upper bounds, as a 2-element list per column) for each default column in the RMTable standard (string columns have only an empty string).  
standard_blanks: list of default values for missing data, for the default columns in the RMTable standard.  
standard_rm_method, standard_pol_bias, standard_telescope, standard_classification, standard_flux_type, standard_complexity_test: lists of string values for each corresponding column that are considered standard values.  


## RMTable class methods
The following methods are defined for RMTable objects:

**update_details(self)**  
Updates the properties of the object (size, column list, etc) from the current state of the table attribute. This method is called automatically in operations that modify the table, such as adding or removing columns, merging tables, etc.

**copy(self)**  
Creates a new copy of the RMTable and returns it.

**write_FITS(self,filename,overwrite=False)**  
Write the RMTable to a FITS file.

**read_FITS(self,filename)**  
Read a FITS table and put the contents into an RMTable (overwrites any current contents of the RMTable object).

**write_tsv(self, filename)**  
Write the RMTable for a tab-separated-variable (ASCII) file.

**read_tsv(self,filename)**  
Read a tab-separated-variable (ASCII) file into an RMTable (overwrites any current contents of the RMTable object).

**to_numpy(self)**  
Converts the RMTable to a numpy ndarray (with named columns).

**input_numpy(self,array,verbose=False,verify=True,keep_cols=[],coordinate_system='icrs')**  
Convert contents of a Numpy ndarray (Numpy's version of a table) into an RMTable (overwrites current RMTable contents).  
Requires that array has named columns matching standard column names. Will automatically fill in missing columns with default values. Non-standard columns listed in keep_cols will be kept, otherwise they will be discarded.  
verbose (Boolean): report missing columns  
verify (Boolean): check if values conform to standard.  
keep_cols (list): List of extra columns to keep.  
coordinate_system (str): name of coordinate frame for ra and dec columns (typically 'fk5' or 'icrs'). If the equatorial coordinates are not in 'icrs', they will be converted to 'icrs' when building the RMTable.  

**to_pandas(self)**  
Converts the RMTable to a pandas dataframe.

**verify_columns(self)**  
Checks that each of the standard columns is present in the table. Prints any extra or missing columns.

**verify_limits(self)**  
Checks that each numerical (non-string) column has values within the standard range.

**verify_standard_strings(self)**  
Checks that all string columns with lists of standardized values contain values within those lists. Note that the standardized values are intended as suggestions and are not exclusive, so this step is not required to generate a valid RMTable.

**append_to_table(self,table2,join_type='exact')**  
Adds another RMTable into this table. The join_type parameter dictates how extra columns (beyond the standard) are handled: 'exact' requires that both tables have exactly the same columns, 'inner' will keep only columns common to both inputs, 'outer' will keep all columns from both and fill the missing entries with blanks.

**add_column(self,data,name)**  
Adds a new column to the RMTable, with the supplied column name and data.  

**add_missing_columns(self)**  
Adds any columns that are part of the RMTable standard that are not present within this table. These columns are filled with the default blank values.

**remove_column(self,name)**  
Removes the named column from the table.



