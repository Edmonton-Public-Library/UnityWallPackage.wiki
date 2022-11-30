## What is the recommended image resolution?
> #### Bottom interactive screens:
> * Minimum resolution for images along the bottom interactive screens is something in the vicinity of 1920x1080 (HD), but the actual aspect ratio can vary – photos don’t need to be the uniformly the same resolution/aspect ratio. You can see examples of what this could look like in both attached photos.
> * If zooming in to see details is important, then the recommended minimum for everything in the exhibit would be approximately 3840x2160 (4K), but again the actual aspect ratio can vary.
> #### Upper screens:
> * Minimum resolution for both A and B is in the 4K zone (3840x2160)
> * Zone B’s aspect ratio is 1.78 (2560x1440)
> * Zone A’s aspect ratio is 1.37 (3200x2340)
> * These are both oddball aspect ratios unlikely to be found in the wild! 
> * Images that don’t match upper those aspect ratios will have letter or pillar boxing. You can see an example of this in the Van Gogh image attached – Starry Night is 4:3 and has some pillar-boxing on the edges.
> * For the least amount of work (no bespoke cropping!), 4k images with common aspect ratios such as 3:2 (1.5:1) or 4:3 (1.33:1) fit with minimal letter/pillar boxing.
> 
> #### General image requirements:
> * Images should be PNGs – no JPEGs or RAW files please!
> * No hard-coded borders or letter/pillar boxing

<br />

## What is the recommended video resolution?
> #### Upper screens: 
> * Minimum resolution for both A and B is in the 4K zone (3840x2160)
> 
> #### Bottom interactive screens: 
> * If the video will be displayed across 3 MultiTactions, then the recommended resolution is 4K. 
> * If the video will only span one MultiTaction, then the recommended resolution is 1080px.

<br />

## What is the recommended resolution for UI Graphics?
>
> The best process we’ve found is to create the assets true to size, and then export them at double the resolution, then scale it down by a half in Unity. It seems counterintuitive, but after testing a lot of sizes this method seems to have the sharpest result.
>
> For example, let’s say you want to create a button that is 10 cm wide by 5 cm tall.
> 1. Convert the measurement to pixels. The screen is 1080px by 1920px and is physically 68.04cm by 120.96cm. <br /><br />Pixel width = Physical width * 1080px /  68.04cm <br />Pixel height = Physical height * 1920px / 120.96cm <br /><br />The relative pixel size of the button will be 158px by 79px. Create the button with these dimensions (using photoshop/illustrator/your favorite graphical editor).
>
> 2. Export the button out of the editor at 2x the size. In this case it will be 316px by 158px.
>
> 3. If you are providing graphics for us to use, then you are finished. Our dev team will continue from here and build out the application!
>
> 4. If you are building the application yourself, then you will want to import the sprite into unity, then scale it to half the size.


<br />

## How many photos do you use for a Gallery exhibit?
> * For a Zone B gallery exhibit, we’d recommend 35-70 photos for the lower touch screens. For the upper planar screen, we recommend 1-10 photos.
> * For a Zone A gallery exhibit, we’d recommend 30-180 photos. For the upper planar screens we recommend 2-20 photos.
