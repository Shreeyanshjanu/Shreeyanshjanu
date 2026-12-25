
<a href="https://shreeyansh-portfolio-mh7zvp0ap-arthurmorgan5984-3393s-projects.vercel.app/"><img src="assets/station.svg" width="100%" alt="Shreeyansh Janu, Churu, Rajasthan. AI/ML, NLP, Generative AI and RAG. Explore my portfolio."></a>

<p align="center">
  <a href="https://portfolioshreeyansh.netlify.app/"><strong>Explore my portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://drive.google.com/file/d/1l-N7hlRVEFO_8cZUdyKrwRQTbtSigwGf/view?usp=sharing"><strong>Resume</strong></a> &nbsp; · &nbsp;
  <a href="mailto:arthurmorgan5984@gmail.com"><strong>Email</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/shreeyanshjanu/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="https://leetcode.com/u/shreeyanshjanu/"><strong>LeetCode</strong></a> &nbsp; · &nbsp;
  <a href="#model-challenge"><strong>Try the ML challenge</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Shreeyanshjanu?tab=repositories"><strong>All repositories</strong></a>
</p>

I turn ideas into intelligent applications with **Python, AI/ML, NLP, and LLMs**. From building RAG-powered AI tutors and exploring agentic workflows to developing intelligent applications, I enjoy working across the AI stack and building **end-to-end AI solutions**, from experimentation and model development to backend integration and deployment. I'm particularly interested in creating AI systems that are not just functional, but **accurate, adaptable, and genuinely useful.**

## Featured AI/ML projects

<p align="center">
  <a href="https://github.com/Shreeyanshjanu/super-resolution-web-app-using-CNN"><img src="assets/satellite.svg" width="399" alt="Satellite SRM: 4× super-resolution of Sentinel-2 imagery with the pretrained LDSR-S2 latent diffusion model and PyTorch."></a>
  <a href="https://github.com/Shreeyanshjanu/agentic_ai_pdf_rag"><img src="assets/tutor.svg" width="399" alt="Adaptive AI Tutor: ask questions about notes and verify citations using LangGraph and Qdrant."></a>
</p>
<p align="center">
  <a href="https://github.com/Shreeyanshjanu/waste-detection-live-app"><img src="assets/detect.svg" width="399" alt="Smart Waste Detection: run YOLO classification with ONNX Runtime and serve predictions with FastAPI."></a>
  <a href="https://github.com/Shreeyanshjanu/selective-object-editor"><img src="assets/segment.svg" width="399" alt="Selective Object Editor: click an object to segment it with SAM and recolor it with OpenCV."></a>
</p>

<p align="center">
  <a href="https://github.com/Shreeyanshjanu/super-resolution-web-app-using-CNN#validation-and-scientific-limits">Satellite evaluation</a> &nbsp; · &nbsp;
  <a href="https://github.com/Shreeyanshjanu/agentic_ai_pdf_rag#architecture">RAG architecture</a> &nbsp; · &nbsp;
  <a href="https://waste-detection-api-d41g.onrender.com/docs">Waste classifier API</a>
</p>

<details>
<summary><strong>Inside the models: four places to start reading the code</strong></summary>

- **Super-resolution:** [Validate the input tensor](https://github.com/Shreeyanshjanu/super-resolution-web-app-using-CNN/blob/main/inference/predict.py) before inference. The model expects red, green, blue and near-infrared bands with reflectance values between 0 and 1.
- **Document retrieval:** [Follow a question through the graph](https://github.com/Shreeyanshjanu/agentic_ai_pdf_rag/blob/main/tutor/rag_graph.py#L295-L383) as the tutor retrieves passages and ranks them before generating its response.
- **Image classification:** [Trace one photo through the classifier](https://github.com/Shreeyanshjanu/waste-detection-live-app/blob/main/backend/services/detector.py). The service crops a 224 × 224 image, runs YOLO on the CPU and returns the top class and its score.
- **Interactive segmentation:** [See how the editor reuses an image embedding](https://github.com/Shreeyanshjanu/selective-object-editor/blob/main/src/segmenter.py#L102-L160) so a new click can refine the mask without encoding the entire image again.

</details>

## Model challenge

My satellite app turns a 10 m grid into a 2.5 m grid. I compared a pretrained diffusion model against bicubic interpolation, a simple way to estimate new pixels from their neighbors.

<img src="assets/resolution.svg" width="100%" alt="Illustration of the same area on a 4 by 4 input grid and a 16 by 16 estimated grid.">

**Which method scored higher on both PSNR and SSIM in the saved demo?** These metrics compare the output with a reference image. Open a prediction to see the result.

<details>
<summary><strong>A.</strong> The diffusion model</summary>

The model can generate plausible texture, but that texture can differ from the reference. On this example, the diffusion model scored **18.120 dB PSNR** and **0.37530 SSIM**, slightly below the simpler method on both metrics.

</details>

<details>
<summary><strong>B.</strong> Bicubic interpolation</summary>

**Correct for this example.** Here are the [reported results](https://github.com/Shreeyanshjanu/super-resolution-web-app-using-CNN#validation-and-scientific-limits) from one histogram-matched, cross-sensor comparison.

| Method | PSNR (higher is better) | SSIM (higher is better) |
| :--- | ---: | ---: |
| Bicubic | **18.346 dB** | **0.39278** |
| LDSR-S2 | 18.120 dB | 0.37530 |

A finer grid gives the model more pixels to fill. It doesn't give the satellite more observations. I'd test more aligned image pairs before calling either method the winner across scenes.

[Inspect the evaluation code](https://github.com/Shreeyanshjanu/super-resolution-web-app-using-CNN/blob/main/evaluation/metrics.py)

</details>

<details>
<summary><strong>C.</strong> Each method won one metric</summary>

Both metrics favored bicubic on this demo. They measure different properties, though: PSNR reflects pixel error, while SSIM compares local patterns of brightness, contrast and structure.

</details>

<details>
<summary><strong>More projects: offline speech and Android servers</strong></summary>

<p align="center">
  <a href="https://github.com/Shreeyanshjanu/Phone_To_Any_Server"><img src="assets/server.svg" width="399" alt="Phone to Any Server: run Python APIs and websites on Android."></a>
  <a href="https://github.com/Shreeyanshjanu/offline-multilingual-transceiver"><img src="assets/radio.svg" width="399" alt="iTantra: on-device speech recognition and synthesis over local Wi-Fi."></a>
</p>

[Explore the Android app](https://shreeyanshjanu.github.io/Phone_To_Any_Server/) · [Download the latest release](https://github.com/Shreeyanshjanu/Phone_To_Any_Server/releases/latest) · [Read the offline speech code](https://github.com/Shreeyanshjanu/offline-multilingual-transceiver/blob/main/android/app/src/main/kotlin/com/sih/voicebridge/pipeline/OfflineSttSession.kt)

**Bonus: the packet puzzle**

Two phones are on the same hotspot, with no internet. I say “Meet me at the gate” into one phone, and the other reads it aloud. **What does iTantra send over Wi-Fi?** Open a guess to check it.

<img src="assets/packet.svg" width="100%" alt="A voice goes into one phone and comes out of another. What crosses the local TCP connection?">

<details>
<summary><strong>A.</strong> A compressed recording of my voice</summary>

A recording would preserve my voice. In iTantra, the second phone generates a new voice locally. Try another guess.

</details>

<details>
<summary><strong>B.</strong> A text message with a language tag</summary>

**Exactly.** The first phone transcribes the speech. It sends the words and metadata as a line of JSON over TCP, and the second phone reads the words aloud. The trade-off is that you hear the words but lose the speaker’s tone.

See [the Dart encoder](https://github.com/Shreeyanshjanu/offline-multilingual-transceiver/blob/main/lib/app/services/tcp_message_service.dart#L73-L75) and [the Kotlin decoder](https://github.com/Shreeyanshjanu/offline-multilingual-transceiver/blob/main/android/app/src/main/kotlin/com/sih/voicebridge/connection/MessageWireCodec.kt).

</details>

<details>
<summary><strong>C.</strong> A link to an audio file on the first phone</summary>

That could work over a local network, but the receiver would need to fetch the file. Here the first message already contains everything the other phone needs to speak the sentence.

</details>

</details>

---

Working on image restoration or a RAG system? [Let's compare evaluation methods on LinkedIn](https://www.linkedin.com/in/shreeyanshjanu/).
