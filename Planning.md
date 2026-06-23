INPUT:
1. a date and time to find the closest satellite image from https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED#colab-python to base the image on
2) a threshold that determines how faraway in time the drone image is allowed to be when searching. for example if the threshold is 30 minutes the drone image exif data has to be either 30 min before the sat image was taken or after, but it could also be 12 hour difference so this will be specified with a flag

SCRIPT OUTLINE:
It will use the Tator API token to query drone data. It will pull the exif data date and time, use the threshold input value to search for only drone images that fall within that time range. Once it has a list of those drone images relevant by date and time, it will look at the EXIF data to find the geolocation. It will then label with a small pin/dot and letter, where on the map those specific drone images were taken and spread them out. 

OUTPUT: 
All the drone images will be displayed to the right of the satellite image with the same letter on it as is on the correlated location pin on the sat image.