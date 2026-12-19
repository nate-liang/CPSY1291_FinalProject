# Decisions (Dec 13, made before any network results)

## Hypothesis
Within categories, a text-based model of object names gains on the image network more in categories defined by use than in categories defined by appearance. The main measure is, for each triplet, text accuracy minus image accuracy; compare between the two groups of categories. Both models are scored on the same triplets, so disagreement among people lowers both scores, and the difference does not depend on knowing how much people agree.

This is a different question from the one in our proposal, which compared the network with how much people agree with each other. We changed it because almost no triplets inside a single category were judged more than once.

## Models
- Image: pretrained ResNet-18 (late layer), with the untrained ResNet-18 as a baseline
- Text: THINGS semantic embedding of the object names
- Human estimate (supporting analysis): THINGS 66-dimensional human embedding. Caveats: it was fit to these same judgments, so its ceiling may be too optimistic, and it was fit mostly to triplets that mix categories
- Visual Variety: for each category, the average distance between its objects in low-level image features, an early ResNet-18 layer if available, otherwise pixels.

## Categories
- One level only. Parent categories (animal, food) are dropped and their more specific children kept.
- Fruit and vegetable are merged into produce, to reach the minimum count.
- Categories below the minimum are dropped first then the objects that belong to more than one of the remaining categories are left out and the counts are redone.
- Minimum: 50 train triplets per category after removing overlaps. 50 and 40 only differ by home decor, which we don't need.
- Clothing is left out because we have decided that it is ambiguous. It's both defined by being worn and its members look fairly alike, so it doesn't fit cleanly on either side.
- Categories of plant, hardware, arts and crafts supply, and weapon were dropped for having fewer than 50 train triplets after removing overlaps.
- Source: the 53 THINGSplus categories. Mammal is one of these 53. Produce is our merge of fruit and vegetable.

| Category | Type | Training Triplets  Column 
|---|---|
| mammal | appearance | 401
| produce (fruit + vegetable) | appearance | 243
| tool | use | 594
| container | use | 661 
| electronic device | use | 149
| vehicle | use | 184
| sports equipment | use | 146

## Rule for type

A category counts as appearance if its members can be grouped from how they look, without knowing what they are used for. It counts as use if its members are grouped by what people do with them and their shapes vary widely. Tool, container and vehicle are partly shaped by their use, which we will discuss as a limitation.

## Limits
With only 2 appearance categories against 5 use categories, any comparison of categories is exploratory. The triplet-level difference is the main test.


## Dec 15 - Changes to the plan after the December 14 email

- The main comparison will use image and text encoders from the same CLIP model. The earlier ResNet and word-vector choices above are superseded for the main comparison.
- Keep the final seven categories listed in the email: mammal and produce on the appearance side; tool, container, electronic device, vehicle, and sports equipment on the function side. Mammal uses the existing category column; produce combines fruit and vegetables.
- Preserve the original overlap rule across the full candidate list before dropping categories with fewer than 50 training judgments. The next coding step will apply these filters to the aligned data.
- Compare text correctness minus image correctness on the same judgments. Confidence intervals should resample objects because different triplets share objects.
- The THINGS human embedding is a supporting estimate of how predictable people's choices are. Evaluate it on test judgments only, and describe it as an estimate rather than a measured noise ceiling.
- The current notebook deliverable covers loading and aligning the data. Text wording, feature preparation, and the scoring analysis remain to be reviewed in the next step. An earlier exploratory scoring run was moved outside the repository and is documented in the log.

## Dec 19 - Labels, CLIP features

- Image features: Re-encoded all 1,854 images using the official OpenAI ViT-B/32 checkpoint after the course features showed only 0.92–0.97 cosine similarity across 16 test images.
- Text input: Used plain object names from the THINGSplus Word column, without sentence templates; fixed before scoring.
- Ambiguous names: Identified 18 objects sharing names with other THINGS objects, potentially causing CLIP text ambiguity. Baton3 and baton4 also share identical text features.
- Robustness check: Ran the main test on all triplets, then repeated it excluding triplets containing any of the 18 ambiguous objects. This decision was made before examining model accuracies.


Human Estimate  log:
- Scored the THINGS embedding on validation data because test judgments were limited to tool and container.
- Validation data may have been used during embedding fitting, making results slightly optimistic. Small category samples (16–76) also motivated pooled reporting by group.
- Scored the THINGS human embedding on the validation set as an estimate of how predictable people are (0.64 on all validation judgments, which confirms the row order). Within our categories it was 0.62 for appearance (69 judgments) and 0.60 for function (192 judgments), so people were about equally predictable in both groups. Per-category estimates rest on 16 to 76 judgments each and are rough.
