The first example shows how to perform basic read/write operations and catalog exploration/manipulation (using the example catalog available in the Github repository):

```
import numpy as np
import rmtable as RMT


#Reading in an RMTable from FITS:
catalog=RMT.read_FITS('VanEck2011_table.fits')
print(catalog)

#Get the list of columns present in table:
print(catalog.columns)

#Get number of RMs (2 methods):
print(catalog.size)
print(len(catalog))

#Access column(s):
print(catalog['rm'])
print(catalog['l','b','rm','rm_err'])

#Access row(s):
print(catalog[0:10])

#Extracting a subset of the catalog:
selection=np.logical_and(catalog['l'] > 90,catalog['l'] < 270)
#This is an array of booleans, that can be used to extract a portion of the catalog.
print(catalog[selection])
#Multiple selections are combined using numpy's logical_and function.


#If you prefer numpy arrays or pandas dataframes, convert to those:
print(catalog.to_numpy())
print(catalog.to_pandas())


#Saving a sub-catalog:
subcatalog=catalog[selection]
subcatalog.write_FITS('subcatalog.fits',overwrite=True)

```

The second example demonstrates how a machine-readable table of an existing RM catalog can be converted to an RMTable (the machine readable table is also available in the Github repository.):

```
import numpy as np
import rmtable as RMT
import astropy.coordinates as ac

#Read in machine-readable table of catalog, into numpy ndarray.
#Note the fixed width columns are set with the 'delimiter' keyword.
cat=np.genfromtxt('VanEck2011.dat',encoding=None,dtype=None,
                  delimiter=[6,6,3,3,5,2,2,3,3,5,4,5,3,5,3,7,5],
                    names=['l','b','rah','ram','ra','dec_sign','decd','decm','dec',
                    		'stokesI','polint','rm','rm_err',
                    		'RMSynth','dRMsynth','NVSSRM','dNVSSRM'])

#Convert sexigessimal coordinates into decimal degrees, using astropy.coordinates:
ra_strings=np.char.add(np.char.add(np.char.add(cat['rah'].astype(str),'h'),
					np.char.add(cat['ram'].astype(str),'m')),
						np.char.add(cat['ra'].astype(str),'s'))
dec_strings=np.char.add(cat['dec_sign'],np.char.add(np.char.add(
				np.char.add(cat['decd'].astype(str),'d'),
				np.char.add(cat['decm'].astype(str),'m')),
				np.char.add(cat['dec'].astype(str),'s')))
coords=ac.SkyCoord(ra_strings,dec_strings,frame='fk5')

#Perform unit conversions where appropriate:
cat['polint']=cat['polint']/1e3 #convert to mJy to Jy
cat['stokesI']=cat['stokesI']/1e3  #convert to mJy to Jy

#Convert numpy array to RMTable object:
table=RMT.RMTable().input_numpy(cat,verbose=True,verify=True)

#Input proper coordinates. 
#This is done after converting the table, because of complications 
# involving integer vs float typing in tables.
table.table['ra']=coords.ra.deg
table.table['dec']=coords.dec.deg

#Enter source-independent values derived from the paper text:
table['catalog']='2011ApJ...728...97V'
table['rm_method']='EVPA-linear fit'
table['ionosphere']='None'
table['flux_type']='Peak'
table['beam_maj']=0.01388888889
table['minfreq']=1365e6
table['maxfreq']=1515e6
table['channelwidth']=3.57e6
table['Nchan']=14
table['noise_chan']=2e-3
table['int_time']=120

#Verify the values conform to the standard (within limits, using standard strings):
table.verify_limits()
table.verify_standard_strings()

#Write to FITS file:
table.write_FITS('VanEck2011_table.fits',overwrite=True)
```
