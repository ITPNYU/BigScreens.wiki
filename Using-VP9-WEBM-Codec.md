1. Install the VP9 Plug-in for Adobe Media Encoder | [Download here](https://www.fnordware.com/WebM/)
1. Restart Adobe Media Encoder
1. Export from After Effects to Media Encoder as per usual (The codec should also show up for Premiere).
1. Select WEBM from the Format dropdown instead of HEVC
1. Click on the preset to customize the settings
   * In Codec Settings: Take the quality slider up to 100
   * Change Bit Depth to 12-bit
   * Check Maximum Render Quality at the bottom
1 If you're still seeing banding, you can also try adding "-lossless 1" in the custom args box. However this will make your render take much longer.

Your render will probably take longer than you are used to.

See [Screenshot of Settings](https://drive.google.com/file/d/1WnL2nHL6EUdzPdzUi32XEcNYmqUT8Yga/view?usp=sharing) | [Comparison between h.265 and v9](https://drive.google.com/file/d/11dMqqekwpxcEd-JR7jBbus294rjzFCs8/view?usp=sharing).
