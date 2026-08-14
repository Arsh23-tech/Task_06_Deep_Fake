# Process Log

## Task 06 – Synthetic Media Generation

---

# Project Goal

The objective of this project was to transform the analytical narrative developed during Task 05 into synthetic media using freely available AI tools while documenting every stage of the generation process. The project emphasized experimentation, evaluation, and reproducibility rather than producing a flawless final artifact.

---

# Step 1 – Script Development

### Objective

Develop a concise interview summarizing the findings from Task 05.

### Source

The script was adapted from the Game Changer Score research, prompt engineering experiments, and the evaluation of Google's Gemini model.

### Outcome

A 60–90 second interview script was created to serve as the foundation for all generated media.

### Time Required

Approximately 5–10 minutes.

---

# Step 2 – Audio Generation

## Tool

* ElevenLabs
* Free Tier

### Voice

Roger

### Voice Style

Laid-back, casual, and resonant.

### Configuration

* Default settings
* Default speed
* Default stability

### Purpose

Generate a professional AI narration of the interview script.

### Results

The generated narration sounded natural and conversational. The pacing closely resembled a human explanation and required minimal editing.

### Issues Encountered

The AI consistently mispronounced the author's last name. To improve clarity, the surname was removed from the final narration.

### Time Required

Less than five minutes.

---

# Step 3 – Video Generation

## Tool

* HeyGen
* Free Tier

### Avatar

Custom avatar created from the author's photograph.

### Voice

Sebastian

### Language

English (US)

### Background

Wall

### Purpose

Generate a talking-avatar version of the interview using the finalized script.

### Results

HeyGen successfully generated a synthetic interview with synchronized speech and facial animation. The interface also provided customization prompts that allowed greater control over the video's appearance.

### Issues Encountered

* Lip synchronization occasionally appeared unnatural.
* Head movement remained relatively rigid.
* Facial positioning was not adjusted well for the generated scene.
* The free plan added a watermark.
* Downloading the final MP4 was not permitted; only a shareable link was available.
* Video generation required noticeably more processing time than audio generation.

### Time Required

Approximately ten minutes.

---

# Step 4 – AI Detection

### Artifact Evaluated

AI-generated audio.

### Result

The detector classified the generated narration as **98% AI-generated**.

### Observation

Although the narration sounded highly natural to human listeners, the detector identified strong characteristics associated with synthetic speech, demonstrating that current AI-generated audio can remain detectable despite its realism.

---

# Overall Reflection

This project demonstrated that high-quality synthetic media can be produced using freely available AI tools with relatively little effort. ElevenLabs produced realistic speech quickly and with minimal configuration, while HeyGen successfully generated a convincing talking-avatar presentation. However, free-tier licensing imposed practical limitations, including watermarks, restricted downloads, and limited customization.

From a research perspective, the project reinforced the importance of evaluating AI-generated media beyond visual appearance alone. While both artifacts effectively communicated the intended narrative, observable imperfections and AI detection results highlighted that current synthetic media still exhibits identifiable characteristics. Careful documentation of both successful outcomes and limitations provided a balanced evaluation of the capabilities of contemporary generative AI systems.
