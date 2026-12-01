## Description:

Generate professional enterprise presentations (PPTX + macOS Keynote MCP) with SAP Digital Finance methodology and a 4:1 ultra-wide stage deck system reverse-engineered from Liu Run 2026 "Evolution of Power" (dual-mode layout, chapter color system, low-density content architecture). Supports four output strategies: editable auto-planned deck (v6.7), faithful pixel-level render (v6.8), faithful render with a transparent positioning overlay (v6.9), and an erase-and-overlay editable deck where editing text truly replaces the visible text on screen (v7.0).

## Publisher:

[wangdongjie](https://clawhub.ai/user/yjkj999999)

### License/Terms of Use:

MIT (Free to use, modify, and redistribute. No attribution required.)

## Use Case:

Enterprise summit and financial-digitalization presenters use this skill to produce ultra-wide stage decks, replicate a reference deck at pixel fidelity, and keep an editable text layer aligned to each slide. Transparent-overlay mode preserves 100% visual fidelity while allowing in-place text editing in PowerPoint.

### Deployment Geography for Use:

Global (PPTX engine cross-platform; Keynote MCP engine requires macOS)

## Known Risks and Mitigations:

Risk: Faithful render (v6.8) produces slides whose text is not editable because it is baked into a background image.
Mitigation: Use v6.9 transparent-overlay mode, which adds an editable text layer at each OCR bbox while keeping the original image visually unchanged (verified mean abs diff <8).

Risk: OCR text in the transparent overlay may contain recognition errors on knockout (cutout) text.
Mitigation: The visible text remains the untouched original image; overlay text is for edit-location only. Use v6.7 correction dictionary for the auto-planned deck.

Risk: In v7.0 erase-and-overlay mode, inpainting complex photo backgrounds to remove original text can leave minor repair artifacts.
Mitigation: Solid-color backgrounds are filled exactly (no artifact); photo backgrounds are inpainted only on detected glyph strokes. Verified: edited text renders in place with original text fully removed.
