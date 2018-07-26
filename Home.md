# CyberCarpentry Project - Team 2
# HydroPARS
#### We will PARSe it for you!
- **P**ing Hou
- **A**nastasia Golius
- **R**odolfo Aguirre
- **S**ayali Kedari

***

**Start: Day 6 (2018-07-23)**

## Summary of the paper:

*Sadler, J. (2018). Data-driven street flood severity modeling in Norfolk, Virginia USA 2010-2016, HydroShare, http://www.hydroshare.org/resource/9db60cf6c8394a0fa24777c8b9363a9b*

- The method is demonstrated using data from Norfolk, Virginia USA from **September 2010 to October 2016.** They used two models **Poisson regression** and **Random Forest** models. The main goal is to predict flooding. 

- The objective of this study is to use data-driven modeling to predict flooding severity for a given storm in an urban coastal setting. Crowd-sourced flood reports recorded during flood events are used for model training and are considered a proxy variable for flood severity.

- **"Poisson regression"** is a generalized linear model and was selected because it is commonly used to model rare events and a flood report, while increasing in occurrence, can still be considered a rare event. 
- **"Random Forest"** was selected due to its wide use as a machine learning algorithm in hydrology applications. It performed better than the "Poisson regression".

- The models are evaluated and compared using primarily the root mean squared error (RMSE) and mean absolute error (MAE) between the predicted number of street flood reports and the actual number of street flood reports.

- The environmental condition input data for the model consisted of rainfall, water table level, wind, and tide level observations (METADATA). All of the raw data together consisted of more than 15 million observations and were aggregated to match the time scale of the flood reports.

- The R programming language (version 3.3.3) was used to partition the datasets, train the two models, and apply the models to the unseen, evaluation dataset.

- The built-in "stats" package in R was used for the Poisson regression model. The training of the Random Forest consisted of training each of the individual regression trees making up the Random Forest. The "RandomForest" package (version 4.6.12) was used for the Random Forest model.

***

## Main Procedure:

1) Reproduce the data following the workflow given in the slides by Bakinam.
![](https://i.imgur.com/iyzSPY6.png)

    NOTE: In the workflow diagram, squares is data and ovals are scripts

2) Based on the names used on the workflow diagram (check the "issues" section for more information on the files before running them):
    - Download the data "Raw street flood report data from Norfolk,VA 2010-2016" from the GitHUB repository. 
    - Also, download the data "Hamton Roads Enfironmental Time Series Data" from Hydroshare repository. 
    - Also, download the scripts "Script for processing street flood reports" and "Script for aggregating Nortfolk, VA environmental data to daily time scale" from the Hydroshare repository
    - You will run both scripts using python. It is highly suggested to keep all the files in the same directory. 
    - Run the script files using "python filename", where filename is the name of your data file
    - Both files will create two new files.
    - After this, download the script "script for combining street flood severity model input, output" from the Hydroshare repository and run it. 
    - This script will create a new file. This new file will be used with R studio. 

3. The input script files and data files needed for reproducibility using Docker can be found on [Github repository (Docker)](https://github.com/Hydrocarpentry/project_pydocker)
4. The input script files and data files needed for reproducibility using Singularity can be found on [Github repository (Singularity)](https://github.com/Hydrocarpentry/project_pydocker)

***

## Issues

### Finding the right files

-- Scripts and data files are found in the following links:
[Hydroshare website](https://www.hydroshare.org/resource/9db60cf6c8394a0fa24777c8b9363a9b/) and [Github repository](https://github.com/uva-hydroinformatics/flood_data).
-- Following script files are needed for building the Docker image:
``
prepare_flood_events_table.py; make_dly_obs_table_standalone.py; by_event_for_model.py; model_flood_counts_rf_ps_cln.r; plot_count_model_results.py; test.sh
``
-- The following input data files are needed to be in a separate directory 'data' for building the Docker image:
``
STORM_data_flooded_streets_2010-2016.csv; hampt_rd_data.sqlite
``
-- The docker image should be run to produce the results.

### Python version 
-- You need Python version 2.7 to run all scripts 
-- To make sure if you have right version of Python on your machine type: 

    -python 
-- To find out if it is 32 or 64 bit type the following within the python environment:

    -import platform
    -platform.architecture()    

### Modifying the script for processing street flood reports 
The name of this file is "prepare_flood_events_table.py"
1. The data can be imported from the csv file, so we do not need the database. We can comment the following lines. 
  #from db_scripts.main_db_script import data_dir, db_filename
  #con = sqlite3.connect(db_filename)
  #cds.to_sql(con=con, name="flood_events", if_exists="replace")
2. Change the file name to "STORM_data_flooded_streets_2010-2016.csv", which is the new file name on hydroshare. 
3. We need to install pandas to run this script. To do this do the following: 

       apt-get install -y python-pandas


### Modifying the script for aggregating Norfolk, VA environmental data to daily time scale 

The name of the file is 'make_dly_obs_table_standalone.py'

1. Comment the following line "get_ipython().magic(u'matplotlib inline')"
2. Change the file path to 
db_filepath = "/hampt_rd_data.sqlite"
3. Add following lines
import matplotlib
matplotlib.use('Agg')

### Data-driven model script for flood severity modeling in norfolk, VA

The name of the file is '........'

1. sudo apt-get install r-base
2. Rscript install.r
    a. install.packages('caret')
    b. install.packages('randomForest')


### Dependencies and tool used:

---
***Dockerfile***
---

```
##Name the file as a Dockerfile
##when you build the dockerfile you should use other name
FROM ubuntu:18.04

RUN apt-get update && apt-get install -y python-pandas
###by default it is python 2.7###
RUN apt-get install -y r-base
RUN echo "r <- getOption('repos'); r['CRAN'] <- 'http://cran.us.r-project.org'; options(repos = r);" > ~/.Rprofile
RUN Rscript -e "install.packages('caret')"
RUN Rscript -e "install.packages('randomForest')"

ADD STORM_data_flooded_streets_2010-2016.csv hampt_rd_data.sqlite prepare_flood_events_table.py make_dly_obs_table_standalone.py by_event_for_model.py model_flood_counts_rf_ps_cln.r plot_count_model_results.py test.sh /

####those scripts with data and test.sh contains bash file with input data files#

RUN chmod +x ./test.sh
CMD ["./test.sh"]

## usage 
## docker build -t python_dockerfile .
## !!!!!!ATTENTION dot is important!!!!!! 
## docker run python-dockerfile
## docker run --rm -v ${PWD}:/data -w /data images
```

```
#!/bin/bash
python /prepare_flood_events_table.py 
python /make_dly_obs_table_standalone.py
python /by_event_for_model.py
#Rscript /install.r
Rscript /model_flood_counts_rf_ps_cln.r
python /plot_count_model_results.py out

## This file contains the list with all scripts##
######test.sh#############################
```

# Transform docker to singularity#

```
docker run \
-v /var/run/docker.sock:/var/run/docker.sock \
-v D:\host\path\where\to\output\singularity\image:/output \
--privileged -t --rm \
singularityware/docker2singularity \
ubuntu:14.04
```


the second line ship the docker command from the host to the container
the third line link the host-path with container output
the forth line is the container you actually docker run with. (different from the docker image you want to convert. It is pulled from the dockerhub and can perform the docker->singular convert
the last line is the docker image you'd like to convert. One tip is that it should have enough information to identify itself.
run:
```
docker images
```

and include the name of the image as well as its tag. (such as 14.04 for the example case).


-- link to the large data file
https://www.hydroshare.org/resource//hydroshareuserZone/home/localHydroProxy/9e1b23607ac240588ba50d6b5b9a49b5/data/contents/hampt_rd_data.sqlite


## To do list

- Create Docker 
- Run everything on the workflow using Jupyterhub 
- Translate the R studio code to python code 
- Use Singularity instead of Docker (see for the instruction above)









