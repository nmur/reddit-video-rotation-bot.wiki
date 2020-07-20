To request a post's video to be rotated, comment on the post with a user mention of the bot, followed by a rotational parameter.   
  
For example, to request a video to be rotated clockwise:  
> /u/video-rotator cw  

The bot will download the video, rotate it, upload it, and reply to your comment with a link to the new video once ready.

The supported list of rotational parameters are:

| Parameter        | Rotation Outcome     |
|------------------|----------------------|
| cw               | 90° clockwise        |
| clockwise        | 90° clockwise        |
| right            | 90° clockwise        |
| 270              | 90° clockwise        |
| ccw              | 90° counter-clockwise|
| counterclockwise | 90° counter-clockwise|
| left             | 90° counter-clockwise|
| 90               | 90° counter-clockwise|
| 180              | 180°                 |


***

The currently supported media hosts are:
* v.redd.it
* gfycat.com

Videos in NSFW posts are currently not supported, as a NSFW media host hasn't been implemented yet.

Videos are currently limited to 60 seconds (Gfycat-imposed limited)