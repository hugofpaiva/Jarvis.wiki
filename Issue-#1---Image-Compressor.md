# Add Image Compression to Jarvis

## The Issue

The issue can be found at [link](https://github.com/sukeesh/Jarvis/issues/940). When the issue was submitted, `Jarvis` wasn't able to **compress images**. Therefore, with this issue we try to add this new functionality to the project, in which the user submits a image or a folder of images, and is capable to compress them.

## Requirements

1. As a user, I want to compress an image so that I can store it using less space.
2. As a user, I want to compress a folder of images so that they reduce their size and can be stored in a smaller space.

## Design of the Fix

Since this feature includes a compression flow of images that could be an entire project itself, we started to search for alternatives already working that could be used to do the compression. The image python package called [Pillow](https://pillow.readthedocs.io/en/stable/), already used in the project, was found to be a good choice and the group decided to use it.

Because of the way the `Jarvis` project is built, it is only needed to add the desired code as a `plugin` to the source code, like the [documentation](https://github.com/sukeesh/Jarvis/blob/master/doc/PLUGINS.md) states. After that, the new plugin is ready to rock and roll.

In an effort to display how the feature works, the following Activity Diagram was created:
![issue-1 vpd](https://user-images.githubusercontent.com/44342122/167303759-8a8b38b4-2d79-4c7a-80ce-8e497c8f4027.png)


## Source Code Files

To add this new functionality that was lacking in the `Jarvis` project, the following files were added:
* `jarviscli/plugins/imgcompressor.py` that can be found at [link](https://github.com/sukeesh/Jarvis/blob/master/jarviscli/plugins/imgcompressor.py).
    * This file adds the new functionality using a plugin methodology.
* `jarviscli/tests/test_imgcompressor.py` that can be found at [link](https://github.com/sukeesh/Jarvis/blob/master/jarviscli/tests/test_imgcompressor.py).
    * One of the project directives was to test all the code that was submitted to the repository. That's something mandatory in order to submit code, and is something that improves considerably maintainability throughout time.

## Source Code Fix

In this section we will explain in detail how the improvement was accomplished.

Firstly, to allow users to compress images we used an image python package called [Pillow](https://pillow.readthedocs.io/en/stable/). This package provides a submodule by the name of [Image](https://pillow.readthedocs.io/en/stable/reference/Image.html) that provides an API that provides various operations. One of them is to reduce an image size.

The method that is responsible for the image reduction is shown below.

```python
    def img_compress(self, jarvis, img_path, from_folder=False):
        """Save and compress image.
        Save and compress the image to same location as the original
        with the specified quality of compression.
        """

        picture = Image.open(img_path, mode='r')

        picture.save(os.path.join(os.path.dirname(img_path), self.prefix + os.path.basename(img_path)),
                     self.formats.get(os.path.splitext(img_path)[1]),
                     optimize=True,
                     quality=self.quality)

        if not from_folder:
            jarvis.say('Your image was compressed successfully', Fore.GREEN)
```

The method shown above needs to be called both when the user wants to compress a single image or a group of them.

That's why the following methods were added. When the user wants to compress a single file, the following code is responsible for the satisfaction of the request.

```python
    def compress_single_image(self, jarvis):
        """Compress a single image, specifying the full path."""

        while True:
            image_path = jarvis.input(
                'Enter the full path of the image: ')
            if os.path.isfile(image_path) and image_path.endswith(tuple(self.formats)):
                break
            else:
                jarvis.say(
                    'Opps! Looks like you entered an invalid path. Kindly Re-enter', Fore.RED)
        self.img_compress(jarvis, image_path)
```

In the case that the user wants to compress images on a folder. Then, the next two methods will do precisely that.

```python
    def compress_multiple_images(self, jarvis):
        """Compress multiple images on a folder, specifying the full path to the folder."""

        while True:
            folder_path = jarvis.input(
                'Enter the full path of a folder: ')
            if os.path.isdir(folder_path):
                break
            else:
                jarvis.say(
                    'Opps! Looks like you entered an invalid path. Kindly Re-enter', Fore.RED)
        self.folder_images_compress(jarvis, folder_path)

    def folder_images_compress(self, jarvis, folder_path):
        """Compress all images in a folder.
        This function is used to compress all the images
        in a given folder path.
        """

        for image in os.listdir(folder_path):
            if image.endswith(tuple(self.formats)):
                self.img_compress(
                    jarvis, os.path.join(folder_path, image), from_folder=True)

        jarvis.say(
            'Your images in the provided folder were compressed successfully', Fore.GREEN
        )
```

The code shown above resumes the changes made in order to satisfy the issue.

## Submit the Fix
The pull request referent to the fix can be checked at [link](https://github.com/sukeesh/Jarvis/pull/943). After some time, the PR was accepted and received very good feedback from the main repository maintainer.