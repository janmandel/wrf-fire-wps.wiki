Created like this:

mkdir wrf-fire-wps 

cd wrf-fire-wps 

git clone --bare github:/openwfm/wrf-fire.git .git

git config --bool core.bare false

git reset --hard

git filter-branch --subdirectory-filter WPS --tag-name-filter cat -- --all

