The Speech Processing API mainly consists of the recorder and edit modules. 

```
Class API.recorder.Recorder(DEFAULT_LIB_PATH, CHANNELS=1, RATE=16000, CHUNK_SIZE=1024, MIN_VOLUME=1600, OUTPUT_DIR='wav', SILENCE=3, TRIALS=None, MULTI=False, DECODE=False, LIB_FILE=None, TRANSCRIBE=False, OUTPUT_SHELL=None)
```
Here we discuss about their definitions and basic usage. 
This basically allows for having a recording interface with multiple implementations.

* DEFAULT_LIB_PATH -> This gives the relative path to the directory where the language models for speech decoding are kept.
* CHANNELS -> Generally should be kept mono...in order to effectively decode.
* RATE -> The sampling rate specified for audio recording and decoding...16kHz is preferred because CMUSphinx uses it.
* CHUNK_SIZE -> The number of frames, the signals are split into. It is like a buffer which can be kept or thrown away.
**Utility** :
```
We use chunks of data instead of a continuous audio...because of processing power. 
In terms of embedded development environments like the BeagleBone, chunking makes stream flow easier and prevents memory leaks.
We can also perform analysis of the individual chunks to determine what to do with it.
```
* MIN_VOLUME -> The minimum threshold volume of the chunk to be recorded...can be set according to the requirements of the user.
* OUTPUT_DIR -> The output directory of the audio files generated.
* SILENCE -> The intervals between successive audio inputs...that can be quite useful in segregating the audio into different files.
* TRIALS -> The number of times audio input is required for a specific task. If set to None, then it will record indefinitely...
until Keyboard Interrupt is pressed. 
* MULTI -> This option is used to determine if the user wants to save the audio in multiple files or not. If set to None, it overrides the previous audio file with a new one.
* DECODE -> Checks whether the user wants to decode the audio file into text or just record it.
* LIB_FILE -> Links to the reference language model...between the options 'commands', 'characters', and 'num' for this project.
* TRANSCRIBE -> Used to specify whether the user will enter the actual transcription of the audio too, for analysis.
Mainly required in the accuracy_checker scripts which in turn help in improving the phonetic dictionary.
* OUTPUT_SHELL -> Specifies the output shell script to be run after decoding the text from the audio. Though an optional parameter, it is mainly used to apply the the decoded text in some other process. For information on usage in the project check out the game_launcher scripts and the game codes.

This implementations were useful in designing the game-structures. This interface can also be used in building a Conversational UI mainly applicable for making Speech-Assistants with the PocketBeagle.