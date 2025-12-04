## Feedback

### Feedback from G2 presentation
- Revise PCA for clarity to non-expert
  - Possibly experiment different dimensionality reduction methods, that consider all variables equally
- Search feature by amenity
- Comparison of model suggestion before and after (each?) rating (ideally toggle that would allow, for each VIS or a group of VIS, to see how they would become after rating)
- Improve Explainability and replace horizontal barchart (appropriate for the past regression model, but not a content-based recommender)
- Use lines instead of polygons on starchart
- Revise color coding across UI (making sure no conflicts with color encoding on graphs, get rid of unnecessary colors on UI)
	- And also color enconding for the VIS themselves (research could be useful here)
- Change titles of views to be domain-related and not IVDA terms (ex: PCA vis -> "Apartment property comparison")
- Improve Map visualisation
	- Change clustering to just show all listings, with extra detail on zoom
	- More meaningful heatmap
- Create default landing to top 5 distinct listings
        - Backend route "/initial-sample"

### Feedback from Expert
- Make a clear intuitive initial part to jump-start recommender
- Use UMAP instead of PCA (Include detailed explanation of why)
 - Run Topic-Modelling on top to group (?)
- Radar Chart instead of Starchart
- Yet again, clearer model explanation VIS (based on previous feedback, should be a different one entirely)
- Make selections on MAP automatically lead to the other view

### Feedback from Professor
- Non-linear Dimensionality reduction
- PCA/Scatter: sub-selection and full dataset side-by-side
- Compact UI to be able to see everything in one page, potentially expanding-on-demand for more detail/features
- Draw top-5 always last, so they show on top of greyed out (map and PCA)

### Infered Feedback from us
- Try to condense UI more, so more stuff is visible at the same time
- Normalization on the Star Chart currently has issues visually (with 0 for example), might want to consider using parallel coordinates instead for comparison

## Tasks
- Fix/Add all features from feedback
- Come up with further improvements/suggestions
- Experiment with new recommender models (besides cosine-similarity... for example, a built-in content based recommender framework/library -> needs to allow for user feedback loop - aka the ratings)
- Look for research on needed/existing VIS, and see if they can be improved (that way we can reference it)
- Attempt to find interesting insights with tool's aid (**Clarify how these interesting insights are supposed to be obtained**)
- Create Presentation
- Create Video
