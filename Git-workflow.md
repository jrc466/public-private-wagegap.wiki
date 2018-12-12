# **1. Introduction**
This page serves to remind the project's collaborators of the structure and parameters used in the workflow of Public-Private Wage Gap.  

# **2. At SDS**
The relevant folders to the project hosted at the Synthetic Data Server are:
* Home directory: `/rdcprojects/br/jrc466-papers/public-private-wage-gap/`
* Subfolders: `~/sample` , `~/programs` , `~/metadata` , `~/analysis_output` , `~/graphs`

Only subfolders `sample`, `programs` and `graphs` have their histories tracked with git.

# **3. At ECCO**
Folders kept in ECCO are:
* Home directory: `/ssgprojects/project0008/jrc466-papers/`
* ECCO repository: `~/public-private-wagegap`
* SDS mirror: `~/public-private-wagegap-SDS`

# 4. Git steps 
1. From SDS home directory and its subfolders changes are committed
2. Lars pulls SDS home directory to SDS mirror at ECCO with file sync.ch - reproduced below   
3. At ECCO repository, Vítor pulls SDS mirror to ECCO repository `git pull sds master`
4. At ECCO repository, Vítor pushes changes to GitHub `git push origin master`


***
sync.ch

`#!/bin/bash 

ECCOLOC=./public-private-wagegap-SDS/ 

SDSXSRV=sdsx.vrdc.cornell.edu 

SDSXLOC=/rdcprojects/br/jrc466-papers/public-private-wagegap/ 

OPTS="--delete-excluded" 


cat << EOF
  This will sync data between
     - this server, at $ECCOLOC
     - $SDSXSRV, at $SDSXLOC

  this script can only be run by Lars.

EOF

if [[ $(id -un) != lv39 ]] 

then

   echo "You are not Lars"

   exit 2

fi

if [[ -z $1 ]]

then

cat << EOF

   Use 'from' or 'to' to specify sync direction relative to $SDSXSRV

EOF

exit 2

fi

case $1 in 

   to|TO)

   echo "Only one-way sync"

   ;;

   from|FROM)

   rsync -auvz $OPTS --exclude='*log' --exclude='*.RData' --exclude='*.sas7bdat*' --exclude='*.dta' --exclude='*.csv' 

--delete $SDSXSRV:$SDSXLOC $ECCOLOC

   ;;

esac`