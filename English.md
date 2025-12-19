## Video Guide

You'll need **a clean recording that has BLACK background & ALL UI hidden (including lanes)** like in the screenshot below:

<img width=60% height="auto" alt="" src="https://github.com/user-attachments/assets/46578e52-a3e6-4248-9e2c-f61486cc6af6" />

Follow the steps below:
1. Go to [Sonolus](https://sonolus.com/) to find your chart.
2. Screen record the video with **BLACK Background**, **`Stage` OFF**, **`Hide UI` ON or ALL** with **`Note Margin` >= 0.08**

> [!NOTE]
> To change the background, go to `Configuration > Background > Select`
> 
> <img width=60% height="auto" alt="" src="https://github.com/user-attachments/assets/a138e3b7-50cd-49e0-8977-c1df60ba9a3e" />

3. Transfer the video file to your computer.
4. **(AviUtl ONLY)** Download the [FFmpeg](https://www.ffmpeg.org/) encoder and use it (`ffmpeg -i source.mp4 output.mp4`)
   - **This step is required because of a funny bug only seen in AviUtl**: If the frame rate of the source video does not match the project, synchronization is delayed.
   - Alternatively, you can use your video editor to do this step.
5. Once done, refer to the usage guide below.

## Usage Guide
0. [Install AviUtl](#requirements)
1. Download the latest version of pjsekai-overlay-APPEND [here](https://github.com/TootieJin/pjsekai-overlay-APPEND/releases/latest/).
   - **(optional)** You can download `extra-assets.zip` for use of non-essential assets.
2. Unzip the file in a directory that **doesn't contain non-ASCII characters nor require administrative permissions** (see https://github.com/TootieJin/pjsekai-overlay-APPEND/issues/5)
3. Follow the steps based on which AviUtl you want to use:

| AviUtl                                                                                                                                                                                                                                                                                                                           	| **AviUtl ExEdit2**                                                                      	|
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|--------------------------------------------------------------------------------------------	|
| 1. **While `aviutl.exe` is open**, open `pjsekai-overlay-APPEND.exe`<br>2. **Restart AviUtl to apply changes.** 	| 1. Open `pjsekai-overlay-APPEND.exe`<br>2. Press `2` to choose the AviUtl ExEdit2 instance 	|

4. In your `pjsekai-overlay-APPEND.exe` command prompt, input the chart ID including the prefix.
   - `chcy-`: Chart Cyanvas
      - `0`: Archive ([cc.sevenc7c.com](https://cc.sevenc7c.com))
      - `1`: Offshoot server ([chart-cyanvas.com](https://chart-cyanvas.com))
      - `Others (URL domain)`: Different Cyanvas instance
   - `ptlv-`: Potato Leaves ([ptlv.sevenc7c.com](https://ptlv.sevenc7c.com))
   - ~~`utsk-`: Untitled Sekai ([us.pim4n-net.com](https://us.pim4n-net.com))~~
   - `UnCh-`: UntitledCharts ([untitledcharts.com](https://untitledcharts.com))
   - `coconut-next-sekai-`: Next SEKAI ([coconut.sonolus.com/next-sekai](https://coconut.sonolus.com/next-sekai))
   - `lalo-`: [laoloser](https://www.youtube.com/@laoloserr)'s server ([sonolus.laoloser.com](https://laoloser.com/sonolus))
   - `sync-`: Local Server ([ScoreSync](https://github.com/Piliman22/ScoreSync))
5. Import specified exo/alias(.object) file by navigating to your `pjsekai-overlay-APPEND\dist\[Chart ID]` directory:

|      	| AviUtl                                                          	                                                                                            | **AviUtl ExEdit2**                                                	|
|------	|--------------------------------------------------------------------------------------------------------------------------------------------------------------	|-------------------------------------------------------------------- |
| 16:9 	| - **EN ver:**<br>`main_en_16-9_1920x1080.exo`<br>`v1-skin_en_16-9_1920x1080.exo`<br>- **JP ver:**<br>`main_jp_16-9_1920x1080.exo`<br>`v1-skin_jp_16-9_1920x1080.exo` 	| `main2_16-9_1920x1080.object`<br>`v1-skin2_16-9_1920x1080.object` 	|
| 4:3  	| - **EN ver:**<br>`main_en_4-3_1440x1080.exo`<br>`v1-skin_en_4-3_1440x1080.exo`<br>- **JP ver:**<br>`main_jp_4-3_1440x1080.exo`<br>`v1-skin_jp_4-3_1440x1080.exo`     	| `main2_4-3_1440x1080.object`<br>`v1-skin2_4-3_1440x1080.object`   	|

6. **Select a video & audio file in the timeline** provided by the exo/alias(.object)

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/c1373304-a32e-4a4d-ad73-c5fdb787369b" />

7. Adjust the video & audio positioning as necessary. **Make sure the video frame matches the slot particle with the lane**

<img width=50% height="auto" alt="image" src="https://github.com/user-attachments/assets/78b91894-57c7-424a-af2d-3ee6f2ff8fb8" />

8. Go to `Root@pjsekai-overlay` and **adjust the `Offset`**

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/433a1e1f-a24b-4518-8526-e73192eaf38a" />

9. Once finished, export your video as mp4
   - **AviUtl:** `File > Export with Plugin > かんたんMP4出力` or `File > Export with Plugin > Adv. x264/x265 Export(GUI) Ex`
   - **AviUtl ExEdit2:** `File > Export > MP4 Exporter (by えすご/Esugo)`

## Common Problems
### Changing system locale
Change your system locale to `Japanese (Japan)`: `Settings > Time & Language > Language > Administrative language settings > "Administrative" tab > Change system locale...`

<img width=40% height=40% alt="image" src="https://github.com/user-attachments/assets/0b5b680a-56cf-4cdb-8bb9-f10a50d7c07a" />

### The animation slowing down when importing
Go to `File > New Project` and set frame rate to 60. The change will be reflected in future imports.

<img width="418" height="178" alt="image" src="https://github.com/user-attachments/assets/6bff30c3-fb67-4169-931f-b3df7c7d65f6" />

### The UI doesn't show anything / PED file unable to be opened
You likely haven't selected a **`data.ped` file.** 
- **AviUtl:** Locate your `data.ped` in the `pjsekai-overlay-APPEND\dist\[Chart ID]` directory & copy the path to the `Root@pjsekai-overlay-en > Setting > PED File Path`. **(Make sure to replace `\ (¥)` with either `\\ (¥¥)` or `/`).**

<img width=50% height="auto" alt="image" src="https://github.com/user-attachments/assets/d34c198d-c819-4eea-a545-27aca04eba9c" />

- **AviUtl ExEdit2:** Go to `Root@pjsekai-overlay-2`, select `PED File`, then select `data.ped` in the `pjsekai-overlay-APPEND\dist\[Chart ID]` directory

<img width="271" height="94" alt="image" src="https://github.com/user-attachments/assets/a08f3a04-4ac1-41d1-a850-7d08250366d4" />

### The intro doesn't load all objects
AviUtl for whatever reason stops loading when importing for the first time. If that is the case, **you may have to import it again.**

### Still have questions or encountering problems?
**[Make a discussion thread.](https://github.com/TootieJin/pjsekai-overlay-APPEND/discussions)**