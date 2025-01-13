This page is for an operator of the camera board. When booted, the Coral runs a python file with a client socket, which is expecting one or more of these commands.

### STD_CAPTURE|[camera_select]|[request_epoch]|*[resolution]*
- camera_select: 
  - 4 binary bits, with each bit corresponding to a certain camera. 1's indicate to take an image, while 0's indicate to not.
  - eg: `1111` to use all four cameras, `1010` to only use first and third cameras
- request_epoch: 
  - Epoch time in seconds, used for organizing and querying during retreivals
  - eg `1736786368`
- (optional) resolution: 
  - Indicate what resolution the images should be taken in. Default is the minimum `340x240`, however default can be changed before launch
  - __Must be one of the following options__: `320x240`, `640x480`, `1280x720`, `1600x1200`, `1920x1080`, `2048x1536`
- eg:
  - `STD_CAPTURE|1110|1736786368|1280x720`
  - `STD_CAPTURE|1111|1736786412|320x240`

***
### RETRIEVE|[key]|[value]|*[additional key-value pairs]*
- key:
  - Any of the following search terms:
    - `request_epoch`:
       - Find the image group that was requested closest to the time provided in `request_epoch`
       - eg: Our command logs show that we sent a request for an image at 1736786368, so we can query for that using `request_epoch|1736786368`
    - `capture_epoch`: 
       - Find the nearest image group that was *captured* closest to the time provided in `capture_epoch`
       - eg: Our orbit indicates we were over California at 1736797132, so we can query for that using `capture_epoch|1736797132`
    - `image_id`:
       - Find the image group based off the incrementing count of images
       - eg: Find the 5th group of images taken using image_id|5`
    - `look_before_epoch`: 
       - Not a direct search term, but you can disable/enable this with `0` [default] and `1`, respectively.
       - look_before_epoch indicates if the query should look both before and after the given epoch when searching based on `capture_epoch` and `request_epoch`. By default, this is off and querying will only look after the given epoch.
    - `*has_earth`:
       - `0` for false, `1` for true. If image analysis is run, this filters for images that contain the Earth
    - `*has_land`:
       - `0` for false, `1` for true. If image analysis is run, this filters for images that contain a land mass
    - `*has_ocean`:
       - `0` for false, `1` for true. If image analysis is run, this filters for images that contain an ocean
    - \* = not yet implemented
  - Usage:
    - Usage can have any number of filters 
    - eg: `RETRIEVE|image_id|10`
    - eg: `RETRIEVE|capture_epoch|1736797132`