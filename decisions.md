# Decisions (Dec 13, made before any network results)

## Hypothesis
Within categories, a text-based model of object names gains on the image network more in categories defined by use than in categories defined by appearance. The main measure is text accuracy minus image accuracy on the same triplets in each category. Disagreement among people lowers both models' scores, so the difference doesn't depend on knowing how much people agree.

## Models
- Image: pretrained ResNet-18 (late layer), with the untrained ResNet-18 as a baseline
- Text: THINGS semantic embedding of the object names
- Human ceiling (supporting analysis): THINGS 66-dimensional human embedding. Caveats: it was fit to these same judgments, so its ceiling may be too optimistic, and it was fit mostly to triplets that mix categories

## Categories
- One level only. Parent categories (animal, food) are dropped and their more specific children kept.
- Fruit and vegetable are merged into produce, to reach the minimum count.
- Objects in more than one chosen category are left out.
- Minimum: 50 train triplets per category after removing overlaps. 50 and 40 only differ by home decor, which we don't need.
- Clothing is left out because we have decided that it is ambiguous. It's both defined by being worn and its members look fairly alike, so it doesn't fit cleanly on either side.
- Categories of plant, hardware, arts and crafts supply, and weapon were dropped for having fewer than 50 train triplets after removing overlaps. (not found in the groups we are using)

| Category | Type |
|---|---|
| mammal | appearance |
| produce (fruit + vegetable) | appearance |
| plant | appearance |
| tool | use |
| hardware | use |
| container | use |
| electronic device | use |
| vehicle | use |
| sports equipment | use |
| weapon | use |
| arts and crafts supply | use |

## Limits
With only 3 appearance categories against 9 use categories, any comparison of categories is exploratory. The triplet-level difference is the main test.