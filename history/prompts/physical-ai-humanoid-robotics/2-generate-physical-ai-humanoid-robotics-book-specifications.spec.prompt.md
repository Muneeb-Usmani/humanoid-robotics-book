---
id: 2
title: Generate Physical AI & Humanoid Robotics Book Specifications
stage: spec
date: 2025-12-26
surface: agent
model: claude-sonnet-4-5-20250929
feature: physical-ai-humanoid-robotics
branch: master
user: user
command: /sp.specify "Project: Physical AI & Humanoid Robotics — Spec-Driven Book using Docusaurus & GitHub Pages..."
labels: ["spec", "book-design"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - specs/physical-ai-humanoid-robotics/landing-page.md
  - specs/physical-ai-humanoid-robotics/modules.md
  - specs/physical-ai-humanoid-robotics/post-modules.md
  - specs/physical-ai-humanoid-robotics/footer.md
  - specs/physical-ai-humanoid-robotics/constraints-notes.md
tests:

---

## Prompt

```text
Project: Physical AI & Humanoid Robotics — Spec-Driven Book using Docusaurus & GitHub Pages

Objective:
Generate detailed specifications for the entire book/course based on the ratified constitution and course details provided. These specs will serve as the blueprint for content generation, landing page design, module structure, and post-module sections. All output must comply with the constitution (accuracy, clarity, reproducibility, academic rigor, word count, APA citations, zero plagiarism, deployable on GitHub Pages).

Details to Include:

1. **Landing Page / Book Overview**
   - Hero section with:
     - Book title
     - Short overview
     - Buttons: "Start Reading", "Explore Modules"
   - Navigation bar with:
     - Anchors to all main sections
     - CTA button: "Enroll Now" → starts reading the book
   - High-level layout guidance for UI (modern, responsive, interactive)

2. **Modules Section**
   - 4 module cards:
     - Module title
     - **Short description:** List all topics contained in that module
     - Button: "Read Module" → links to module content
   - Module order and topics:
     1. ROS 2 — Robotic Nervous System
        - Topics: ROS 2 Nodes, Topics, Services; Python Agents & rclpy; URDF for humanoids
     2. Gazebo & Unity — Digital Twin
        - Topics: Physics simulation, gravity, collisions; Unity rendering; Simulated sensors: LiDAR, Depth Cameras, IMUs
     3. NVIDIA Isaac — AI-Robot Brain
        - Topics: Isaac Sim, Isaac ROS, Hardware-accelerated VSLAM, Nav2 path planning
     4. VLA — Vision-Language-Action
        - Topics: Voice-to-Action with Whisper, Cognitive Planning with LLMs, Capstone: Autonomous Humanoid

3. **Post-Modules Sections**
   - "Why Physical AI Matters" (motivation, transition from digital AI to embodied intelligence)
   - "Learning Outcomes" (clear, structured objectives)
   - "Weekly Breakdown" (timeline style with progress tracking)
   - "Assessments" (ROS 2 projects, Gazebo simulation, Isaac perception pipeline, capstone)
   - "Hardware Requirements" (Sim Rig, Edge Brain, Sensors, Actuators, cloud options, cost considerations)

4. **Footer**
   - GitHub link
   - LinkedIn link
   - Copyright notice

5. **Constraints & Notes**
   - All specs must be precise and implementable in the next stages
   - Include placeholders for any images, diagrams, or code snippets referenced
   - Maintain consistency with the ratified constitution
   - Ensure Docusaurus compatibility (Markdown formatting, frontmatter if needed)
   - Claude is free to autonomously generate an appropriate `/spec/` folder and file structure

Instructions:
- Generate all spec files and sections automatically
- Keep the output high-level enough to guide content generation but detailed enough for the next Plan and Task stages
- Each spec file should include:
  - Section/module title
  - Short description/summary (modules must list all topics contained)
  - Buttons or navigation guidance
  - Any notes on interactive elements or timeline/progress UI
```

## Response snapshot

I have created the following specification files under `specs/physical-ai-humanoid-robotics/`:
- `landing-page.md`: Details for the book's landing page, including hero section, navigation, and layout guidance.
- `modules.md`: Specifications for the book's module section, including card structure, order, and topics for each of the four modules.
- `post-modules.md`: Specifications for sections appearing after the main modules, such as "Why Physical AI Matters," "Learning Outcomes," "Weekly Breakdown," "Assessments," and "Hardware Requirements."
- `footer.md`: Details for the book's footer, including links and copyright information.
- `constraints-notes.md`: Documentation of general constraints, file structure guidance, and notes for implementation, ensuring Docusaurus compatibility and adherence to the constitution.

## Outcome

- ✅ Impact: Detailed specifications for the book/course generated.
- 🧪 Tests: No tests run for this task.
- 📁 Files: Multiple spec files created:
    - specs/physical-ai-humanoid-robotics/landing-page.md
    - specs/physical-ai-humanoid-robotics/modules.md
    - specs/physical-ai-humanoid-robotics/post-modules.md
    - specs/physical-ai-humanoid-robotics/footer.md
    - specs/physical-ai-humanoid-robotics/constraints-notes.md
- 🔁 Next prompts: User needs to proceed with planning/implementation based on these specifications.
- 🧠 Reflection: Successfully translated user requirements into structured Docusaurus-compatible spec files, ensuring alignment with the project constitution.

## Evaluation notes (flywheel)

- Failure modes observed: Bash script for PHR creation failed, but agent-native fallback was successful.
- Graders run and results (PASS/FAIL): null
- Prompt variant (if applicable): null
- Next experiment (smallest change to try): Improve PHR ID allocation mechanism.
