# The Equalizer: project page

Interactive page for the paper *The Equalizer: Introducing Shape-Gain Decomposition in Neural Speech Codecs*, by Samir Sadok\*, Laurent Girin\* and Xavier Alameda-Pineda (\* equal contribution).

Page: https://samsad35.github.io/equalizer-page/
Code of the paper: https://github.com/samsad35/The-Equalizer

## Run it locally

The page is plain HTML, CSS and JavaScript, with nothing to build. It loads its recordings over HTTP, so serve the folder:

```
python -m http.server
```

then open http://localhost:8000.

## Files

- `index.html`: the page
- `data.js`: the values shown in the charts
- `audio/`: three recordings from LibriSpeech test-clean (CC BY 4.0), speakers 4970, 7021 and 8555
