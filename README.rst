.. image:: samples/cover.png
   :alt: ROOK MacroStack for Android
   :width: 100%

ROOK MacroStack
===============

**Macro photography for Android · Version 2.2 · By Dinesh**

A bee's eye and the hairs behind it can sit in different planes of focus.
ROOK MacroStack takes a sequence of photos at different focus distances
and combines sharp regions into one image. Keep the original frames in a
ZIP and try another blend later without disturbing the subject.

**Android 10 or newer · ARM64** | `Privacy policy <https://dineshcreativelabs-hub.github.io/ROOK-MacroStack/>`_

New in 2.2
----------

Open **Settings → Macro Lab** and choose one of eight subject presets. For a still flower, use Precise mode and set the focus range from the front petal to the back.

* **Plan the stack.** Inspect edges at 20×. The depth heatmap shows relative focus during a scan. The adaptive focus rail concentrates shots around detail. Focus Gap Rescue can add up to six positions when the scene stays still.
* **Blend the frames.** Ultra Detail Pro sharpens selected detail. Reflection control softens glare and center-depth isolation keeps the background softer. Dual-exposure HDR needs manual exposure support. Experimental 1.5× super resolution needs small frame offsets and enough memory.
* **Check the result.** Review the estimated stack quality score. For supported stacks, the repair brush can suggest a sharp original. To estimate a size in millimeters, mark a known length in the same plane as the subject.

Handheld and Long Exposure bypass Macro Lab capture settings. Real-camera performance varies by lens and subject.

Capture tips
------------

Select Ultra in Stack studio for still subjects. It turns on Strong focus peaking and uses depth boundaries to guide blending. Try Motion when your subject moves.

Fast mode checks saved files and retries missing focus positions. If capture stays incomplete, check the frame count and try Precise. The camera bar adds timer and grid shortcuts. Virtual ND simulates darkening after capture and cannot restore clipped highlights. Long Exposure averages multiple frames with fixed focus. Try Insect Jewel or reblend a ZIP with different color settings.

Handheld mode
--------------------

Try a still flower in soft light. Handheld mode keeps the lens at your
chosen focus distance while you move the phone through the subject's depth.

1. Tap **Fast** or **Precise** and choose **Handheld**. Set the maximum
   number of photos on the frame ruler. You can skip Start and End.
2. Center the flower, focus on the nearest petal and tap the shutter once.
   Move slowly closer, keeping the flower centered. ROOK takes a photo
   when it detects new sharp detail.
3. Watch the live inset fill in. **Coverage** estimates sharp detail in
   the center of the preview. Check the edges in the finished photo.

After at least three shots, the sweep can finish at 90% estimated coverage.
It also stops at the shot limit or when no new detail appears. For a merged
photo and the original ZIP, enable on-device stacking before capture.

From viewfinder to finished image
---------------------------------

* **Find focus.** Inspect fine detail with the floating magnifier, eye sharpness meter and focus coverage map. Use insect tracking to help follow a moving subject.
* **Control the light.** Adjust exposure compensation, ISO, shutter speed, white balance, Kelvin and tint. Torch brightness depends on camera support.
* **Capture depth.** Mark the nearest and farthest details you want sharp. Adjust the frame count or use adaptive stepping.
* **Choose a blend.** Try Depth Map for a still subject, Pyramid for fine textures or Motion when the subject shifts between frames.
* **Refine the result.** Open a stack in the gallery, zoom in, reblend the ZIP or restore detail from a source frame. Share the finished image.

Inside the app
--------------

These promotional screens show the app interface. The banner and macro
subjects in Controls and Retouch use generated illustrations. They do
not demonstrate camera output.

.. list-table::
   :widths: 33 33 33

   * - .. image:: samples/01-Focus.png
          :alt: Focus stacking overview
     - .. image:: samples/02-Controls.png
          :alt: Camera controls with an illustrative subject
     - .. image:: samples/03-Color.png
          :alt: White balance and color controls
   * - .. image:: samples/04-Stack.png
          :alt: Stack processing
     - .. image:: samples/05-Reblend.png
          :alt: Reblending a saved stack
     - .. image:: samples/06-Retouch.png
          :alt: Retouching with an illustrative subject

Try your first stack
--------------------

Start with a stationary flower in soft light. Support the phone, focus on
the closest petal and mark Start. Focus on the farthest petal you want
sharp and mark End. Try 12 frames with Precise capture and Depth Map.
If a band between petals stays soft, increase the frame count and repeat.
For a resting bee, try a shorter burst with Fast capture and Motion blending.

Licenses and credits
--------------------

This public showcase contains promotional images, license information
and the privacy policy. The Android source is maintained separately.

* **Android app** — `GNU GPL v3 <LICENSE>`_, based on `MacroStack <https://github.com/macrostackapp/macrostack>`_ at revision 188b8b7. Original authors retain their rights.
* **Dinesh's original contributions** — also available under the `MIT license <LICENSE-MIT>`_. This additional grant excludes upstream code, models and third-party material.
* **Insect detection** — Edgar Remy's `Arthropod Detector <https://huggingface.co/edgaremy/arthropod-detector/tree/8b8dfa2b5904395566232c2308b928f113ee8645>`_ uses `AGPL v3 <https://www.gnu.org/licenses/agpl-3.0.html>`_. See the `model adaptation notes <insect-model.txt>`_.
* **Inference runtime** — Microsoft `ONNX Runtime <https://github.com/microsoft/onnxruntime>`_, MIT.

The software licenses above describe the app and its components. They do
not grant rights to the ROOK branding or promotional images.
