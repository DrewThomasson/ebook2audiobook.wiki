## File used in testing

[short-poe-tell-tale-heart.txt](https://github.com/user-attachments/files/19360995/short-poe-tell-tale-heart.txt)


<img width="610" alt="image" src="https://github.com/user-attachments/assets/d6c1cc9a-3112-4359-9361-b74b56762f83" />


## Raw Test Results:


<br>

```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine vits --headless  --output_format mp4
```

### vits Result

221.93s user 104.64s system 587% cpu 55.599 total

https://github.com/user-attachments/assets/62aff1e6-fb2f-4ee5-9081-7bd94fd53457


```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine fairseq --headless  --output_format mp4
```


### fairseq Result 

194.54s user 82.77s system 569% cpu 48.709 total

https://github.com/user-attachments/assets/37b15fc6-5920-4d1b-af27-cbefe054a235



```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine yourtts --headless  --output_format mp4
```

### yourtts  Result

84.85s user 25.78s system 433% cpu 25.532 total

https://github.com/user-attachments/assets/dc58bfba-4064-40db-94c4-ac4fd78726b6


```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine xtts --headless  --output_format mp4
```

### xtts  Result

2860.29s user 506.66s system 734% cpu 7:38.50 total

https://github.com/user-attachments/assets/eeb52222-cc4f-456a-b166-561b0493bd41



```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine yourtts --headless  --output_format mp4 --voice voices/eng/elder/male/CraigGutsy_24000.wav
```

### yourtts voice-cloning Result

189.53s user 71.35s system 544% cpu 47.883 total

https://github.com/user-attachments/assets/a7277f69-d4f5-4aed-a981-ec4ec538cdce



```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine vits --headless  --output_format mp4 --voice voices/eng/elder/male/CraigGutsy_24000.wav
```

### vits voice-cloning  Result 

486.94s user 217.13s system 446% cpu 2:37.54 total

https://github.com/user-attachments/assets/329e2a36-e408-478d-82bd-1fc63c7cb98c




```
time python app.py --ebook short-poe-tell-tale-heart.txt --device cpu --tts_engine fairseq --headless  --output_format mp4 --voice voices/eng/elder/male/CraigGutsy_24000.wav
```

### fairseq voice-cloning  Result

464.46s user 185.71s system 609% cpu 1:46.71 total

https://github.com/user-attachments/assets/3d659884-ce09-434e-81c4-824265217803





### raw graph code in react

```react
import React from 'react';
import { BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer } from 'recharts';

const TTSPerformanceChart = () => {
  // Parse the data from the benchmark results
  const data = [
    { name: 'yourTTS', time: 25.53, color: '#4CAF50', description: 'yourTTS (default)' },
    { name: 'yourTTS + voice', time: 47.88, color: '#8BC34A', description: 'yourTTS with voice cloning' },
    { name: 'fairseq', time: 48.71, color: '#2196F3', description: 'fairseq (default)' },
    { name: 'vits', time: 55.60, color: '#FF9800', description: 'vits (default)' },
    { name: 'fairseq + voice', time: 106.71, color: '#03A9F4', description: 'fairseq with voice cloning' },
    { name: 'vits + voice', time: 157.54, color: '#FF5722', description: 'vits with voice cloning' },
    { name: 'xtts', time: 458.50, color: '#9C27B0', description: 'xtts (default)' }
  ].sort((a, b) => a.time - b.time);

  return (
    <div className="flex flex-col items-center w-full p-4 bg-gray-50 rounded-lg shadow">
      <h2 className="text-2xl font-bold mb-4">TTS Engine Performance Comparison</h2>
      <p className="text-gray-600 mb-6">Processing time in seconds for "The Tell-Tale Heart" text (shorter is better)</p>
      
      <div className="w-full h-96">
        <ResponsiveContainer width="100%" height="100%">
          <BarChart
            data={data}
            layout="vertical"
            margin={{ top: 5, right: 30, left: 100, bottom: 5 }}
          >
            <CartesianGrid strokeDasharray="3 3" />
            <XAxis type="number" label={{ value: 'Time (seconds)', position: 'insideBottom', offset: -5 }} />
            <YAxis 
              type="category" 
              dataKey="description" 
              width={100}
              tick={{ fontSize: 12 }}
            />
            <Tooltip 
              formatter={(value) => [`${value.toFixed(2)} seconds`, 'Processing Time']}
              labelFormatter={(value) => `Engine: ${value}`}
            />
            <Legend />
            <Bar 
              dataKey="time" 
              name="Processing Time (seconds)" 
              fill="#8884d8"
              background={{ fill: '#eee' }}
              label={{ position: 'right', formatter: (value) => `${value.toFixed(2)}s` }}
            />
          </BarChart>
        </ResponsiveContainer>
      </div>
      
      <div className="mt-6 text-sm text-gray-600">
        <p>Test file: short-poe-tell-tale-heart.txt | Device: CPU | Output: MP4</p>
      </div>
    </div>
  );
};

export default TTSPerformanceChart;
```

