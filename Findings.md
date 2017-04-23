## Preliminary 2017-04-04  

The following were obtained over a corpus of 7343 audio files in WAV, MP3, and M4A format mostly collected in noisy environments using mobile recording device.

* IBM Transcribed/Processed      7281/7288 (99.9%)
* Google Transcribed/Processed   3521/7343 (48.0%)
* Average number of transcript words per minute of audio, IBM : 102.0
* Average number of transcript words per minute of audio, Google) : 9.8
* Processing seconds per minute : about the same

It turned out that Google is unable to process many of the audio files because they exceed a [size quota of ~80MB](https://cloud.google.com/speech/limits).

Many other small audio files don't generate a transcript, apparently because the lower quality audio renders Google's API unable to glean any transcript words. 

The Google Cloud SDK version for the results reported above was v.138.0.0.  Since then I have updated the Cloud SDK version to version 143.0.0, and it turns out that the upgraded version did not make an appreciable difference. 


