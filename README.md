# Poster Ink Calculator

A single-page web app for screen printing posters. Upload your film positives (one per colour) and it:

1. Measures the ink coverage of each film: the share of black inside the image area. Registration targets and page-number tabs outside the frame are ignored.
2. Works out how much ink the run needs from the image size, number of posters, mesh count and ink type.
3. Looks up the **Screen Print Direct** mixing formula for your colour code and scales it to that batch size, using the same ratio % × batch scaling as [screenprintcms.com](https://screenprintcms.com/). The formulas (1,310 water-based and 1,875 plastisol colours) come from Screen Print Direct's free CMS V11 desktop app and are stored in `formulas.js`. A link also opens their website already set to your batch weight, so you can double-check.

Everything runs in the browser. Images are never uploaded anywhere.

## Put it on GitHub Pages

1. Create a new repository on GitHub, for example `ink-calculator`.
2. Upload `index.html`, `formulas.js`, `pantone.js` and this `README.md` (**Add file → Upload files**), then commit.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`. Save.
4. After a minute the app is live at `https://<your-username>.github.io/ink-calculator/`.

## How to use it

1. Enter the **image width × height** in inches. This is the printed image area, not the paper size. Also enter the number of posters, the test sheets, the ink system and the mesh.
2. Drop in your films. Check the preview: red is what gets counted as ink. If halftones or grey areas look wrong, move the **black threshold** slider. If the detected frame is wrong, untick **Auto-detect** and set the margins yourself.
3. Don't know the code? Type your **hex colour** (e.g. `#C8102E`). The app lists the 5 closest Pantone Coated colours that have a Screen Print Direct formula for your ink system, ranked by ΔE (CIEDE2000, the same method as pantoneconverter.com). Under about 2 is hard to tell apart; above about 5 is a visible difference. Click one to use it.
4. Or type the **Screen Print Direct colour code** for each film (the box suggests codes as you type). The recipe appears with grams and ounces for each pigment, and there's a printable job sheet for every colour.
5. For a custom colour or a code that isn't in the data, paste your own formula into **Override formula**.

Plastisol pigments are listed under the desktop app's names (for example LTC WHITE, LTC LEMON YELLOW). On the website, the same formulas show Rapid Cure names.

## The formula

```
Ink per poster = width × height × coverage × mesh ink volume (Vth) × deposit factor × density
Ink to mix     = (ink per poster × prints + screen/bucket ink) × (1 + safety margin), rounded up
Pigment grams  = SPD ink ratio % × ink to mix
```

Screen Print Direct publishes the mixing scaling (ratio × batch). They don't publish an ink-*usage* formula. The usage part therefore uses the standard ink-yield method based on the mesh's theoretical ink volume. Calibrate it to your shop: weigh the ink before and after a run, then adjust the **Deposit factor**. Raise it if you ran short and lower it if you had too much left over. Settings are saved in your browser.

## Data credits

- `formulas.js`: mixing formulas from Screen Print Direct's free CMS V11 desktop app.
- `pantone.js`: approximate sRGB values for Pantone Solid Coated colours, from the [pantoner](https://www.npmjs.com/package/pantoner) package (MIT licence). These are screen approximations, not Pantone-published data, so check against a physical Pantone guide when the colour matters.
