## Preliminary 2017-04-04  

The following were obtained over a corpus of 7343 audio files in WAV, MP3, and M4A format. A few hundred were collected using a laptop microphone in a quiet setting but most of them were collected in noisy environments using a mobile audio recorder.

* IBM Transcribed/Processed      7281/7288 (99.9%)
* Google Transcribed/Processed   3521/7343 (48.0%)
* Average number of transcript words per minute of audio, IBM : 102.0
* Average number of transcript words per minute of audio, Google) : 9.8
* Processing seconds per minute : about the same

It turned out that Google is unable to process many of the audio files because they exceed a [size quota of ~80MB](https://cloud.google.com/speech/limits).

The Google Cloud SDK version for the results reported above was v.138.0.0.  Since then I have updated the Cloud SDK version to version 143.0.0, and it turns out that the upgraded version did not make an appreciable difference. 

Google also failed to glean any transcript words for many other small audio files where IBM was able to glean something, albeit possibly containing many errors. 

IBM Watson has an option to explicitly use its *narrowband* model for low bit rate recordings, which is much more robust at gleaning something usable from noisy recordings. The *broadband* model gives higher accuracy for better quality recordings.  My code tries the *broadband* model first, falling back to the *narrowband* model as necessary.


