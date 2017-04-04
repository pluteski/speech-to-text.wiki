

# command.py

## Prerequisites
This depends on the following output of the following scripts: 
- text2stats.py
- tally_audio.py

## Example usage
$ python compare.py -f /temp/stt/AudioJournals/text2stats

## Findings

These findings were obtained : 2017-04-04  

* Average number of transcript words per minute of audio, IBM : 102.0
* Average number of transcript words per minute of audio, Google) : 9.8
* Processing seconds per minute : about the same
* IBM Transcribed/Processed      7281/7288 (99.9%)
* Google Transcribed/Processed   3521/7343 (48.0%)

It turns out that Google is unable to process many of the audio files because they exceed a size quota. Many other small audio files don't generate a transcript, apparently because the lower quality audio renders Google's API unable to glean any transcript words.

The current Google Cloud SDK version was: 138.0.0.  I have updated the Cloud SDK version and will report back with updated stats if the newer version makes an appreciable difference.


