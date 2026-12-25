<a href="https://portfolioshreeyansh.netlify.app/"><img src="assets/station.svg" width="100%" alt="Shreeyansh Janu, Churu, Rajasthan. Mobile apps, backends and applied AI. Open my Flutter portfolio."></a>

<p align="center">
  <a href="https://portfolioshreeyansh.netlify.app/"><strong>Explore my portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/shreeyanshjanu/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="#packet-puzzle"><strong>Play the packet puzzle</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Shreeyanshjanu?tab=repositories"><strong>All repositories</strong></a>
</p>

<!-- EDIT ME: Replace these examples, then move only the links you want into the paragraph above.
  <a href="mailto:you@example.com">Email</a>
  <a href="https://example.com/resume.pdf">Resume</a>
  <a href="https://leetcode.com/u/YOUR_HANDLE/">LeetCode</a>
-->

**How much can a phone do without the cloud?** I built an Android app that hosts Python servers and another that lets two people talk over Wi-Fi with no internet. When a project does need a backend, I like building both sides, from the camera screen to the model that reads the photo.

## Selected projects

<p align="center">
  <a href="https://github.com/Shreeyanshjanu/Phone_To_Any_Server"><img src="assets/server.svg" width="399" alt="Phone to Any Server: run Python APIs and websites on Android with Kotlin and FastAPI."></a>
  <a href="https://github.com/Shreeyanshjanu/offline-multilingual-transceiver"><img src="assets/radio.svg" width="399" alt="iTantra: offline voice communication over local Wi-Fi with Flutter and Kotlin."></a>
</p>
<p align="center">
  <a href="https://github.com/Shreeyanshjanu/waste-detection-yolov6-fastapi-flutter"><img src="assets/detect.svg" width="399" alt="Smart Waste Detection: classify waste from photos and earn recycling points with YOLO, ONNX and FastAPI."></a>
  <a href="https://github.com/Shreeyanshjanu/agentic_ai_pdf_rag"><img src="assets/tutor.svg" width="399" alt="Adaptive AI Tutor: study notes with page citations and quizzes using Python, LangGraph and Qdrant."></a>
</p>

<p align="center">
  <a href="https://shreeyanshjanu.github.io/Phone_To_Any_Server/">See the Android app</a> &nbsp; · &nbsp;
  <a href="https://github.com/Shreeyanshjanu/Phone_To_Any_Server/releases/latest">Latest release</a> &nbsp; · &nbsp;
  <a href="https://waste-detection-api-d41g.onrender.com/docs">Explore the waste detection API</a>
</p>

<details>
<summary><strong>Take a code tour: four files worth opening</strong></summary>

- [hosting.py](https://github.com/Shreeyanshjanu/Phone_To_Any_Server/blob/1b50153d109dfc3cb26c521d9a1cea9479179d05/engine/src/hosting.py): How does a Python server start inside an Android app?
- [OfflineSttSession.kt](https://github.com/Shreeyanshjanu/offline-multilingual-transceiver/blob/main/android/app/src/main/kotlin/com/sih/voicebridge/pipeline/OfflineSttSession.kt): How does the phone turn speech into words locally?
- [detector.py](https://github.com/Shreeyanshjanu/waste-detection-yolov6-fastapi-flutter/blob/main/backend/services/detector.py): What happens to an image before and after the model runs?
- [rag_graph.py](https://github.com/Shreeyanshjanu/agentic_ai_pdf_rag/blob/main/tutor/rag_graph.py): How does the tutor find the right page in a set of notes?

</details>

## Packet puzzle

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

---

If you’re building something that needs to work offline, [tell me what you’re trying to run on the device](https://www.linkedin.com/in/shreeyanshjanu/). I’d love to compare notes.
