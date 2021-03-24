In addition to the header image, a post image can be defined in the frontmatter like this:

    image:
        title: path/to/image.jpg

The path should be relative to `/images/`, so an image at `/images/post/image1.jpg` would be `post/image1.jpg`. An image defined in this manner will appear full-width above the headline and makes a good way to add a banner image to the post. This can be combined with `header: no` in the frontmatter to disable the standard banner image with logo. (Alternatively, you can always set a post image as the header image as well, see frontmatter section).

Having an image for the post defined makes display of the post in archive lists prettier. For consistency, if you're not specifying a main image, include `thumbnail: path_to_thumbnail` in the frontmatter, with a path to an image at least 450x450px. The image will be cropped for display, so the exact size and dimensions aren't important. It's prudent to keep the images as small as makes sense, though, for load times.

## Including images within the post

The easiest way to include an image in the post with all appropriate markup is to use the `{% img %}` tag. This takes a series of arguments, the simplest version being:

    {% img path/to/image.jpg %}

Images are expected to be in the `/images/` directory, and can use relative paths to subdirectories from there. E.g. if you have an image in `/images/2020/07/myimage.png`, you can reference it with `{% img 2020/07/myimage.png %}`

You can apply CSS classes to the image by preceding the filename with one or more class names:


    {% img alignleft path/to/image.jpg %}


You can also specify a width and height after the image, which can help with lazy loading and page layout. This should be the natural size of the main (non-2x) image:


    {% img path/to/image.jpg 800 600 %}


Alt text should always be included, and comes after any width or height:


    {% img path/to/image.jpg 800 600 Alt Text for image %}


If you want a title as well (which creates a caption on the image), use two strings in quotes. The first one will become the title, the second the alt tag:


    {% img path/to/image.jpg "This is the title" "image alt text" %}


A full tag would look like this:


    {% img alignleft path/to/image.jpg 800 600 "The image title" "The Alt Text" %}


Use `{% imgd image... %}` to define an image as the default image for the page, affecting social sharing. Otherwise `image:` in frontmatter is default.

## A note on image sizes

Multiple sizes of an image can (and often should) be provided when using the `{% img %}` tag. Preferably, a regular size image and a 2x size would be included, named with the same base: `myimage.png` and `myimage@2x.png`.

The base size for a 1x post banner image should be 970px wide, with an @2x version at 1940px.

Using the same base name, you can also add a size for mobile screens (which will also be used for the Twitter/Facebook thumbnail). To do so, add `_tw`, which in the previous example would give you a filename of `myimage_tw.png`. This image should be a 2:1 ratio at a minimum of 600px x 300px.

You can also specify a Facebook-only image with the suffix `_fb`. All of these suffixed images will be correctly extrapolated from the base img tag if they exist at the time of rendering.

If your main image is already at a 2:1 ratio or easily crops to that without losing content, you can skip the creation of `_tw` and `_fb` images, providing just the 1x and 2x versions.