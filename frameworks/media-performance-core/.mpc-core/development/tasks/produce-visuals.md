# Task: produce-visuals

```yaml
task: produceVisuals()
responsible: Designer (@designer)
execution_modes:
  - interactive
  - yolo

entrada:
  - creative_brief: "Approved creative brief"
    required: true
  - copy_deck: "Approved copy deck (from @copywriter)"
    required: true
  - platform: "Target platform(s)"
    required: true
  - brand_assets: "Logo, fonts, color palette"
    required: false

saida:
  - asset_list: "docs/campaigns/active/{campaign}-assets.md"
  - status: "Visual assets produced and ready for review"

pre_conditions:
  - "Creative brief approved"
  - "Copy deck available"
  - "Platform formats and specs confirmed"

post_conditions:
  - "All formats produced per platform specs"
  - "Assets match creative brief direction"
  - "Correct sizing for each placement"
  - "Copy integrated correctly"
  - "Brand guidelines followed"
```

## Execution Steps

### Step 1: Review Specs Needed
From creative brief, list all required formats:

| # | Platform | Placement | Format | Size | Qty |
|---|----------|-----------|--------|------|-----|
| 1 | Meta | Feed | Image | 1080x1080 | 3 |
| 2 | Meta | Stories | Image | 1080x1920 | 3 |
| 3 | Google | Display | Responsive | Multiple | 1 set |

### Step 2: Design Production

For each creative variation:

1. **Master Layout:** Start with hero format (usually 1080x1080)
   - Visual hierarchy: Hook element → Product/Service → CTA
   - Integrate copy from copy deck
   - Apply brand guidelines (colors, fonts, logo placement)

2. **Adapt to Formats:**
   - Resize for each required placement
   - Adjust layout for aspect ratio (1:1, 9:16, 16:9, 1.91:1)
   - Ensure safe zones respected (Stories: 250px top/bottom)
   - Check text readability at each size

3. **Video Assets (if required):**
   - Storyboard: Hook (0-3s) → Message (3-10s) → CTA (10-15s)
   - Captions/subtitles for sound-off viewing
   - Thumbnail frame selection
   - Multiple duration cuts (6s, 15s, 30s)

### Step 3: Asset Checklist
- [ ] All required sizes produced
- [ ] File formats correct (JPG/PNG for images, MP4 for video)
- [ ] File sizes within platform limits
- [ ] Text overlay < 20% (Meta recommendation)
- [ ] Logo visible but not dominant
- [ ] CTA button area clear (no visual overlap)
- [ ] Safe zones respected for Stories/Reels
- [ ] Captions added for video (sound-off)
- [ ] Brand colors and fonts consistent
- [ ] High resolution (min 2x for retina)

### Step 4: Organize Asset Library
Structure assets by:
```
{campaign}/
├── meta/
│   ├── feed/
│   │   ├── variation-a-1080x1080.jpg
│   │   ├── variation-b-1080x1080.jpg
│   │   └── variation-c-1080x1080.jpg
│   └── stories/
│       ├── variation-a-1080x1920.jpg
│       └── ...
├── google/
│   ├── display/
│   └── youtube/
└── assets.md (manifest with all files and specs)
```

### Step 5: Submit for Review
Notify @creative-director for creative review, then @compliance for brand safety check.
