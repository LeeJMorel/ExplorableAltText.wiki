![The research poster used which is linked for access below](https://github.com/LeeJMorel/ExplorableAltText/blob/main/src/assets/poster.jpeg)

[Link to the document for the poster above](https://docs.google.com/presentation/d/1o32bT1CkMvtj6XaxrgQYAxNsmiI-y1CU6jcCKrwypIE/edit?usp=sharing)

For a review of the research concepts at a high level summary please refer to the [documentation](https://docs.google.com/document/d/1Yp_D6jHEap4AjpsCyxjzM6lNKywEBkWMPDyzcaj6-D0/edit?usp=sharing) or read this documentation below.

---

## Explorable Alt Text Research Summary - 09/20/2024

### Existing data viz accessibility theory and issues

[Accessible Visualization via Natural Language Descriptions: A Four-Level Model of Semantic Content](https://vis.csail.mit.edu/pubs/vis-text-model/) 
Corpus: [Index of /pubs/vis-text-model/data](https://vis.csail.mit.edu/pubs/vis-text-model/data/)
This research presents a four-level model for categorizing the semantic content of natural language descriptions that accompany data visualizations. Developed through information theory analysis of over 2,000 chart descriptions, the model identifies four levels of content: (1) Elemental and Encoded Properties (e.g., chart types, axes labels), (2) Statistical Concepts and Relations (e.g., extrema, correlations), (3) Perceptual and Cognitive Phenomena (e.g., complex trends, patterns), and (4) Contextual and Domain-Specific Insights (e.g., explanations, domain knowledge). A mixed-methods evaluation involving blind and sighted readers revealed that blind users found Level 2 and Level 3 content most useful, preferring objective descriptions that report statistical facts and perceptual trends. In contrast, sighted users favored Level 3 and Level 4 content, appreciating contextual insights and interpretations.

Applying these insights to the creation of an authoring tool for accessible data visualizations means prioritizing the generation of descriptions that emphasize statistical concepts and perceptual patterns (Levels 2 and 3). The research suggests that blind and low vision users prefer descriptions that provide factual data and allow them to independently interpret the information without subjective commentary. Therefore, our authoring tool should avoid or minimize Level 4 content, such as author interpretations or domain-specific insights, unless specifically requested by the user. By incorporating the four-level model, our authoring tool can tailor descriptions to the preferences of blind users, enhancing accessibility. It could also offer customization options, letting people using the visualization choose the levels of content they wish to receive, thereby improving the utility and inclusivity of data visualizations for BLV people.

---

### [The Accessibility of Data Visualizations on the Web for Screen Reader Users: Practices and Experiences During COVID-19](https://dl.acm.org/doi/fullHtml/10.1145/3557899) 

This paper explores the accessibility challenges faced by blind and visually impaired (BVI) users when interacting with data visualizations online, particularly during the COVID-19 pandemic. The study involved an accessibility audit of 87 web-based data visualizations, an online survey of 127 screen reader users, and a remote contextual inquiry with 12 participants. The findings revealed widespread accessibility issues, such as poor labeling, lack of alternative text, and complex navigation structures, which hindered BVI users’ ability to interpret and gain insights from data visualizations
For creating an authoring tool aimed at building accessible data visualizations, the study highlights several useful features. Effective features included clear and concise alternative text descriptions, keyboard navigability, and the use of sonification to convey data trends audibly. Conversely, features that were not useful included overly complex interactive elements and visualizations that relied heavily on color without providing text-based alternatives. These insights can guide the development of tools that prioritize simplicity, clarity, and multimodal data representation to enhance accessibility for BVI users.

* [Section 5.11] “Participants had diverse preferences for representations, modalities, and levels of abstraction to understand the information and make a decision. Though many of these preferences were influenced by participants’ prior knowledge, experiences, skills, and confidence discussed in prior themes, in this section, we focus directly on these diverse needs and preferences as considerations for broadening data engagement on the web.”

---

### Research based solutions to authoring accessible data visualizations

[Chart Reader: Accessible Visualization Experiences Designed with Screen Reader Users](https://www.microsoft.com/en-us/research/uploads/prod/2023/04/ChartReader-CHI2023.pdf) 

Code: [GitHub - microsoft/chart-reader](https://github.com/microsoft/chart-reader)

Microsoft and UW collaborated to conduct an iterative co-design study with 10 blind and low vision screen reader users to develop accessible data visualization experiences. Over five months, they designed "Chart Reader," a web-based accessibility engine that renders visualizations compatible with screen readers. Key features included hierarchical navigation structures that organize chart elements into manageable sections, integration of non-speech audio (sonification) that allows users to perceive data trends through sound, and detailed textual descriptions focused on insights rather than annotations. The study emphasized the importance of autonomy, enabling users to explore data according to their preferences, whether through textual summaries, data interrogation, or auditory cues.

This research directly informs the creation of authoring tools for building accessible data visualizations. Useful features highlighted include the hierarchical tree structure for navigation, which helps manage complexity by allowing co-designers to drill down into specific chart areas. The integration of sonification with navigation controls enables co-designers to hear data points as they navigate, enhancing understanding of trends and patterns. Orientation aids like boundary tones signal navigation limits, preventing confusion. The ability to filter data series supports focused comparisons between datasets. Conversely, less useful features were initial sonification implementations lacking context or control, inconsistent or overly verbose descriptions, and wrap-around navigation that disoriented BLV co-designers.

* “Design partners each developed their own styles of exploring the data, based on what best suited their informational style or what aligned with their mental models.”

* “Design partners also desired the capability to focus on subsets of data by user-defined queries. For example, custom binning along either x or y axis would be useful to describe a summary of the selection and access to the queried data. Design partners mentioned the default bins were “arbitrary” based on the author's decision. They would rather specify their own bins, especially in cases where there were contextually important values to bin by.”

* “Chart Reader sonification approach relies on sequential ordering of data – how would readers follow along with a sonification in geographic maps without a well-defined sequence of the data points? One would surmise that the mixed speech and sonification approach of Chart Reader would help readers orient themselves when playing sonifications, but more research is needed to validate against other chart types.”

---

### [Olli: An Extensible Visualization Library for Screen Reader Accessibility](https://vis.csail.mit.edu/pubs/olli.pdf) 

Code: [GitHub - mitvis/olli: A library for converting web visualizations into accessible text structures for blind and low-vision screen reader users.](https://github.com/mitvis/olli)

The paper introduces Olli, an open-source JavaScript library designed to make data visualizations accessible to blind and low vision users who rely on screen readers. Recognizing that most web visualizations are not accessible and that existing solutions are often toolkit-specific with inconsistent user experiences, Olli offers a toolkit-agnostic approach using an extensible adapter design pattern. It converts visualizations from various libraries into a standardized, keyboard-navigable tree view that adheres to the HTML Accessible Rich Internet Applications (ARIA) standard. This allows developers to create accessible visualizations without needing specialized accessibility expertise.

Olli's significance in creating authoring tools for accessible data visualizations lies in its ability to render visualizations as hierarchical structures with descriptions at varying levels of detail, matching the information-seeking strategies of screen reader users. For instance, Olli includes adapters for popular libraries like Vega, Vega-Lite, and Observable Plot. Developers can extend support to other visualization tools by implementing adapter functions that map the tools' specifications to Olli's standard interface. This extensibility and adherence to ARIA standards promote a consistent and learnable user experience across different visualizations, addressing the challenges of reusability and standardization in accessible visualization solutions. 

---

### [Umwelt: Accessible Structured Editing of Multimodal Data Representations](https://arxiv.org/html/2403.00106v1) 

Code: TBA, keep checking on [MIT Visualization Group · GitHub](https://github.com/mitvis)

Umwelt is an authoring tool that enables screen reader users to create and switch between multiple multimodal data representations—including visual, textual, and sonified forms—derived from a shared abstract data model rather than relying solely on visual specifications. By employing heuristics based on dataset typings and primary keys, Umwelt generates default representations that users can modify, facilitating exploratory design without overwhelming them with a blank slate. The tool emphasizes the distinct affordances of non-visual modalities and supports interactions that maintain shared context across modalities, enhancing users' holistic understanding of the data.

This research benefits the development of accessible data visualization authoring tools for blind and low vision users by demonstrating the importance of treating non-visual modalities as equal to visual ones. By providing flexibility in editing and mapping data fields across different modalities, Umwelt addresses the need for tools that allow users to explore and create data representations effectively. Additionally, its approach to maintaining shared context and supporting collaboration between users with different sensory preferences and abilities offers valuable insights for designing inclusive authoring tools that allow for co-authoring in real world settings.

![visualization of the described bullet point below](https://github.com/LeeJMorel/ExplorableAltText/blob/main/src/assets/Umwelt%20example%20chart%20imagry.png?raw=true)
* Umwelt uses a set of simple heuristics to generate default multimodal representations based on a dataset’s typings and key. In doing so, Umwelt seeks to avoid presenting a user with a blank slate whenever possible, and to accelerate a user in producing commonly used multimodal representations.

![visualization of the described bullet point below](https://github.com/LeeJMorel/ExplorableAltText/blob/main/src/assets/umwelt%20example%202.png?raw=true)
* Example multi-modal representations created with Umwelt, expressing a range of key-value semantics. A) Two keys and one value. B) No keys and three values. Audio units represent the quantitative values’ distribution in 2 dimensions. C) One key and two values. Audio units represent looking up each value with the same key. D) Concatenated visualization and sonification. E) Layered visualization with concatenated sonification. F) Three keys and one value. G) An alternate visual representation for the same key-value semantics as A.


