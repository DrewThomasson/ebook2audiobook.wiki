## File used in testing

[short-poe-tell-tale-heart.txt](https://github.com/user-attachments/files/19360995/short-poe-tell-tale-heart.txt)

```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine vits --headless  --output_format mp4
```

221.93s user 104.64s system 587% cpu 55.599 total

### vits Result

https://github.com/user-attachments/assets/62aff1e6-fb2f-4ee5-9081-7bd94fd53457


```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine fairseq --headless  --output_format mp4
```

194.54s user 82.77s system 569% cpu 48.709 total

### fairseq Result 

https://github.com/user-attachments/assets/37b15fc6-5920-4d1b-af27-cbefe054a235



```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine yourtts --headless  --output_format mp4
```

84.85s user 25.78s system 433% cpu 25.532 total

### yourtts  Result

https://github.com/user-attachments/assets/dc58bfba-4064-40db-94c4-ac4fd78726b6


```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine xtts --headless  --output_format mp4
```

2860.29s user 506.66s system 734% cpu 7:38.50 total

### xtts  Result


https://github.com/user-attachments/assets/eeb52222-cc4f-456a-b166-561b0493bd41



```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine yourtts --headless  --output_format mp4 --voice voices/eng/elder/male/CraigGutsy_24000.wav
```

189.53s user 71.35s system 544% cpu 47.883 total

### yourtts voice-cloning Result

https://github.com/user-attachments/assets/a7277f69-d4f5-4aed-a981-ec4ec538cdce



```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine vits --headless  --output_format mp4 --voice voices/eng/elder/male/CraigGutsy_24000.wav
```

486.94s user 217.13s system 446% cpu 2:37.54 total

### vits voice-cloning  Result 


https://github.com/user-attachments/assets/329e2a36-e408-478d-82bd-1fc63c7cb98c




```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine fairseq --headless  --output_format mp4 --voice voices/eng/elder/male/CraigGutsy_24000.wav
```

464.46s user 185.71s system 609% cpu 1:46.71 total

### fairseq voice-cloning  Result


https://github.com/user-attachments/assets/3d659884-ce09-434e-81c4-824265217803




