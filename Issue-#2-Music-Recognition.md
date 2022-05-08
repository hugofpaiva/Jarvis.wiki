# Add Music Recognition to Jarvis

## The Issue

The issue can be found at [link](https://github.com/sukeesh/Jarvis/issues/945). This issue comes to solve a gap in the `Jarvis` project, it being the fact that `Jarvis` wasn't able to recognise songs. Therefore, with this issue we try to add this new functionality to the project, in which the user's microphone records the song during a brief amount of time and after some processing displays information about it.

## Requirements

1. As a user, I want to use my microphone to recognise music so that I can add it to my playlist.

## Design of the Fix

Since this feature includes a processing flow of sound that could be an entire project itself, we started to search for alternatives already working that could be used to do the music recognition. It was found that the `Shazam` API could be used to do this work and with this, the [Shazamio](https://github.com/dotX12/ShazamIO) package was put into work.

Moreover, packages like the [pyaudio](https://pypi.org/project/PyAudio/) or [speech_recognition](https://pypi.org/project/SpeechRecognition/) were found to be the easiest way to record microphone audio since these were already installed in the project.

Lastly, to build this feature, because of the way the `Jarvis` project is built, it is only needed to add the desired code as a `plugin` to the source code, like the [documentation](https://github.com/sukeesh/Jarvis/blob/master/doc/PLUGINS.md) states. After that, the new plugin is ready to rock and roll.


In an effort to display how the feature works, the following Activity Diagram was created:
![issue-2 vpd](https://user-images.githubusercontent.com/44342122/167301178-68b5bcde-7eef-48e7-ad3f-3305fb58c315.png)


## Source Code Files

The functionality required that the following files were added:
* `jarviscli/plugins/music_recognition.py` that can be found at [link](https://github.com/sukeesh/Jarvis/blob/master/jarviscli/plugins/music_recognition.py).
    * This file adds the new functionality using a plugin methodology.
* `jarviscli/tests/test_music_recognition.py` that can be found at [link](https://github.com/sukeesh/Jarvis/blob/master/jarviscli/tests/test_music_recognition.py).
    * This file contains the tests that help in the maintainability of the project.

## Source Code Fix

The current section explains in more detail how the improvement was made.

The core of this functionality is the [Shazamio](https://github.com/dotX12/ShazamIO) package. This package uses the [Shazam](https://www.shazam.com/home) API to get information about a snippet of a song. Having the package, it was just a matter of how we would get a stream from the user microphone, and that's what we'll explain below.

The first task is to record a 15 second snippet of the song we want to recognise. The code that accomplishes that is shown below.

```python
    def record_microphone(self, jarvis):
        """Record microphone input for 15 seconds"""

        # Although not following PEP 8, using is None because it can be 0
        if self.selected_microphone is None:
            jarvis.say('Microphone not yet selected...', Fore.RED)
            if not self.select_microphone(jarvis):
                return None

        my_mic = sr.Microphone(device_index=self.selected_microphone)

        with my_mic as source:
            self.sound_recorded.flush()

            jarvis.say('-----Now Recording for 15 seconds-----', Fore.BLUE)

            audio_recorded = self.recognizer.record(
                source=source, duration=self.duration)

            wav_file = pydub.AudioSegment.from_file(
                file=BytesIO(audio_recorded.get_wav_data()), format="wav")

            wav_file.export(self.sound_recorded, format="mp3")

            return self.
```

As we can see above, using this method we're able to get a stream of sound retrieved from the selected microphone.

After having the stream, the `Shazamio` package can be used to retrieve the wanted song. Below we show how that workflow works.

```python
    async def get_shazam_info(self, jarvis):
        """
        Get music match from Shazam servers
        If available, draw a pixel art of the cover art
        """

        out = await self.shazam.recognize_song(self.sound_recorded.name)

        if not 'track' in out:
            jarvis.say('No match found', Fore.RED)
        else:
            jarvis.say('Match found:', Fore.GREEN)
            if 'images' in out['track'] and 'coverart' in out['track']['images']:
                try:
                    request = urllib.request.urlopen(
                        out['track']['images']['coverart'])
                    downloaded_image = BytesIO(request.read())
                    pixel_art = climage.convert(downloaded_image, width=50)
                    jarvis.say(pixel_art)
                except urllib.error.URLError:
                    pass
            jarvis.say(f"Song Title: {str(out['track']['title'])}", Fore.GREEN)
            jarvis.say(
                f"Song Artist: {str(out['track']['subtitle'])}", Fore.GREEN)
```

Lastly, if the user wants to listen the last matched music he is able to play the music.

```python
    def play_last_recorded_sound(self, jarvis):
        """Play the last recorded sound"""

        jarvis.say('-----Now playing last recorded sound-----', Fore.BLUE)
        mp3_file = pydub.AudioSegment.from_file(
            self.sound_recorded, format="mp3")
        pydub.playback.play(mp3_file)
```

The code shown above resumes the changes made in order to satisfy the issue.

## Submit the Fix
The pull request referent to the improvement can be checked at [link](https://github.com/sukeesh/Jarvis/pull/947). After some time, the PR was accepted and received positive feedback from the main repository maintainer.