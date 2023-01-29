A rambling list of observations of the behavior of models that can be found on CivitAI and huggingface.co.

### [Deliberate](https://civitai.com/models/4823/deliberate)*

*[InvokeAI fixed version](https://civitai.com/models/5585/deliberate-for-invoke)

Deliberate seems to respond much more heavily to adjectives and genres/time periods than some other models I've used. It seems to struggle a bit with understanding spatial relationships (at least in the manner that is used by default in this repo) and blending artstyles, yet can provide very high quality images with short and simple prompts that other models take more specification to nail. You may get better detail and accuracy by using settings like a word in a list rather than specifying a relation of your subject to the setting, or simply omitting a setting entirely.

Recommendations:

* If you aren't specifying any in your template, 3 adjectives, 2 styles, 4-6 quality phrases
* Remove relation keywords and put the setting separate from the main prompt, such as `[ObjAdjs] [AirVehicles], [VisAdjs] [AirObjSets], [listadj], [liststy], [listqual]`

![006724 af2b9d81 506779601](https://user-images.githubusercontent.com/122599135/215351914-201177cf-b6c1-4413-8b02-61a092338995.png)

`glowing fighter jet, pretty canyon, gothic, dramatic, warm, bokeh, illustration, HQ, professional, studio quality, hyperdetailed, HDR, 8k`

![006707 61818a36 2006052530](https://user-images.githubusercontent.com/122599135/215351974-9063374c-49fc-4a4d-905f-0e41297e1e97.png)

`biomechanical schoolgirl with a dusty crown, cyberpunk, magnificent, cozy, hard edge, acrylic painting, raytracing, highres, studio quality, photojournalism`

### [Roboetic's Mix](https://civitai.com/models/3738)

A personal favorite. This mix is good at blending a wide variety of art styles and visual adjectives without overdoing any one, and is decent at understanding settings. This model doesn't seem picky, so there isn't much to say about it.

Recommendations:

* If you aren't specifying any in your template, the default 4 adjectives, 4 styles, 4 quality phrases works solidly

![005592 08edbf6a 2165616298](https://user-images.githubusercontent.com/122599135/215352231-f17c1100-ab67-4071-8a45-e6fecb8efd2e.png)

`A fascinating artificial landscape, gritty, grim, wonderful, celestial, color page, digital illustration, acrylic painting, grimdark, HQ, HDR, trending on artstation, 8k`

![006607 599a6a8a 1646118802](https://user-images.githubusercontent.com/122599135/215352095-9af59ce2-e317-4d7d-bf0c-644528aec31c.png)

`("lone ranger, mysterious, splatter paint style, vivid colors, glitch art, linocut, thick lines, volumetric lighting, highres","abstract colors").blend(1,0.15)`