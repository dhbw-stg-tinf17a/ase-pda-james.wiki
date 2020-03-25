# Text To Speech Synthesis
The Text To Speech API is used like this:
```
const watsonSpeech = require("../services/watsonSpeech")();
...
watsonSpeech.t2s(ctx, "The content that should be spoken");
```

# Speech to Text Recognition
The Speech To Text API is used like this:
```
const watsonSpeech = require("../services/watsonSpeech")();
...
watsonSpeech.s2t(ctx).then((transcription)=>{
    // transcription is the transcription string
}).catch((err)=>{
    ctx.reply("There has been an error with the transcription of your voice message");
    console.error(err);
});
```
This method will fail if you do not check if the message in ctx is a voice message like this:
```
if (ctx.updateSubTypes.includes("voice"))
```