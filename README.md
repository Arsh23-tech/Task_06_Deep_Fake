# Task 06 – Synthetic Media Generation and Evaluation

## Project Overview

This project investigates the capabilities and limitations of modern generative AI tools for creating synthetic media. Building upon the analytical narrative developed in **Task 05**, the project transforms a data-driven research presentation into AI-generated audio and video while critically evaluating the quality, realism, and detectability of the generated content.

Rather than focusing solely on producing realistic synthetic media, this project emphasizes documenting the complete development process, comparing multiple AI generation tools, evaluating the generated artifacts, and assessing the effectiveness of AI detection methods.

---

# Project Objectives

The primary objectives of this project were to:

* Convert an analytical research narrative into synthetic media.
* Evaluate multiple AI generation tools using the same source script.
* Document the complete generation process.
* Assess the realism and limitations of each generated artifact.
* Examine how effectively AI-generated content can be identified using AI detection tools.
* Produce a fully reproducible project repository.

---

# Source Narrative

The interview script was derived from **Task 05 – Evaluating AI-Assisted Data Analysis**.

The presentation summarizes research involving:

* Google Gemini
* Premier League Player Statistics dataset
* Python-based ground truth validation
* Prompt engineering experiments
* Development of the Game Changer Score
* Independent validation of AI-generated analytical results

The original analytical findings were adapted into a 60–90 second interview suitable for synthetic voice and avatar generation.

---

# AI Generation Tools

## Audio Generation

**Tool**

* ElevenLabs (Free Tier)

Purpose:

Generate a realistic AI narration of the interview script.

---

## Video Generation

**Tool**

* HeyGen (Free Tier)

Purpose:

Generate an AI talking-avatar presentation using the same interview script.

---

# Project Artifacts

## Audio Artifact

* **File:** `media/AI_Generated_Interview_Audio.mp3`

## Video Artifact

Due to export restrictions in the free version of HeyGen, the generated video could not be downloaded. The completed artifact is available through the following share link:

**HeyGen Video:**

https://app.heygen.com/videos/llm-reliability-premier-league-case-study-8b0dda5ad6ce40e487fb6bc77c6aae14

This limitation has been documented as part of the experimental process and is discussed further in `process_log.md` and `evaluation.md`.

---

# Repository Structure

```text
Task_06_Synthetic_Media/

│
├── README.md
├── process_log.md
├── evaluation.md
├── detection_results.md
├── script.md
│
├── media/
│   ├── AI_Generated_Interview_Audio.mp3
│   └── AI_Generated_Interview_Video.mp4 (or HeyGen Share Link)
│
├── screenshots/
│   ├── elevenlabs_generation.png
│   ├── heygen_generation.png
│   └── ai_detector_result.png
```

---

# Experimental Workflow

1. Develop the interview script from Task 05.
2. Generate AI narration using ElevenLabs.
3. Generate an AI talking-avatar presentation using HeyGen.
4. Evaluate the realism and quality of both artifacts.
5. Analyze the generated media using an AI detection tool.
6. Document findings, limitations, and lessons learned.

---

# Key Findings

## ElevenLabs

### Strengths

* Highly natural speech synthesis.
* Professional pacing.
* Minimal setup time.
* Clear pronunciation for most technical terms.

### Limitations

* Mispronounced the author's last name.
* Limited emotional variation.
* Voice customization restricted by the free plan.

---

## HeyGen

### Strengths

* Easy-to-use interface.
* High-quality avatar generation.
* Useful customization prompts.
* Convincing speech synchronization.

### Limitations

* Slightly unnatural head movement.
* Imperfect lip synchronization.
* Watermark applied on the free plan.
* Export/download restricted for free users.
* Longer generation time than audio synthesis.

---

# AI Detection

The generated audio was analyzed using an AI detection tool.

**Result**

* **98% AI-Generated**

The generated video could not be formally analyzed because the free HeyGen plan prevented downloading the final MP4. Visual inspection nevertheless revealed several characteristics commonly associated with synthetic avatars, including rigid head movement and limited facial expressiveness.

---

# Future Improvements

Future work could extend this project in several ways:

* Compare additional AI avatar platforms such as D-ID, Synthesia, or Hedra.
* Evaluate differences between free-tier and premium-generation quality.
* Test multiple AI detection tools to compare detection consistency.
* Explore provenance technologies such as C2PA content credentials.
* Improve avatar realism through higher-quality source images and motion refinement.
* Investigate how prompt engineering influences synthetic media quality in addition to analytical reasoning.

---

# Technologies Used

* Python
* Google Gemini
* ElevenLabs
* HeyGen
* AI Audio Detection Tool
* Git
* GitHub

---

# Author

**Arsh Chandrakar**

M.S. Information Systems

Syracuse University
