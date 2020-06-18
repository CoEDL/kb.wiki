

QR codes can be used as labels containing information about the thing they are attached to, or as a way of sharing a link to some content. They can be scanned by QR code apps to access the content or open the link, removing the need to type link URLs. Some cameras in phones and tablets have built-in code scanners, making it a convenient way to open a link.

For language resources, a QR code can be a useful way of sharing a link to a language website, or an audio or video recording that is hosted on a website. 


The main types of QR codes are:

1. Plain
2. Dynamic
3. Design

## Plain codes

Here's an example of a plain code. Scanning this image will open a webpage. This particular code will open www.gambay.com.au which is a map of Aboriginal and Torres Strait Islander languages.

![qr](assets/qr-codes/code.png)

All QR codes should conform to a standard, so they can be read by the broadest spectrum of scanners. You don't need to know all the detail in the following image showing the code structure, it's enough to know that some parts of the code are used for things like identifying that the image is a QR code, to align it, as well as the data.

![qr](assets/qr-codes/structure.png)

The data 'blocks' have a high amount of redundancy, so a code can be partially obscured and still scan. This feature is used by some designers to change the style of the code while still getting it to scan. Up to 30% of the data blacks can be missing or obstructed and the code still scan. Note that if 30% of the design is changed, then the scanner will need to see the code perfectly to be able to read it. In practise, scanning is often done in poor lighting conditions etc, so it's better to not change the image too much so that the scanner has a better chance of reading.

## Design codes

The tooth image below is an example of a design code. Notice that within the custom shape, a plain code is hiding.  See the finder patterns? The plain code is what's doing the work, the rest is simply decoration! This method can be used by designers to change the shape of the code without affecting it's readability, but the pattern outside that inner square is not used in the scan. [More design codes here](https://www.qrlicious.com/index.php/gallery/). Try and spot the actual code within each design. It's worth reading the FAQs at that site too. To make design codes, generate a plain code first, then add the exterior shape in an image editing program like Photoshop or Illustrator.

![design](assets/qr-codes/design.png)

[Here's another provider of design scans.](http://www.visualead.com/) Not free, but interesting to see what they're doing. They seem to have come up with some tech that combines images with codes and pushing the percentage of the code that is legible to the limits. Worth reading their tech info for a very general description of their method. Given the work required in making design codes, I'd be suprised if there were any free providers of this style of code.

## Dynamic codes

Dynamic codes are plain or design codes which redirect the destination url through another server for tracking or advertising purposes. These are useful for their ease of measuring how a scan is being used. However they are risky, as they rely on the ongoing existence of the provider's service for them to work. If the service you use to generate and track a dynamic code goes out of business, the code won't connect to the destination url anymore! If tracking is important, it's better to attach a tracking code to the destination url and use server analytis to measure how particular codes are being accessed. Dynamic codes are also used when you want to change the code over time, or you don't know what the url will be before getting somethine printed, however these conveniences must be balanced with the risk of the code's lifespan being dependant upon the dynamic service remaining in business. 

## How to make a code

1. Record the audio or video at the highest quality you can.

2. Reformat audio as MP3 for broader compatibility (keep higher-quality WAVs for archival and other purposes).

3. Organise some hosting where you will be able to publish the files (look for hosts that you can pre-pay more than ten years' worth of hosting in advance, or consider Amazon or Google cloud storage.

4. Publish each audio file at the final destination and work out the file's URL. You may need support from a tech person to do this eg https://server.com/folder/file.mp3

5. Make a **plain text** file and write a list with each file's full URL.

6. Verify each url by copying from the text file, pasting into a browser location field and browsing to it. Check that the file plays at that url.

7. Once a URL has been verified, open the [QR code site](http://goqr.me/#t=url) and paste it into the qr code generator field.

8. Click the Download button to build the qr code image. There are options for colour, file type and size. If you know what the final print size will be set that. Otherwise, make a big one and Download it as a PNG (vector) image which can scale without going fuzzy.

   

Something to keep in mind is that the shorter the url that is encoded, the better chance it has of scanning correctly.

Plain codes are best for long term integrity of the scan. They don't have to be black 'n' white, they can be coloured as long as they are reasonably high contrast with the background. 

----

### Some online generator services

The [GoQR online generator](http://goqr.me/#t=url) used in the steps above is good. Plain, highly readable codes along with information about how they treat the data.

[QR snip](http://qr.snipp.com)

[Unitag](https://www.unitag.io/qrcode) has a range of customisations if you want to make it more rounded instead of blocky. Make sure you do test prints and scan them with a range of devices though to be sure they validate. 

[QR Factory](https://www.tunabellysoftware.com/qrfactory) is an offline generator for OSX. Not free though.

Also, I haven't used it, but apparently Adobe Indesign has a code generator these days.

[Here's an old, but good article about codes.](http://mashable.com/2011/04/18/qr-code-design-tips/#2pB3uJCbvOqF)

