![The research poster used which is linked for access below](https://github.com/LeeJMorel/ExplorableAltText/blob/main/src/assets/poster.jpeg)

[Link to the document for the poster above](https://docs.google.com/presentation/d/1o32bT1CkMvtj6XaxrgQYAxNsmiI-y1CU6jcCKrwypIE/edit?usp=sharing)

---

### Overview, Related Work, and Objective

* Challenge: Blind and visually impaired individuals struggle to access online visualizations due to the absence or inadequacy of alt text.

* Solution: Interactive and adaptable screen reader experiences are essential to accommodate the dynamic nature of data interaction.

* Action: This project aims to simplify the authoring of alternative texts for visualizations built from tabular data formats. Specifically, it focuses on facilitating researchers in publishing papers with accessible data visualizations, leveraging the shift to HTML publishing for more inclusive chart displays to screen reader users.

This is expanded on with many possible solutions in our research. Our goal is ultimately to create an easier sense of access to individuals for publishing accessible research who may not understand the needs of the accessibility community themselves. We implement knowledge of design gained from other mentioned papers to create our goals and UI proposals.

---

### Framework

We created a general framework to help us identify key aspects of our design which our UI aims to do for the user. We will expand on why for each of the points mentioned below.

#### Authoring 
Based on the research summaries in the Umwelt paper we identified a key-value paired system to help authors identify important aspects of complex visualization to help build a "translation" from visual aids to non- visual ones that still connects the data for the audience. In order to build this we first ask the author key questions about their tabular data to build diverse and flexible data narratives for screen readers. Using researcher identification, we use a key value-based heuristic which identifies key elements (e.g., data points or labels) and maps them to their values in a dataset. Data visualizations can have many paired values which can be identified. Pairs structure the semantic view standard for keyboard navigation, providing screen reader users immediate UI feedback.


#### Default View 
The Olli and Umwelt research paper expands on research of what provides the best presently identified access for Screen Reader Users when navigating tabular data. The papers utilize a semantic view of data mappings for real time restructuring and feedback. This approach addresses the lack of correlation between chart types and non-visual semantics, aiming to create aligned non-visual data representations for Screen Reader Users. Using a tree structure to present data to a screen reader user alongside a table allows for glanceability.This supports what our UI looks like and the way we wish to render the data for the best access.

#### LLM Integration 
For larger tabular data that is difficult to navigate for keyboard users we wanted to invite data exploration via author created questions and answers regarding the data. As not all authors have technical skills to navigate large data we want to build in an LLM tool to assist with this purpose in mind. Findings from our research showed that GPT4 hallucinated when navigating large tables of data alone, which could create publication of inaccurate data summaries for screen reader users. We propose author assisted SQL queries created by GPT4 for accuracy, inviting tailored exploration for data sets. This directs screen reader users to specific elements in data visualizations by integrating the results into the accessibility output with natural language labels.

---

### UI Design

![4 pages visualizing the UI described](https://github.com/LeeJMorel/ExplorableAltText/blob/main/src/assets/paper%20prototype.jpeg?raw=true)

---

### Remaining coding steps and expansion towards publication.