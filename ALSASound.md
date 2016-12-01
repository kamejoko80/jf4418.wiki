# Record voice from MIC in and play back a .wav file

```
# arecord -D hw:0 -f S16_LE -c 2 -r 44100 test.wav
```

```
# aplay test.wav
``` 
