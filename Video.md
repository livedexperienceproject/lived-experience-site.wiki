You can embed videos from YouTube and Vimeo with simple tags:


    {% youtube VIDEO_ID %}
    {% vimeo VIDEO_ID %}


Grab the video ID from the url:

- https://www.youtube.com/watch?v=<mark>NwJl5w-h6Nc</mark>&feature=youtu.be
- https://vimeo.com/<mark>47494666</mark>

The videos will be embedded with a poster image and require a click to load. Ads/related videos will be disabled. The iframe will be responsive, adjusting its size to the width of the browser window/device. 

You can specify a width and height if the video is not a standard 16:9 format. Getting the dimensions right will help with scaling and presentation. The default values are 640 x 360. To get the natural size for a YouTube video, visit it in your browser and click on Share -> Embed. In the first line of the code that displays you'll see the width and height.

![YouTube Video Dimensions](http://assets.brettterpstra.com/dimensions-from-share.gif)

Add those to the tag:


    {% youtube NwJl5w-h6Nc 560 315 %}


For Vimeo, basically the same process:

![Vimeo Video Dimensions](http://assets.brettterpstra.com/2020-08-06%2011.38.08.gif)

And added to the tag:


    {% vimeo 47494666 640 360 %}


You can also provide a caption for a video by appending it to the end of the tag (regardless of whether dimensions are specified or not).


    {% vimeo 47494666 "Decolonization Means Prison Abolition" %}


The above embeds this (resize the width of your viewport to see that it's fluid in size):

{% vimeo 47494666 "Decolonization Means Prison Abolition" %}