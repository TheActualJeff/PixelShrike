<p align="center"><img src="pixelshrike.png" width="104" alt="A dancer releasing a blue shrike"></p>
<h1 align="center">PixelShrike</h1>
<p align="center"><strong>Image editor and batch converter for Windows</strong><br><strong>Free for any use, including personal and commercial work.</strong><br>Edit. Refine. Convert. Crop a photo, adjust the colors or turn a folder of renders into a numbered WebP gallery.</p>
<p align="center"><a href="Download.md"><strong>Download for Windows x64</strong></a> · <a href="#first-steps">First steps</a> · <a href="#supported-formats">Formats</a> · <a href="#credits">Credits</a></p>

[Download Setup](https://github.com/TheActualJeff/PixelShrike/releases/download/v1.21.0/PixelShrike-Setup-v1.21.0.exe) · [Download portable](https://github.com/TheActualJeff/PixelShrike/releases/download/v1.21.0/PixelShrike-v1.21.0.exe) · [SHA-256 checksums](https://github.com/TheActualJeff/PixelShrike/releases/download/v1.21.0/SHA256SUMS.txt)

![PixelShrike showing a panoramic city skyline in the light theme](editor.png)

## From a folder of renders to a web gallery

**Choose the framing.** Turn a wide scene into a square thumbnail. The small preview above the canvas shows exactly which part of the original you’re keeping.

**Choose what travels with the image.** For supported files, **Remove ComfyUI Metadata** lets you strip embedded prompts and workflows while keeping other supported metadata. Leave **Remove Metadata** unchecked to use this selective option.

**Convert new arrivals.** Point **Watch Folder** at your render folder. PixelShrike saves converted copies in a `Converted` subfolder. Preview zoom and crop positions don’t carry over to new images.

## First steps

1. Drop images or a folder into the editor. Choose an image from **Loaded Images**.
2. Turn on **Mouse Cropping** and drag across the area you want to keep. Right-drag to pan. Press **Enter** to apply the selection or **Esc** to cancel.
3. Choose the output format and use **Save As** to save a copy. Pick a different filename to keep your original intact.

![The crop handles frame part of the skyline, with the dimensions centered in the selection](crop.png)

Hover over an applied crop to reveal its handles. Drag a handle outward to bring more of the original image back into view. The thumbnail above the canvas shows where the crop sits.

## Make it yours

Open **Adjustments** to lift shadows, reduce highlights or warm the white balance. Use **Compare** to see the original beside your edits.

![Original and cropped city scene side by side with the adjustments panel open](adjustments.png)

With PixelKestrel installed, the arrow beside **Show in PixelKestrel** chooses the original, an edited preview or a side-by-side comparison. Click the main button to open your choice.

## Export a batch

Choose **WebP** as the output format, then open **Batch Names → Loaded Images**. To reproduce the example below, set **Base name** to **Shared name**, enter `Gallery`, and add the suffix `_web`. Number every file with `-####` starting at `1`.

![Six proposed WebP filenames in Batch Names](batch.png)

The first copy will be `Gallery_web-0001.webp`. Use **Remove Selected** to skip files or **Restore Removed** to bring them back. Check the preview, click **Apply**, then use **Export All** to choose a destination.

**Standalone Rename** changes filenames on disk without converting the files. Review the proposed changes before confirming. Undo Last Rename is available during the same session.

[Installation and upgrade tips](Download.md)

## Supported formats

Export PNG, JPEG, WebP, BMP, TIFF, GIF, ICO and JPEG XL. PixelShrike also opens Photoshop PSD, GIMP XCF and supported camera RAW images. RAW decoding depends on installed Windows codecs. Complex layers may render differently from their original editor.

## Credits

**Designed by Jeff. Built with Lyra.**

*PixelShrike was developed with AI assistance using OpenAI’s ChatGPT and Codex.*

PixelShrike uses the [Microsoft .NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48), [JPEG XL](https://github.com/libjxl/libjxl), [WebP](https://github.com/webmproject/libwebp), [SharpYUV](https://github.com/webmproject/libwebp/tree/main/sharpyuv) and other libraries. See the [third-party notices](THIRD-PARTY-NOTICES.txt) for the full credits and license texts.

PixelShrike is a free download. The application source is private.
