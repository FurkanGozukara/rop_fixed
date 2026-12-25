<!-- SECOURSES:START -->
<div align="center">

# Roop on Google Colab: Free Face Swap Notebook That Still Works

**Roop face swap fixed for current Google Colab GPUs, with Python 3.13 and CUDA 13 support, used by the free 1-click deepfake notebook of SECourses.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=OI1LEN-SgLM"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **SECourses keeps this copy for its Patreon members.** Our own 1-click installers, apps and updates are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [s0md3v/roop](https://github.com/s0md3v/roop)

This is the roop code behind our free Google Colab notebook. You upload one photo and one video, press the run buttons and download the result. Everything runs on a Google GPU, so your own PC does not matter. The original program is [roop by s0md3v](https://github.com/s0md3v/roop).

**[Open the 1-Click DeepFake notebook](https://github.com/FurkanGozukara/Stable-Diffusion/blob/main/ColabNotebooks/1_click_deep_fake_for_free_by_SECourses.ipynb)** and use its Open In Colab button. The notebook downloads this repository by itself.

## What you get

- Works on the Colab runtime of November 2026: Python 3.13, CUDA 13 and ONNX Runtime 1.30, tested on the free T4 GPU
- Uses the GPU again, after a Colab update had moved the face swap to the CPU without a message
- Fix for random CUDA crashes in the middle of a video, at the same speed of about 3.2 frames per second on a T4
- Live progress for downloads, frames and video encoding
- Optional face enhancement for a sharper result

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=OI1LEN-SgLM"><img src="https://img.youtube.com/vi/OI1LEN-SgLM/maxresdefault.jpg" width="100%" alt="Face Swap a Whole Video From One Photo, No Training: roop Deepfake on Your PC or Colab (2023)"></a><br><a href="https://www.youtube.com/watch?v=OI1LEN-SgLM"><b>Face Swap a Whole Video From One Photo, No Training: roop Deepfake on Your PC or Colab (2023)</b></a><br><a href="https://furkangozukara.com/videos/mind-blowing-deepfake-tutorial-turn-anyone-into-your-favorite-movie/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [Roop Deepfake Tutorial: Turn Anyone Into a Movie Star on PC & Colab](https://furkangozukara.com/apps/roop-deepfake-tutorial-turn-anyone-into-a-movie-star-on-pc-colab/): Roop deepfake tutorial: make deepfake videos from a single source image on PC or a free Google Colab, then enhance faces with CodeFormer for better quality.
- [How to Install FaceFusion on Windows, RunPod and Massed Compute (1-Click)](https://furkangozukara.com/guides/facefusion-install-windows-cloud/): FaceFusion install on Windows, RunPod and Massed Compute with 1-click installers, plus requirements, CUDA and cuDNN checks, cloud setup and common error fixes.
- [AI Face Swap App Tutorials: Photos, Videos and Real Time](https://furkangozukara.com/playlists/ai-face-swap-app-tutorials-photos-videos-and-real-time/): Install and use open source AI face swap apps on your PC or a cloud GPU: swap faces in photos and videos, run real-time face swap.
- [Face Swap, Deepfake and Talking Avatar Apps](https://furkangozukara.com/topics/face-swap/): FaceFusion, VisoMaster, Rope, Roop Unleashed, Deep Live Cam, LivePortrait, FantasyTalking and other face and portrait apps with 1-click installers.

## 🧩 Related SECourses apps and posts

- **[FaceFusion 3.5 1-Click Installers: DeepFake App for Windows & Cloud](https://www.patreon.com/posts/103765029)**: FaceFusion 3.5.2 deepfake and face swap app with 1-click installers that now use uv, so installs run up to 100x faster on RunPod and faster on Windows. ([guide](https://furkangozukara.com/apps/facefusion-3-5-1-click-installers-deepfake-app-for-windows-cloud/))
- **[VisoMaster Fusion 1-Click Installer: 0-Shot Face Swap & Deep Fake App](https://www.patreon.com/posts/121570322)**: VisoMaster Fusion is a state of the art face swap studio for images, video, webcam and VR180 footage, now with DeepFaceLab DFM model support and TensorRT. ([guide](https://furkangozukara.com/apps/visomaster-fusion-1-click-installer-0-shot-face-swap-deep-fake-app/))
- **[Roop Unleashed 1-Click Installers: Easy Face Swap for Windows & Cloud](https://www.patreon.com/posts/119081500)**: Roop Unleashed is one of the best face swap and deep fake apps; these installers run it on Windows, RunPod and Massed Compute with RTX 5000 series support. ([guide](https://furkangozukara.com/apps/roop-unleashed-1-click-installers-easy-face-swap-for-windows-cloud/))
- **[Deep Live Cam 1-Click Windows Installer: Live Webcam Face Swap](https://www.patreon.com/posts/125826778)**: Deep Live Cam, the viral real-time webcam face swap app, installs with 1 click on Windows; v3 moved to Torch 2.8, CUDA 12.9 and uv for a faster setup. ([guide](https://furkangozukara.com/apps/deep-live-cam-1-click-windows-installer-live-webcam-face-swap/))

## ❓ Questions and answers

**How can I face swap a video for free on Google Colab?**

Open the [notebook](https://github.com/FurkanGozukara/Stable-Diffusion/blob/main/ColabNotebooks/1_click_deep_fake_for_free_by_SECourses.ipynb), choose a GPU runtime, run the setup cell, upload a face photo and a video, then run one of the two processing cells.

**Which Colab GPU do I need?**

The free T4 is enough. The notebook also runs on the L4, A100, H100 and RTX PRO 6000 of the paid Colab plans.

**How do I get a sharper face?**

Run the second processing cell. It adds the GFPGAN face enhancer, which takes longer but looks better.

**What should I use on my own PC?**

[FaceFusion](https://www.patreon.com/posts/103765029) or [VisoMaster Fusion](https://www.patreon.com/posts/121570322). Both are newer, give better results and have 1-click installers.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

<!-- SECOURSES:END -->

## This project has been discontinued

Yes, you can still use this software. It just won't recieve any updates now.

> The reason behind shutting the project down is that a developer with write access to the code published a [problematic video](https://github.com/s0md3v/roop/commit/cf7ba1caf932e8c9f39d972100f74022e7372c27) to the documentation of the project. This happened while I was taking a break from the project in July-Aug 2023. It went unnoticed for 2 weeks until someone reached out to me to talk about this project. It was a complete breach of trust for me and I decided that I do not have the interest or time to oversee the development of a software with such ethical issues.
> I thank all the amazing people who contributed to this project and made what it is in it's final form.

# Roop

> Take a video and replace the face in it with a face of your choice. You only need one image of the desired face. No dataset, no training.

[![Build Status](https://img.shields.io/github/actions/workflow/status/s0md3v/roop/ci.yml.svg?branch=main)](https://github.com/s0md3v/roop/actions?query=workflow:ci)

## Installation

Be aware, the installation needs technical skills and is not for beginners. Please do not open platform and installation related issues on GitHub. We have a very helpful [Discord](https://discord.com/invite/Y9p4ZQ2sB9) community that will guide you to install roop.

[Basic](https://github.com/s0md3v/roop/wiki/1.-Installation) - It is more likely to work on your computer, but will be quite slow

[Acceleration](https://github.com/s0md3v/roop/wiki/2.-Acceleration) - Unleash the full potential of your CPU and GPU


## Usage

Start the program with arguments:

```
python run.py [options]

-h, --help                                                                 show this help message and exit
-s SOURCE_PATH, --source SOURCE_PATH                                       select an source image
-t TARGET_PATH, --target TARGET_PATH                                       select an target image or video
-o OUTPUT_PATH, --output OUTPUT_PATH                                       select output file or directory
--frame-processor FRAME_PROCESSOR [FRAME_PROCESSOR ...]                    frame processors (choices: face_swapper, face_enhancer, ...)
--keep-fps                                                                 keep target fps
--keep-frames                                                              keep temporary frames
--skip-audio                                                               skip target audio
--many-faces                                                               process every face
--reference-face-position REFERENCE_FACE_POSITION                          position of the reference face
--reference-frame-number REFERENCE_FRAME_NUMBER                            number of the reference frame
--similar-face-distance SIMILAR_FACE_DISTANCE                              face distance used for recognition
--temp-frame-format {jpg,png}                                              image format used for frame extraction
--temp-frame-quality [0-100]                                               image quality used for frame extraction
--output-video-encoder {libx264,libx265,libvpx-vp9,h264_nvenc,hevc_nvenc}  encoder used for the output video
--output-video-quality [0-100]                                             quality used for the output video
--max-memory MAX_MEMORY                                                    maximum amount of RAM in GB
--execution-provider {cpu} [{cpu} ...]                                     available execution provider (choices: cpu, ...)
--execution-threads EXECUTION_THREADS                                      number of execution threads
-v, --version                                                              show program's version number and exit
```


### Headless

Using the `-s/--source`, `-t/--target` and `-o/--output` argument will run the program in headless mode.


## Disclaimer

This software is designed to contribute positively to the AI-generated media industry, assisting artists with tasks like character animation and models for clothing.

We are aware of the potential ethical issues and have implemented measures to prevent the software from being used for inappropriate content, such as nudity.

Users are expected to follow local laws and use the software responsibly. If using real faces, get consent and clearly label deepfakes when sharing. The developers aren't liable for user actions.


## Licenses

Our software uses a lot of third party libraries as well pre-trained models. The users should keep in mind that these third party components have their own license and terms, therefore our license is not being applied.


## Credits

- [deepinsight](https://github.com/deepinsight) for their [insightface](https://github.com/deepinsight/insightface) project which provided a well-made library and models.
- all developers behind the libraries used in this project


## Documentation

Read the [documentation](https://github.com/s0md3v/roop/wiki) for a deep dive.
