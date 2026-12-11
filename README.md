# AI Video Studio Workflow

An AI short-video creation workflow by **Pai Jiang**, built to take a virtual
creator from an idea to a publishable vertical video in one pipeline.

The project combines structured planning, character-consistency controls,
storyboard-driven generation, and a realistic phone-camera finishing pass.
It is currently used to produce short-form vertical videos for a virtual
college-student creator persona on Douyin.

## Why I built it

AI video tools are good at generating a single clip, but a repeatable creator
workflow needs more than a prompt:

- the same character must stay recognisable across clips;
- scenes must be simple enough to generate reliably;
- actions need a second-by-second beat plan, not a vague description;
- finished clips should look like real front-camera footage, not polished
  studio renders.

This workflow treats those as engineering constraints and checks them at
every stage.

## Pipeline

### 1. Planning

- Persona and story bible: character background, tone, recurring formats.
- Character and visual locks: face, hairstyle, build, and styling rules that
  reference images must preserve, while outfit, background, and lighting stay
  free to change per scene.
- Topic selection from current platform trends and calendar moments, filtered
  for scenes that AI can generate realistically.

### 2. Storyboarding

- An infinite-canvas storyboard with typed, colour-coded nodes for planning,
  character sheets, materials, shots, and finished clips.
- Canvas import from JSON and self-contained HTML exports, preserving node
  types, positions, content, and labelled edges without executing embedded
  scripts.
- Per-project and per-scene material libraries: uploaded images and videos can
  be marked as generation references, character sheets, or keyframes.

### 3. Generation

- Six-part structured prompts covering subject, action beats, camera,
  lighting, quality constraints, and negative constraints.
- Strict first-frame / reference-image locking for character consistency.
- Aspect-ratio locking (9:16 vertical, 16:9 horizontal) and 10-second
  segment planning with frame checks between segments.

### 4. Realistic finishing

Generated clips go through a "de-AI" finishing pass that imitates an ordinary
phone front camera:

- handheld jitter and small focus breathing;
- downscale-and-upscale softness instead of uniform sharpness;
- sensor grain and colour noise in the shadows;
- slow exposure and white-balance drift;
- slight chromatic aberration and platform-style compression;
- a low room-tone audio bed instead of digital silence.

Prompts deliberately ask for flat, uneven everyday lighting. In testing,
cinematic rim light was the single biggest source of the "AI look"; ordinary
ceiling light with mild overexposure read as far more believable.

## What I want to build with Grok

- Use Grok's real-time X data to spot short-video trends earlier and turn
  them into storyboard-ready concepts.
- Use Grok Build and the Grok API to automate parts of the pipeline:
  trend screening, prompt drafting, and frame-by-frame quality checks.
- Test new Grok models on character consistency and realistic
  front-camera generation, and share structured feedback with the team.

## Status

Working prototype, in active daily use for content planning and generation.
This repository documents the workflow and design decisions; the studio
application itself is developed privately.

---

# AI 视频工作室工作流（中文简介）

这是 Pai Jiang 的 AI 短视频创作工作流，把虚拟创作者从选题到可发布的
竖屏成片串成一条流水线：策划与人物设定、角色一致性锁定、无限画布分镜
（含 JSON / HTML 画布导入）、结构化提示词生成，以及模拟真实手机前置
摄像头的去 AI 味后期处理。目前用于抖音虚拟人账号的日常内容生产。
