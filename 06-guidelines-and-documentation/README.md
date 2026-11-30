# AI Data Annotation Guidelines and Quality Control

## 1. Objective
This document establishes basic guidelines for accurate, consistent, and reliable AI data annotation.

## 2. Annotation Principles

- **Accuracy:** Assign labels that correctly represent the data.
- **Consistency:** Apply the same labeling rules across similar examples.
- **Objectivity:** Use the information provided rather than personal opinions.
- **Completeness:** Ensure all required fields are annotated.
- **Clarity:** Follow the project's instructions and label definitions.

## 3. Text Annotation Guidelines

### Sentiment Classification
- Positive: The text expresses satisfaction or a favorable opinion.
- Negative: The text expresses dissatisfaction or an unfavorable opinion.
- Neutral: The text contains factual information without a clear positive or negative opinion.

### Named Entity Recognition
Identify and label:
- PERSON: Names of people.
- ORGANIZATION: Companies and institutions.
- LOCATION: Cities, countries, and geographical places.
- MONEY: Monetary amounts.
- PRODUCT: Named products and product models.

## 4. Image Annotation Guidelines

When using bounding boxes for object detection:

1. Identify the object clearly.
2. Select the correct object label.
3. Draw a rectangular box around the visible object.
4. Keep the box as close to the object's boundaries as possible.
5. Avoid including unrelated objects.
6. Check that every required object has been annotated.
7. Save and review the annotations.

## 5. Quality Assurance Checklist

Before submitting annotations, verify:

- [ ] Every required item has been labeled.
- [ ] Labels match the project guidelines.
- [ ] No objects or text have been accidentally missed.
- [ ] There are no duplicate annotations.
- [ ] Bounding boxes fit the objects accurately.
- [ ] All required fields are complete.
- [ ] The annotation file has been saved or exported correctly.

## 6. Common Annotation Errors

- Incorrect sentiment classification.
- Confusing a person's name with an organization.
- Assigning the wrong object category.
- Inconsistent labeling.
- Missing required annotations.
- Drawing inaccurate or oversized bounding boxes.

## 7. Tools Used

- CVAT
- GitHub
- Text annotation exercises
- XML annotation export

## 8. Conclusion

These guidelines support accurate and consistent annotation for AI training datasets. They provide a basic framework for labeling text and images while maintaining quality through review and quality-control checks.
