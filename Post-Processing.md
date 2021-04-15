# WRF output
Dependencies to read the WRF output files

# Data folder structure
Let us store the data in the following directory structure:
```console
/storage   # (this is the secondary HDD)
├── OUT1   # [possibly several output folders?]
└── OUT
    ├── d01  # 1 folder per domain in WRF
    ├── d02  #
    └── d03  #
        └── year
            └── month
                └── day
                    ├── terrain.png    # These are basemap images
                    ├── ccaa.png       # "provincias"
                    ├── rivers.png     #
                    ├── takeoffs.png   #
                    ├── cities.png     #
                    ├── ...            #
                    ├── HHMM_property[_vec].png   # Hourly forecast for each property
                    └── property.png              # this is the colorbar
```

# Plots
plot basemap [here](https://visibleearth.nasa.gov/images/73934/topography/83042l)
