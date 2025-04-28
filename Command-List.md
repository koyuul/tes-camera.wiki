This page is for an operator of the camera board. When booted, the Pi (or your host board) runs the main.py file with it is expecting one or more of these commands.
# Commands list (in order of typical use):
### PING
- Replies "PONG" back via UART and WiFi socket.
- Used as the initial handshake (ie: The ESP32 will wait to receive a `PING` command before entering the main loop)
### CONNECT:[camera_select],*[resolution]*
- Should __always__ be the first function ran. Initiates the connection between ESP32 and the cameras. This function is kept as a manual command as to allow operators to disable cameras.
- camera_select: 
  - 3 binary bits, with each bit corresponding to a certain camera. 1's indicate to take an image, while 0's indicate to not.
  - eg: `111` to use all four cameras, `1010` to only use first and third cameras
- (optional) resolution: 
  - Indicate what resolution the images should be taken in. Default is the minimum `340x240`, however default can be changed before launch
  - __Must__ be one of the following options: `320x240`, `640x480`, `1280x720`, `1600x1200`, `1920x1080`, `2048x1536`
- eg:
  - `CONNECT:111`
  - `CONNECT:111,1920x1080`
### CAPTURE:[camera_select],*[resolution]*
- The primary function used. Will capture an image on each camera specified, then send it over WiFi/UART. 
- camera_select: See `CONNECT` for parameter details
- (optional) resolution: See `CONNECT` for parameter details
- eg:
  - `CAPTURE:111,1280x720`
  - `CAPTURE:111,320x240`
### RETRIEVE:[key],[value],*[additional key-value pairs]*
- key:
  - Any of the following search terms:
    - `request_epoch`:
       - Find the image group that was requested closest to the time provided in `request_epoch`
       - eg: Our command logs show that we sent a request for an image at 1736786368, so we can query for that using `request_epoch|1736786368`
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
    - eg: `RETRIEVE:image_id,10`
    - eg: `RETRIEVE:capture_epoch,1736797132`