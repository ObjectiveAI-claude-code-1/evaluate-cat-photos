# evaluate-cat-photos Function

## Overview

`evaluate-cat-photos` is an ObjectiveAI function designed to evaluate and rank cat photographs based on their compositional effectiveness and visual storytelling power. Rather than simply identifying the presence of cats, this function assesses whether photographers have successfully created images where the cat functions as the compelling, intentional subject of the work.

The function operates on the philosophy that great cat photography is a collaboration between photographer and subject—where artistic vision meets feline presence to create images that command attention and convey meaning.

## Input Format

The function accepts an array of cat photo objects. Each photo object should contain:

```json
[
  {
    "url": "string (required)",
    "title": "string (optional)",
    "photographer": "string (optional)"
  },
  ...
]
```

- **url**: The file path or URL to the cat photograph image (required)
- **title**: An optional title, caption, or descriptive label for the photograph
- **photographer**: An optional credit or attribution for the photographer

**Input Constraints:**
- Minimum 2 photos required
- Maximum 100 photos per evaluation
- All photos must be valid cat photographs

## Output Format

The function returns a ranking of the input photographs as an array of scores. Each score represents the probability that the corresponding photograph best exemplifies the evaluated quality across all three evaluation dimensions.

```json
{
  "scores": [0.25, 0.18, 0.32, 0.15, 0.10]
}
```

Higher scores indicate photographs that more effectively demonstrate subject prominence, narrative clarity, and compositional intention.

## Evaluation Dimensions

The function evaluates each photograph across three interconnected qualities:

### 1. Subject Prominence
How effectively does the cat function as the clear, undeniable focal point of the image? 

The function assesses:
- Visual dominance through size, positioning, and framing
- Focus clarity and depth of field that emphasizes the cat
- Lighting choices that illuminate or highlight the cat
- Color contrast that makes the cat stand out from its background
- Overall visual weight and composition that naturally draws the eye to the cat first

Photographs where the cat immediately and unambiguously commands the viewer's attention rank higher.

### 2. Narrative Clarity
What does the photograph convey about the cat's character, mood, and essence?

The function evaluates:
- Whether the image tells something meaningful about the specific cat pictured
- The emotional resonance and psychological insight the composition provides
- How well the cat's relationship to its environment is captured and conveyed
- Whether the image reveals something true about feline nature or this particular cat's personality
- The coherence between the cat's pose, expression, and the photographer's compositional choices

Photographs that communicate a clear story about their subject rank higher than those that feel ambiguous or emotionally neutral.

### 3. Compositional Intention
How evident is the photographer's deliberate artistic vision?

The function assesses:
- Whether framing, positioning, and background selection serve the cat intentionally
- The clarity of photographic decision-making (not accidental or random)
- How elements like negative space, environmental context, and positioning reinforce the narrative
- Whether the photographer's technical choices (focus, exposure, angle) demonstrate purposefulness
- The distinction between intentional composition and incidental framing

Photographs that bear clear marks of deliberate creative choice rank higher than those that appear casual or indifferent to composition.

## Use Cases

### Professional Photography Review
Photographers can use this function to evaluate their cat photography portfolio, identifying which images most successfully achieve their artistic vision and which may benefit from retakes or adjustments.

### Content Curation
Social media managers and content creators can assess which cat photos from a collection will most resonate with audiences by identifying images with strong visual impact and clear narrative.

### Portfolio Selection
When selecting images for exhibitions, publications, or competitions, curators can use this function to identify the strongest cat photographs across large collections.

### Photography Education
Photography instructors can use this function to teach principles of composition, subject prominence, and visual storytelling by analyzing how different images score across the three evaluation dimensions.

### Stock Photography Evaluation
Agencies managing cat photography libraries can assess and rank photos to surface the highest-quality images most likely to sell or be downloaded.

## How It Works

The function employs three specialized evaluation tasks:

1. **Subject Prominence Task**: Asks the LLM to identify which photographs most brilliantly establish the cat as the primary visual focal point.

2. **Narrative Clarity Task**: Requests evaluation of which images most effectively communicate something meaningful about the cat as a subject.

3. **Compositional Intention Task**: Assesses which photographs demonstrate the most skillful photographic decision-making in service of the feline subject.

Each task generates probability scores reflecting how well each photograph exemplifies that particular quality. The function then uses these multi-dimensional assessments to provide a nuanced ranking that balances technical composition with emotional impact and artistic intention.

## Evaluation Philosophy

This function recognizes that the best cat photographs achieve a perfect alignment between:
- **What the photographer intends** (compositional choices and framing decisions)
- **What the subject offers** (the cat's presence, character, and visual interest)
- **What the viewer experiences** (immediate visual attention and emotional resonance)

Photographs where all three elements succeed will rank highest. A stunning cat in poor light with careless framing, or a technically perfect composition of a visually uninteresting cat, will rank lower than images where photographer skill, creative intention, and subject presence work together harmoniously.

## Limitations

- The function evaluates still photography only; video content is not supported
- Evaluation is based on composition and presence; it does not assess technical factors like sharpness, exposure accuracy, or color grading independently
- The function ranks photographs comparatively; absolute quality judgments require human expert review
- Small collections (2-3 photos) may show less differential ranking than larger sets
- The function assumes all input images are genuine cat photographs; non-cat or heavily edited images may produce unreliable rankings

## Best Practices

- **Provide context**: Include meaningful titles or photographer credits when available to help the LLM better understand each image
- **Diverse collection**: Rankings are most meaningful when evaluating photos with variation in style, lighting, and composition
- **Multiple evaluations**: Consider running separate evaluations for different categories (portraits, environmental photos, action shots) for more granular insights
- **Human review**: Always review results in context of your own artistic goals—rankings provide data, not definitive judgments
- **Iterative use**: Use rankings to identify patterns in what works, then apply those insights to future photography

## Technical Notes

- The function uses LLM-based evaluation rather than algorithmic image analysis, allowing it to assess artistic and conceptual qualities beyond what traditional computer vision can detect
- Each photograph's ranking reflects its position in the probability distribution across all images in the collection
- Scores are comparative, not absolute—the same photo may receive different scores in different collections
- The function evaluates individual images; it does not compare sequences or series of photos