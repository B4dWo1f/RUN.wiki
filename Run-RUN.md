The Folder structure
```console
/path/to/Install/folder
 ├── [...stuff...]
 ├── Domains
 ├── WRF
 │   ├── [...stuff...]
 │   └── run
 ├── WPS
 ├── dataGFS
 └── RASP
```

Our wrapper for the WRF model comprises several steps:
1. Edit input. Time and domain to calculate
2. Download GFS data
3. Run WRF
   1. geogrid
   2. ungrib
   3. metgrid
   4. real
   5. wrf
4. Post-Processing

## Edit input. Time and domain to calculate
(To be fixed!) At this point we need to edit two files: `$FOLDER/RASP/config.ini` and `$FOLDER/RASP/run_rasp.sh`
### config.ini
There is a lot of ~~shit~~ obsolete garbage in this file, which I'll clean up eventually. For now we need to pay attention only to these varaibles:
```python
FOLDER: /home/aeolus/METEO
start_date = dd/mm/YYYY-HH:MM   # Local time
end_date = dd/mm/YYYY-HH:MM     # Local time
domain_folder = ${FOLDER}/Domains/Spain1km
domains = 1,2   # list of domains to calculate, maybe ignored for now?  set it, just in case
GFS_data_folder = ${FOLDER}/dataGFS
```
* It is important that the folders do not end in `/` (maybe I've fixed this already?)

### run_rasp.sh
```console
DOMAIN=${FOLDER}/Domains/my-region
```
* Here it is important that the folder does not end in `/`

## Download GFS data
There are (at least) 3 ways to access the GFS data
- FTP
- HTTP
- HTTP restricted to a subregion

In every case the folder structure in the NOAA server is the same:
```
{BASE}/pub/data/nccf/com/gfs/prod/gfs.YYYYmmdd/HH/atmos/gfs.tHHz.pgrb2b.0p25.fTTT
```
Where YYYYmmdd is the date of the calculation we want to access. HH is the hour of said calculation and TTT are the number of hours since the GFS calculation until the forecast we want to calculate.

**Example**: Imagine that, on april the 12th 2021 at 13:00UTC, we want to make a forecast for april 13th 2021 at 9:00UTC.
In this case, the last GFS data would have been calculated at 12:00UTC, so the folder in the server should be:
```
/pub/data/nccf/com/gfs/prod/gfs.20210412/12/atmos/
```
and the corresponding data file: `gfs.t12z.pbgrib2.f021` since there are 21 hours since the time of the GFS calculation (12/04/2021-12:00) and the forecast (13/4/2021-09:00) hay 21 horas.
> Actually there are some delays so probably these times are not accurate, but it showcases the idea.

## WRF Run
Black box dark magic

## Post-Processing
For now everything is messy and chaotic, I hope in the next "days" I'll go cleaning up the codes, expanding and fixing the codes.
At this poing `post_process.py` will read the data from a `wrfout` file, and generates a number of images corresponding to each of the properties we study.
```console
myuser@mycomputer:~$ python post_process.py wrfout_dXX_YYYY-MM-DD_HH:MM:SS
```