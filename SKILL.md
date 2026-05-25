---
name: adult-mandarin-vocab-slides
description: Create adult Mandarin vocabulary teaching slide plans or presentation decks from user-provided source materials and specified core vocabulary ranges. Use when a Mandarin or Chinese-as-a-second-language teacher asks for生詞簡報, vocabulary slides, adult Chinese teaching slides, one-vocabulary-per-slide lesson decks, or PPT/PPTX planning with pinyin, Traditional Chinese, English translation, examples, collocations, and realistic illustration prompts.
---

# Adult Mandarin Vocab Slides

## Purpose

Produce adult-friendly Mandarin vocabulary teaching slides from a provided source and a specified core vocabulary range. Preserve the source vocabulary exactly, make one slide per core word, and keep supplemental teaching content clearly labeled.

Default to a **簡報內容規劃** unless the user explicitly asks for an actual PPTX, Google Slides deck, Canva design, or other file output.

## Required Inputs

Before creating slides, identify:

- Source material, vocabulary list, textbook excerpt, spreadsheet, or lesson notes.
- The specified core vocabulary range or list.
- Learner level if provided.
- Desired output format: content plan, PPTX, Google Slides-ready outline, or another format.

If the source or vocabulary range is missing, ask the user for it. If the source is incomplete but usable, proceed and clearly label which content is source-based and which is teaching supplementation.

## Core Rules

- Use only the specified source vocabulary as **核心生詞**.
- Do not add, delete, replace, reorder, or rename core vocabulary unless the user explicitly asks.
- Keep slide order the same as the source vocabulary order.
- Make exactly one vocabulary slide for each core word.
- If extra words are pedagogically useful, label them as `補充詞` or `教學補充`; never mix them with core vocabulary.
- Use Traditional Chinese as the main language and English as the support language.
- For all Chinese text in a designed deck, use 標楷體.
- For pinyin and English text in a designed deck, use Arial.
- Put pinyin directly above the Chinese headword, centered and vertically aligned.
- Never put Chinese, pinyin, or English text inside generated images. All text belongs in the slide text layer.

## Slide Content

Every core vocabulary slide must include:

- 投影片頁碼
- 漢語拼音, placed above the headword
- 核心生詞漢字, placed below the pinyin
- 詞性
- 英文翻譯
- 例句
- 常見搭配
- 真實風格插圖 or image generation description
- 版面設計建議

Use Chinese part-of-speech labels appropriate for Mandarin teaching, such as `名詞`, `動詞`, `形容詞`, `副詞`, `量詞`, `介詞`, `連詞`, or `助詞`.

Example sentences should be natural, practical, adult-appropriate, and close to the learner level implied by the source. Common collocations should include 2 to 4 realistic pairings or short chunks.

## Layout Standard

For each vocabulary slide, use this title stack:

```text
[漢語拼音]
[核心生詞漢字]
```

Design the title area so that:

- The pinyin is the first line and is slightly smaller.
- The Chinese headword is the second line and visually dominant.
- Both lines are centered on the same vertical axis.
- The pinyin is never placed below, beside, or separated from the headword.

Use a clean professional classroom layout:

- Large title stack near the top or upper-left, depending on the slide composition.
- Vocabulary information grouped clearly with labels.
- Example sentence given enough space for projection readability.
- Image area large enough to support comprehension, but not so dominant that it hides the teaching text.
- Stable, adult, practical colors; avoid childish, over-cartooned, or cluttered styling.

## Image Guidance

Use realistic illustration prompts suitable for adult Mandarin learners. Images should show natural, life-based, practical situations that clarify the word meaning.

For every image prompt:

- Specify `realistic illustration`, `high quality`, and `suitable for adult Mandarin learners`.
- Describe the scene clearly and concretely.
- Add: `no text, no Chinese characters, no letters, no signage`.
- Avoid visual puns, abstract symbols, or overly cute/cartoon imagery unless the user asks.

## Output Template

For content planning, use this structure for every slide:

```markdown
### 投影片 {number}

**漢語拼音**：{pinyin}
**核心生詞**：{word}
**詞性**：{part_of_speech}
**英文翻譯**：{english}
**例句**：{sentence}
**常見搭配**：
- {collocation_1}
- {collocation_2}
- {collocation_3}

**圖片生成描述**：{realistic_image_prompt}
**版面設計建議**：{layout_note}
**來源標示**：根據來源資料 / 教學補充
```

If supplemental words are included, place them in a separate clearly labeled area:

```markdown
**補充詞 / 教學補充**：{supplemental_content}
```

## Actual Deck Creation

When the user asks for a real slide deck:

- Use the available presentation toolchain or deck workflow for the requested format.
- Keep all Chinese, pinyin, and English as editable text layers.
- Apply 標楷體 to Chinese text and Arial to pinyin/English.
- Use one slide per core vocabulary item.
- Generate or insert realistic illustrations without embedded text.
- Verify that the pinyin is above the Chinese headword on every slide.
- Verify that text is readable in classroom projection and does not overlap images or other text.

## Quality Checklist

Before finalizing, check:

- Every core vocabulary item comes from the source.
- No new core vocabulary has been invented.
- Slide order follows the source order.
- There is exactly one slide per core word.
- Every slide includes Chinese headword, pinyin, part of speech, English translation, illustration prompt or image, example sentence, and common collocations.
- Pinyin is directly above the Chinese headword and vertically aligned.
- Chinese uses 標楷體 in designed slides.
- Pinyin and English use Arial in designed slides.
- Generated image prompts forbid text in the image.
- Supplemental content is clearly labeled as `補充詞` or `教學補充`.
- The overall tone is clear, professional, practical, and suitable for adult Mandarin learners.
