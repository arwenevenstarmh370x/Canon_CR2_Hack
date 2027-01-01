# How a Fake "Original Camera RAW" Photo Is Built — Step by Step

*Why a Canon `.CR2` file that opens cleanly in Lightroom, carries real camera settings, and matches clouds from a video still does not prove a real photograph was ever taken.*

Most people assume a camera **RAW file** (like Canon's `.CR2`) is tamper-proof. If it lists genuine camera settings, shows matching preview thumbnails, and has no `"Photoshop"` tag anywhere, it feels like open-and-shut proof that light from that scene entered the camera lens.

It isn't. A convincing `.CR2` photo can be built completely backward on a computer—starting from an existing video and public photos online—and then saved through a real Canon camera so the file looks completely authentic on the surface.

![Four-panel visual summary showing Photoshop creation, handoff, custom firmware injection into a Canon camera, and resulting .CR2 file](docs/images/cr2-injection-workflow-overview.jpg)
*The whole trick in four panels: build the image on a computer, pass it onto a memory card, slip it into a real camera running custom software, and let the camera save a normal-looking `.CR2` file.*

---

## Step 1: Start With the Video & Pull Out the Cloud Shapes

The process does not begin on an airplane—it begins with the video you want the fake photo to "match." You take the cloud shapes directly from the video frame and trace their outlines so the finished photo will line up with the footage later.

![Side-by-side illustration showing cloud outlines traced on the source video frame and snipped onto a transparent Photoshop canvas](docs/images/source-video-cloud-snip.jpg)
*Left: bright cloud shapes traced directly on the source video frame. Right: the snipped cloud cutouts lifted onto a transparent canvas, ready to be sculpted and blended in Photoshop.*

---

## Step 2: How the Clouds Blend Seamlessly (Real Textures & Luminosity Blending)

In Photoshop, the snipped cloud shapes are filled with **real photographic cloud textures** (or 3D volumetric cloud renders in tools like Blender) and mixed with surrounding real clouds using **feathered layer masks** (soft edges that fade gradually over dozens of pixels) and **split `Blend If` luminosity sliders** (which keep bright cloud centers solid while letting wispy outer edges melt smoothly into the sky). Because every transition fades smoothly by brightness, the sculpted clouds merge seamlessly with the surrounding clouds and sky.

---

## Step 3: Layer Onto Real Flickr Background Photos & Seal the Image With Layered Noise

Next, real aerial photos of Mount Fuji, blue skies, and horizons are gathered from public collections—like [this public Flickr Mount Fuji set](https://www.flickr.com/photos/hyougushi/6909908039/in/faves-78154589@N06/). The blended cloud layer is placed on top using **luminosity-proportional blending** (`Blend If` / luminosity masks), color-matched to the haze with Curves, and finished with subtle sky light wrap.

To bind every layer into a single photographic texture, multiple layers of **luminosity-proportional camera noise** are stacked over the composite—first matching the grain of each cloud layer to the Flickr background (via neutral 50% gray `Overlay` / `Soft Light` grain layers controlled by luminosity masks and lightly softened to mimic sensor grain), followed by a **final unified full-frame noise pass** across the entire uncompressed image. That final noise layer seals every transition into one continuous grain field before the image goes to the camera.

| Flickr Reference Plate 1 | Flickr Reference Plate 2 |
| :---: | :---: |
| ![Public Flickr aerial photograph of Mount Fuji over an airplane wing](docs/images/flickr-fuji-plate-1.jpg) | ![Wide aerial photograph of Mount Fuji and surrounding cloud deck from an airplane wing](docs/images/flickr-fuji-plate-2.jpg) |

*Public aerial Mount Fuji photos from the [Flickr reference set](https://www.flickr.com/photos/hyougushi/6909908039/in/faves-78154589@N06/).*

---

## Step 4: Save the Fake Through a Real Canon 5D Mark II Running Magic Lantern

Now comes the step that fools casual inspections. On a **Canon EOS 5D Mark II** (across all official firmware versions, including the primary hacked version `1.1.0` through `2.1.2`), free software called [Magic Lantern](Magic-Lantern-5DMII/) can run temporarily straight off a memory card—without permanently changing the camera.

The finished computer images are formatted to match the camera and copied onto the memory card. Each time the shutter button is pressed, the custom software swaps out what the camera just saw with the next staged fake right before the camera saves. Canon's own untouched hardware then packs it into a normal `.CR2` file with real lens settings, timestamps, and preview thumbnails—and zero `"Photoshop"` tag anywhere. One power-on can produce an entire sequence of fake photos, and removing the memory card leaves the camera completely clean.

![Five-step diagram showing Canon 5D Mark II, Magic Lantern, Photoshop composite, memory injection, and .CR2 output](docs/images/cr2-injection-pipeline-diagram.jpg)
*How the camera turns the computer-made composite into a normal-looking Canon `.CR2` file.*

*Peer-reviewed forensic research—including Baracchi et al., [Camera Obscura: Exploiting in-camera processing for image counter forensics](https://doi.org/10.1016/j.fsidi.2021.301213) (*Forensic Science International: Digital Investigation*, 2021)—independently demonstrated using Magic Lantern to swap edited images inside a Canon camera so native camera hardware saves them with genuine-looking metadata and previews. Even without a physical camera, working computer tools like [`CR2Editor.web.app`](https://cr2editor.web.app) can also pack edited Photoshop images directly into valid Canon `.CR2` files.*

---

## Step 5: The Result — A "Real-Looking" `.CR2` That Never Happened

What comes out looks indistinguishable to the naked eye from a genuine photograph shot out of an airplane window—and opens normally in Lightroom, Photoshop, and Canon software—even though light from that scene never passed through the lens.

![Finished fabricated aerial sky, clouds, and mountain .CR2 photo](docs/images/cr2-sample-aerial-clouds.jpg)
*The finished look: realistic clouds, Mount Fuji in the haze, and a structurally valid Canon `.CR2` file—assembled without photographing the scene.*

---

## So How Do Experts Still Catch It?

A crisp counterfeit bill can pass a quick glance, yet still fail a real inspection. Real sunlight hitting a real camera sensor leaves subtle physical fingerprints across the file that computer-made pictures struggle to fake all at once:

* **Hidden sensor edges & raw light data:** The invisible borders of the sensor and the raw brightness patterns do not match real daylight hitting a Canon 5D Mark II sensor (see [*Forensic Authentication of RAW Imagery Using Optical Black and CMOS Sensor Noise Analysis*](https://zenodo.org/records/18460983), Zenodo).
* **Color layers (Red, Green, Blue):** Looking beneath the surface image reveals color-channel behavior that does not match a genuine outdoor capture.
* **Hidden file details:** Underneath the clean surface camera settings, deeper internal details show mismatches that do not occur in an untouched series of real photos.
* **Real-world flight & scene physics:** Comparing Mount Fuji and the surrounding clouds across sequential photos reveals perspective and speed mismatches that contradict a real flight.

> **The Takeaway:** A valid Canon `.CR2` file, clean camera settings, and clouds that match a video only prove the file was built and packaged carefully—**never** that the photograph is real.

---

## Explore the Full Evidence & Source Files

* [*Forensic Authentication of RAW Imagery Using Optical Black and CMOS Sensor Noise Analysis* (Zenodo, DOI: `10.5281/zenodo.18460983`)](https://zenodo.org/records/18460983)
* [Peer-Reviewed Precedent: *Camera Obscura* (Baracchi et al., 2021, *Forensic Science International: Digital Investigation*)](https://doi.org/10.1016/j.fsidi.2021.301213)
* [MediaTruth Repository Archive (Zenodo DOI: `10.5281/zenodo.25782893`)](https://doi.org/10.5281/zenodo.25782893)
* [Full Technical Report & Evidence Map (`Readme.md`)](Readme.md)
* [Why Sophisticated Fakes Pass Surface Checks (`WHAT_FABRICATORS_GOT_RIGHT.md`)](WHAT_FABRICATORS_GOT_RIGHT.md)
* [Archived Magic Lantern Source Code (1,911 files)](Magic-Lantern-5DMII/)
* [Archived Sample `.CR2` Files & Verification Hashes](Fake_CR2/)
* [Independent Review & Feedback Standard (`OBJECTIVE_FEEDBACK.md`)](OBJECTIVE_FEEDBACK.md)
