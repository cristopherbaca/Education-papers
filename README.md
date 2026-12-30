# Education papers

A reference library on how people learn and how computing, AI, neuroscience and cognitive science can improve learning. Compiled 2026-12-29.

- **Papers identified:** 566
- **PDFs downloaded:** 298
- **Free to read, but the host blocked automated download:** 135, listed in [`free_manual_download.txt`](free_manual_download.txt)
- **Paywalled or no free copy found:** 133, listed in [`pending.txt`](pending.txt)

| Category | PDFs | Free, manual download | Pending (paywalled) |
| --- | ---: | ---: | ---: |
| `01_Educational_Neuroscience` | 44 | 25 | 13 |
| `02_Cognitive_Science` | 75 | 32 | 39 |
| `03_Learning_Sciences` | 22 | 19 | 22 |
| `04_AI_in_Education` | 89 | 22 | 15 |
| `05_Transfer_of_Learning` | 41 | 17 | 31 |
| `06_Educational_Methods` | 27 | 20 | 13 |

**How to read the entries.** Each paper sits in one primary folder; "also" lists its other categories. The evidence label is a judgement made for this catalog, not a formal quality rating:

- **Established:** replicated, meta-analytic, large-scale or foundational work.
- **Preliminary:** single studies, small samples, new preprints or early systems.
- **Debated:** contested findings, or papers that challenge a common claim.

Descriptions were written from abstracts and prior knowledge of the literature, with key figures spot-checked in the PDFs. Read the paper before citing a number. Some PDFs are preprints or accepted manuscripts and may differ from the published version.

## The two reference papers

### Paper 1: Butler, Black-Maier, Raley and Marsh (2017)

*Retrieving and applying knowledge to different examples promotes transfer of learning.* Journal of Experimental Psychology: Applied, 23(4), 433-446. <https://doi.org/10.1037/xap0000142>

In four experiments, people watched a geology lecture and answered application questions, either the same question three times or three different ones. Two days later they answered new application questions. Varied examples gave better transfer in all four experiments.

Follow the thread: Butler (2010), Butler et al. (2013, explanation feedback), Pan and Rickard (2018, meta-analysis), van Eersel et al. (2016, a qualification), Butowska et al. (2024, variable cues) and Raviv et al. (2022, variability; manual list).

### Paper 2: the Harvard AI tutor study

Kestin, Miller, Klales, Milbourne and Ponti (2025). *AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting.* Scientific Reports, 15, 17458. <https://doi.org/10.1038/s41598-025-97652-6>

- **What was compared:** a purpose-built GPT-4 tutor used at home against an instructor-led *active-learning class*. It was **not** compared with a one-to-one human tutor, although it is often described that way.
- **Design:** 194 students in a Harvard physics course. Each student did both conditions, one per week, on surface tension and fluid flow.
- **Result:** median post-test 4.5 with AI and 3.5 in class, from a baseline of 2.75. Estimated effect 0.73 to 1.3 SD. Median time on task was 49 minutes with AI, against about 60 in class.
- **Limits:** two lessons, one selective university, immediate post-tests, and a tutor built by the authors with expert-written solutions. It does not show long-term retention, or that a generic chatbot would do the same.

For direct AI-versus-human-tutor comparisons, see StudentBench (Northcutt 2026), the LearnLM trial in UK schools (2025), Pardos and Bhandari (2024) and VanLehn (2011, pending).

## What the evidence says

**Strong support.** Retrieval practice, spacing, interleaving of similar problem types, worked examples for novices, informative feedback, guided active learning and high-quality tutoring.

**Weak or no support.** Learning styles, and far transfer from brain training, working-memory training, music or chess.

**AI tutoring is genuinely mixed.** The design of the tutor and the way students use it seem to matter more than access:

| Finding | Study |
| --- | --- |
| Large gains with a carefully scripted tutor | Kestin 2025 |
| Equivalent to expert human tutors on GRE practice | Northcutt 2026 (preprint) |
| 0.37 SD gain from a WhatsApp maths tutor in Ghana | Henkel 2024 (preprint) |
| Unguarded GPT-4 lowered later exam scores by 17%; guardrails largely removed the harm | Bastani 2025 |
| Course-integrated tutor access lowered grades by 0.37 SD | Liu 2026 (preprint) |
| Better task scores with no extra learning | Bassner 2025, Fan 2024 |
| Lower persistence and unaided performance | Liu 2026 (*AI Assistance Reduces Persistence*) |

**Live debates.** Whether testing effects shrink with complex material (van Gog and Sweller vs Karpicke and Aue); productive failure vs instruction first; how much growth-mindset programmes do; and whether lab effects survive in classrooms (Bego 2024, ManyClasses 1 and 2).

## Fifteen papers to read first

1. **Butler 2017:** varying the examples used in retrieval practice is a simple, tested way to improve transfer.
2. **Kestin 2025:** the clearest demonstration that a well-designed AI tutor can beat good classroom teaching over single lessons.
3. **Bastani 2025:** the same model can harm or help learning depending on its guardrails.
4. **Liu 2026, *The Effects of Course-integrated AI Tutoring*:** a large trial where access lowered grades, an essential counterweight.
5. **Northcutt 2026, StudentBench:** the largest direct AI-versus-human tutoring comparison here (2,383 people).
6. **Liu 2026, *AI Assistance Reduces Persistence*:** causal evidence for dependency after AI help is removed.
7. **Wang 2024, Tutor CoPilot:** AI that supports human tutors helped most where tutors were weakest.
8. **Pan and Rickard 2018:** when retrieval practice transfers, and when it does not.
9. **Banerjee 2025:** children fluent in market arithmetic failed school arithmetic, and the reverse.
10. **Sala 2019:** far transfer from general cognitive training is close to zero.
11. **Rohrer 2020:** a preregistered classroom RCT with a large interleaving effect.
12. **Soderstrom and Bjork 2015:** why performance during practice misleads learners, teachers and product metrics.
13. **Koedinger 2012, KLI framework:** links types of knowledge to the instruction that suits them, useful for tutor design.
14. **Koedinger 2023:** students differ in starting point more than in learning rate, given good practice.
15. **Muralidharan 2019:** adaptive software produced large gains for students far behind grade level.

## Open questions and project ideas

These are inferences from the collection, not findings.

1. **Variable-example retrieval engine.** LLMs can generate many surface forms of one concept. No study here tests spaced, *varied* AI-generated retrieval against fixed flashcards on delayed transfer.
2. **Schedulers for concepts.** Current algorithms (Settles, Tabibian, Ye) optimise recall of fixed items, not transfer to new ones.
3. **Tutors rewarded for unaided performance.** Optimising a teaching metric can backfire (Figaredo 2026). Delayed, AI-free tests are a better target.
4. **Fading AI help.** The expertise reversal effect suggests support should shrink as skill grows; few LLM tutors do this.
5. **Productive failure with LLMs.** Early steering work exists (Puech 2025), without a large outcome trial here.
6. **Calibration tools.** Learners misjudge interleaving, active learning and AI help. Software could show them the gap.

## Excluded on quality grounds

- **Retracted:** Wang and Fan (2025), *The effect of ChatGPT on students' learning performance, learning perception, and higher-order thinking: insights from a meta-analysis*. OpenAlex marks it as retracted. It is still widely cited, so check for it in secondary sources.
- An unreviewed narrative review, an article from a journal that could not be identified, and a perceptions-only survey.

## How the search was done

- **Discovery:** 45 topic searches in OpenAlex, 13 in Europe PMC, a few in arXiv, plus the citations and references of five anchor papers. About 330 further papers were proposed from knowledge of the field and then checked against Crossref and OpenAlex.
- **Full text:** open-access locations from OpenAlex and Semantic Scholar, plus PubMed Central's bulk bucket, ERIC, arXiv, OSF, HAL, Figshare and author or lab pages. The Zenodo search was only partly completed.
- **Not searched directly:** Google Scholar, IEEE Xplore, ACM, ScienceDirect and Wiley. Their papers appear only through the indexes above.
- **Checks:** every PDF was opened, had its text read and its first, middle and last pages rendered, and was matched to its title and first author, and tested for duplicates. Every DOI resolves.
- **Scope:** this is a broad scoping search with one screener, not a systematic review.

---

## License and copyright

- **The catalog** (this README, `pending.txt` and `free_manual_download.txt`) is licensed under [CC BY 4.0](LICENSE). Credit "Education papers" and link to this repository.
- **The PDFs are not covered by that license.** Each paper remains under the copyright and terms of its authors or publisher. Free to read does not always mean free to redistribute, so check the paper's own terms before sharing or reusing it.

# Catalog


## 01 Educational Neuroscience (44)

### A Window of Opportunity for Cognitive Training in Adolescence

- **Authors:** Lisa J. Knoll, Delia Fuhrmann, Ashok L. Sakhardande, Fabian Stamp, Maarten Speekenbrink, Sarah-Jayne Blakemore
- **Year:** 2016 · **Venue:** Psychological Science
- **Category:** 01_Educational_Neuroscience (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1177/0956797616671327>
- **Evidence:** Preliminary
- **About:** Reasoning training improved more in late adolescence and adulthood than in early adolescence.
- **File:** [`A-Window-of-Opportunity-for-Cognitive-Training-in-Adolescence-Knoll.pdf`](01_Educational_Neuroscience/A-Window-of-Opportunity-for-Cognitive-Training-in-Adolescence-Knoll.pdf)

### Annual Research Review: Educational neuroscience: progress and prospects

- **Authors:** Michael S. C. Thomas, Daniel Ansari, Victoria C. P. Knowland
- **Year:** 2018 · **Venue:** Journal of Child Psychology and Psychiatry · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1111/jcpp.12973>
- **Evidence:** Established
- **About:** Critical review of what educational neuroscience has and has not delivered for classrooms.
- **File:** [`Annual-Research-Review-Educational-neuroscience-progress-and-prospects-Thomas.pdf`](01_Educational_Neuroscience/Annual-Research-Review-Educational-neuroscience-progress-and-prospects-Thomas.pdf)

### Awake targeted memory reactivation doesn’t work

- **Authors:** Linda J. Hoffman, Julia M. Foley, Büşra Tanrıverdi, Jason M. Chein, Ingrid R. Olson
- **Year:** 2024 · **Venue:** Memory & Cognition
- **Category:** 01_Educational_Neuroscience
- **Source:** <https://doi.org/10.3758/s13421-024-01576-x>
- **Evidence:** Debated
- **About:** Awake memory reactivation did not help and sometimes hurt; a useful null result against over-extending sleep-cueing claims.
- **File:** [`Awake-targeted-memory-reactivation-doesnt-work-Hoffman.pdf`](01_Educational_Neuroscience/Awake-targeted-memory-reactivation-doesnt-work-Hoffman.pdf)

### Bayesian meta-analysis reveals the mechanistic role of slow oscillation-spindle coupling in sleep-dependent memory consolidation

- **Authors:** T.-P. Ng, Eunsol Noh, Rebecca M. C. Spencer
- **Year:** 2025 · **Venue:** eLife · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience
- **Source:** <https://doi.org/10.7554/elife.101992>
- **Evidence:** Established
- **About:** Bayesian meta-analysis: coupling of slow oscillations and spindles predicts sleep-dependent memory consolidation.
- **File:** [`Bayesian-meta-analysis-reveals-the-mechanistic-role-of-slow-oscillation-spindle-coupling-in-sleep-dependent-memory-consolidation-Ng.pdf`](01_Educational_Neuroscience/Bayesian-meta-analysis-reveals-the-mechanistic-role-of-slow-oscillation-spindle-coupling-in-sleep-dependent-memory-consolidation-Ng.pdf)

### Brain-to-Brain Synchrony Tracks Real-World Dynamic Group Interactions in the Classroom

- **Authors:** Suzanne Dikker, Lu Wan, Ido Davidesco, Lisa Kaggen, Matthias Oostrik, James McClintock, Jess Rowland, Georgios Michalareas et al.
- **Year:** 2017 · **Venue:** Current Biology
- **Category:** 01_Educational_Neuroscience (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1016/j.cub.2017.04.002>
- **Evidence:** Preliminary
- **About:** Classroom EEG: brain-to-brain synchrony tracked engagement and social dynamics (correlational).
- **File:** [`Brain-to-Brain-Synchrony-Tracks-Real-World-Dynamic-Group-Interactions-in-the-Classroom-Dikker.pdf`](01_Educational_Neuroscience/Brain-to-Brain-Synchrony-Tracks-Real-World-Dynamic-Group-Interactions-in-the-Classroom-Dikker.pdf)

### Building concepts one episode at a time: The hippocampus and concept formation

- **Authors:** Michael L. Mack, Bradley C. Love, Alison R. Preston
- **Year:** 2017 · **Venue:** Neuroscience Letters · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1016/j.neulet.2017.07.061>
- **Evidence:** Preliminary
- **About:** EpCon model: how the hippocampus builds concepts from individual episodes.
- **File:** [`Building-concepts-one-episode-at-a-time-The-hippocampus-and-concept-formation-Mack.pdf`](01_Educational_Neuroscience/Building-concepts-one-episode-at-a-time-The-hippocampus-and-concept-formation-Mack.pdf)

### Cognitive tutoring induces widespread neuroplasticity and remediates brain function in children with mathematical learning disabilities

- **Authors:** Teresa Iuculano, Miriam Rosenberg-Lee, Jennifer L. Richardson, Caitlin Tenison, Lynn S. Fuchs, Kaustubh Supekar, Vinod Menon
- **Year:** 2015 · **Venue:** Nature Communications
- **Category:** 01_Educational_Neuroscience (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1038/ncomms9453>
- **Evidence:** Preliminary
- **About:** Eight weeks of 1:1 maths tutoring normalised brain activity in children with mathematical learning disabilities.
- **File:** [`Cognitive-tutoring-induces-widespread-neuroplasticity-and-remediates-brain-function-in-children-with-mathematical-learning-disabilities-Iuculano.pdf`](01_Educational_Neuroscience/Cognitive-tutoring-induces-widespread-neuroplasticity-and-remediates-brain-function-in-children-with-mathematical-learning-disabilities-Iuculano.pdf)

### Congruency and reactivation aid memory integration through reinstatement of prior knowledge

- **Authors:** Marlieke T. R. van Kesteren, Paul Rignanese, Pierre G. Gianferrara, Lydia Krabbendam, Martijn Meeter
- **Year:** 2020 · **Venue:** Scientific Reports · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1038/s41598-020-61737-1>
- **Evidence:** Preliminary
- **About:** Reactivating prior knowledge while learning congruent information aids memory integration (fMRI).
- **File:** [`Congruency-and-reactivation-aid-memory-integration-through-reinstatement-of-prior-knowledge-van-Kesteren.pdf`](01_Educational_Neuroscience/Congruency-and-reactivation-aid-memory-integration-through-reinstatement-of-prior-knowledge-van-Kesteren.pdf)

### Consolidation of human skill linked to waking hippocampo-neocortical replay

- **Authors:** Ethan R. Buch, Leonardo Claudino, Romain Quentin, Marlene Bönstrup, Leonardo Cohen
- **Year:** 2021 · **Venue:** Cell Reports · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience
- **Source:** <https://doi.org/10.1016/j.celrep.2021.109193>
- **Evidence:** Preliminary
- **About:** Rapid replay during short waking breaks predicted skill gains, supporting micro-breaks in practice.
- **File:** [`Consolidation-of-human-skill-linked-to-waking-hippocampo-neocortical-replay-Buch.pdf`](01_Educational_Neuroscience/Consolidation-of-human-skill-linked-to-waking-hippocampo-neocortical-replay-Buch.pdf)

### Decoding individual differences in STEM learning from functional MRI data

- **Authors:** Joshua S. Cetron, Andrew C. Connolly, Solomon Gilbert Diamond, Vicki V. May, James V. Haxby, David J. M. Kraemer
- **Year:** 2019 · **Venue:** Nature Communications
- **Category:** 01_Educational_Neuroscience (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1038/s41467-019-10053-y>
- **Evidence:** Preliminary
- **About:** Neural patterns captured individual differences in STEM concept knowledge between engineering students and novices.
- **File:** [`Decoding-individual-differences-in-STEM-learning-from-functional-MRI-data-Cetron.pdf`](01_Educational_Neuroscience/Decoding-individual-differences-in-STEM-learning-from-functional-MRI-data-Cetron.pdf)

### Distinct roles of hippocampus and neocortex in symbolic compositional generalization

- **Authors:** Zilu Liang, Leonie Glitz, Matthias Nau, Michelle Briana Hefner, Denis C. L. Lan, Miriam Cornelia Klein-Flügge, Christopher Summerfield
- **Year:** 2026 · **Venue:** Neuron · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1016/j.neuron.2026.05.024>
- **Evidence:** Preliminary
- **About:** Separate hippocampal and neocortical roles when people combine known symbols into new rules.
- **File:** [`Distinct-roles-of-hippocampus-and-neocortex-in-symbolic-compositional-generalization-Liang.pdf`](01_Educational_Neuroscience/Distinct-roles-of-hippocampus-and-neocortex-in-symbolic-compositional-generalization-Liang.pdf)

### Entorhinal and ventromedial prefrontal cortices abstract and generalize the structure of reinforcement learning problems

- **Authors:** Alon Boaz Baram, Timothy Müller, Hamed Nili, Mona M. Garvert, Timothy E.J. Behrens
- **Year:** 2020 · **Venue:** Neuron
- **Category:** 01_Educational_Neuroscience (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1016/j.neuron.2020.11.024>
- **Evidence:** Preliminary
- **About:** Entorhinal and prefrontal cortex represent task structure separately from surface details, a neural basis for transfer.
- **File:** [`Entorhinal-and-ventromedial-prefrontal-cortices-abstract-and-generalize-the-structure-of-reinforcement-learning-problems-Baram.pdf`](01_Educational_Neuroscience/Entorhinal-and-ventromedial-prefrontal-cortices-abstract-and-generalize-the-structure-of-reinforcement-learning-problems-Baram.pdf)

### Executive function and academic achievement: Longitudinal relations from early childhood to adolescence

- **Authors:** Sammy F. Ahmed, Sandra Tang, Nicholas E. Waters, Pamela E. Davis-Kean
- **Year:** 2019 · **Venue:** Journal of Educational Psychology
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1037/edu0000296>
- **Evidence:** Established
- **About:** Longitudinal study of early executive function and later achievement; working memory is the main predictor (correlational).
- **File:** [`Executive-function-and-academic-achievement-Longitudinal-relations-from-early-childhood-to-adolescence-Ahmed.pdf`](01_Educational_Neuroscience/Executive-function-and-academic-achievement-Longitudinal-relations-from-early-childhood-to-adolescence-Ahmed.pdf)

### Family income, parental education and brain structure in children and adolescents

- **Authors:** Kimberly G. Noble, Suzanne M. Houston, Natalie H. Brito, Hauke Bartsch, Eric C. Kan, Joshua M. Kuperman, Natacha A. Akshoomoff, David G. Amaral et al.
- **Year:** 2015 · **Venue:** Nature Neuroscience
- **Category:** 01_Educational_Neuroscience (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1038/nn.3983>
- **Evidence:** Established
- **About:** Family income and parental education relate to brain structure in 1,099 young people (correlational).
- **File:** [`Family-income-parental-education-and-brain-structure-in-children-and-adolescents-Noble.pdf`](01_Educational_Neuroscience/Family-income-parental-education-and-brain-structure-in-children-and-adolescents-Noble.pdf)

### Generative replay underlies compositional inference in the hippocampal-prefrontal circuit

- **Authors:** Philipp Schwartenbeck, Alon Boaz Baram, Yunzhe Liu, Shirley Mark, Timothy Müller, Raymond J. Dolan, Matthew M. Botvinick, Zeb L. Kurth-Nelson et al.
- **Year:** 2023 · **Venue:** Cell · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1016/j.cell.2023.09.004>
- **Evidence:** Preliminary
- **About:** Evidence that the brain replays candidate configurations when composing known parts into new solutions.
- **File:** [`Generative-replay-underlies-compositional-inference-in-the-hippocampal-prefrontal-circuit-Schwartenbeck.pdf`](01_Educational_Neuroscience/Generative-replay-underlies-compositional-inference-in-the-hippocampal-prefrontal-circuit-Schwartenbeck.pdf)

### Hippocampal-neocortical functional reorganization underlies children's cognitive development

- **Authors:** Shaozheng Qin, Soohyun Cho, Tianwen Chen, Miriam Rosenberg-Lee, David C. Geary, Vinod Menon
- **Year:** 2014 · **Venue:** Nature Neuroscience
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1038/nn.3788>
- **Evidence:** Preliminary
- **About:** As children shift from counting to retrieving facts, hippocampal-neocortical circuits reorganise.
- **File:** [`Hippocampal-neocortical-functional-reorganization-underlies-childrens-cognitive-development-Qin.pdf`](01_Educational_Neuroscience/Hippocampal-neocortical-functional-reorganization-underlies-childrens-cognitive-development-Qin.pdf)

### How Curiosity Enhances Hippocampus-Dependent Memory: The Prediction, Appraisal, Curiosity, and Exploration (PACE) Framework

- **Authors:** Matthias J. Gruber, Charan Ranganath
- **Year:** 2019 · **Venue:** Trends in Cognitive Sciences · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1016/j.tics.2019.10.003>
- **Evidence:** Preliminary
- **About:** PACE framework: how curiosity states engage dopaminergic and hippocampal circuits to improve memory.
- **File:** [`How-Curiosity-Enhances-Hippocampus-Dependent-Memory-The-Prediction-Appraisal-Curiosity-and-Exploration-PACE-Framework-Gruber.pdf`](01_Educational_Neuroscience/How-Curiosity-Enhances-Hippocampus-Dependent-Memory-The-Prediction-Appraisal-Curiosity-and-Exploration-PACE-Framework-Gruber.pdf)

### How Learning to Read Changes the Cortical Networks for Vision and Language

- **Authors:** Stanislas Dehaene, Felipe Pegado, Lúcia Willadino Braga, Paulo Ventura, Gilberto Nunes Filho, Antoinette Jobert, Ghislaine Dehaene-Lambertz, Régine Kolinsky et al.
- **Year:** 2010 · **Venue:** Science · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1126/science.1194140>
- **Evidence:** Established
- **About:** Learning to read, in childhood or adulthood, reorganises visual and language cortex.
- **File:** [`How-Learning-to-Read-Changes-the-Cortical-Networks-for-Vision-and-Language-Dehaene.pdf`](01_Educational_Neuroscience/How-Learning-to-Read-Changes-the-Cortical-Networks-for-Vision-and-Language-Dehaene.pdf)

### How odor cues help to optimize learning during sleep in a real life-setting

- **Authors:** Franziska Neumann, Vitus Oberhauser, Jürgen Kornmeier
- **Year:** 2020 · **Venue:** Scientific Reports
- **Category:** 01_Educational_Neuroscience (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1038/s41598-020-57613-7>
- **Evidence:** Preliminary
- **About:** Tests whether simple odour cues at study and during sleep improve real-life vocabulary learning at home.
- **File:** [`How-odor-cues-help-to-optimize-learning-during-sleep-in-a-real-life-setting-Neumann.pdf`](01_Educational_Neuroscience/How-odor-cues-help-to-optimize-learning-during-sleep-in-a-real-life-setting-Neumann.pdf)

### How to optimize knowledge construction in the brain

- **Authors:** Marlieke T. R. van Kesteren, Martijn Meeter
- **Year:** 2020 · **Venue:** npj Science of Learning
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1038/s41539-020-0064-y>
- **Evidence:** Preliminary
- **About:** How schemas and reactivation can be used to build lasting, connected knowledge in education.
- **File:** [`How-to-optimize-knowledge-construction-in-the-brain-van-Kesteren.pdf`](01_Educational_Neuroscience/How-to-optimize-knowledge-construction-in-the-brain-van-Kesteren.pdf)

### Interpersonal Neural Synchronization Predicting Learning Outcomes From Teaching-Learning Interaction: A Meta-Analysis

- **Authors:** Liaoyuan Zhang, Xiaoxiong Xu, Zhongshan Li, Luyao Chen, Liping Feng
- **Year:** 2022 · **Venue:** Frontiers in Psychology
- **Category:** 01_Educational_Neuroscience (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.3389/fpsyg.2022.835147>
- **Evidence:** Preliminary
- **About:** Meta-analysis linking teacher-learner neural synchrony to learning outcomes; correlational evidence.
- **File:** [`Interpersonal-Neural-Synchronization-Predicting-Learning-Outcomes-From-Teaching-Learning-Interaction-A-Meta-Analysis-Zhang.pdf`](01_Educational_Neuroscience/Interpersonal-Neural-Synchronization-Predicting-Learning-Outcomes-From-Teaching-Learning-Interaction-A-Meta-Analysis-Zhang.pdf)

### Learning and memory under stress: implications for the classroom

- **Authors:** Susanne Vogel, Lars Schwabe
- **Year:** 2016 · **Venue:** npj Science of Learning
- **Category:** 01_Educational_Neuroscience (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1038/npjscilearn.2016.11>
- **Evidence:** Established
- **About:** How stress timing helps or harms memory formation and retrieval in classrooms.
- **File:** [`Learning-and-memory-under-stress-implications-for-the-classroom-Vogel.pdf`](01_Educational_Neuroscience/Learning-and-memory-under-stress-implications-for-the-classroom-Vogel.pdf)

### Mind wandering enhances statistical learning

- **Authors:** Teodóra Vékony, Bence Csaba Farkas, Bianka Brezóczki, Matthias Mittner, Gábor Csifcsák, Péter Simor, Dezső Németh
- **Year:** 2025 · **Venue:** iScience · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1016/j.isci.2024.111703>
- **Evidence:** Debated
- **About:** Mind wandering accompanied better implicit statistical learning, challenging the view that it is purely harmful.
- **File:** [`Mind-wandering-enhances-statistical-learning-Vekony.pdf`](01_Educational_Neuroscience/Mind-wandering-enhances-statistical-learning-Vekony.pdf)

### Navigation-related structural change in the hippocampi of taxi drivers

- **Authors:** Eleanor A. Maguire, David G. Gadian, Ingrid S. Johnsrude, Catriona D. Good, John Ashburner, Richard S. J. Frackowiak, Chris Frith
- **Year:** 2000 · **Venue:** Proceedings of the National Academy of Sciences · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience
- **Source:** <https://doi.org/10.1073/pnas.070039597>
- **Evidence:** Established
- **About:** Classic study: taxi drivers' hippocampal structure differs with navigation experience (cross-sectional).
- **File:** [`Navigation-related-structural-change-in-the-hippocampi-of-taxi-drivers-Maguire.pdf`](01_Educational_Neuroscience/Navigation-related-structural-change-in-the-hippocampi-of-taxi-drivers-Maguire.pdf)

### Neural alignment predicts learning outcomes in students taking an introduction to computer science course

- **Authors:** Meir Meshulam, Liat Hasenfratz, Hanna Hillman, Yunfei Liu, Mai Nguyen, Kenneth A. Norman, Uri Hasson
- **Year:** 2021 · **Venue:** Nature Communications
- **Category:** 01_Educational_Neuroscience (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1038/s41467-021-22202-3>
- **Evidence:** Preliminary
- **About:** Similarity of student brain activity to experts and peers predicted learning in a computer-science course.
- **File:** [`Neural-alignment-predicts-learning-outcomes-in-students-taking-an-introduction-to-computer-science-course-Meshulam.pdf`](01_Educational_Neuroscience/Neural-alignment-predicts-learning-outcomes-in-students-taking-an-introduction-to-computer-science-course-Meshulam.pdf)

### Prediction errors disrupt hippocampal representations and update episodic memories

- **Authors:** Alyssa Hannah Sinclair, Grace M. Manalili, Iva K. Brunec, R. Alison Adcock, Morgan D. Barense
- **Year:** 2021 · **Venue:** Proceedings of the National Academy of Sciences · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1073/pnas.2117625118>
- **Evidence:** Preliminary
- **About:** Prediction errors destabilise hippocampal representations and open memories to updating.
- **File:** [`Prediction-errors-disrupt-hippocampal-representations-and-update-episodic-memories-Sinclair.pdf`](01_Educational_Neuroscience/Prediction-errors-disrupt-hippocampal-representations-and-update-episodic-memories-Sinclair.pdf)

### Retrieval as a Fast Route to Memory Consolidation

- **Authors:** James W. Antony, Catarina S. Ferreira, Kenneth A. Norman, Maria Wimber
- **Year:** 2017 · **Venue:** Trends in Cognitive Sciences · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1016/j.tics.2017.05.001>
- **Evidence:** Debated
- **About:** Theory that retrieval works as a rapid consolidation mechanism, linking testing and sleep research.
- **File:** [`Retrieval-as-a-Fast-Route-to-Memory-Consolidation-Antony.pdf`](01_Educational_Neuroscience/Retrieval-as-a-Fast-Route-to-Memory-Consolidation-Antony.pdf)

### Reward Prediction Error and Declarative Memory

- **Authors:** Kate Ergo, Esther De Loof, Tom Verguts
- **Year:** 2020 · **Venue:** Trends in Cognitive Sciences · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1016/j.tics.2020.02.009>
- **Evidence:** Preliminary
- **About:** Review of how reward prediction errors strengthen declarative memory.
- **File:** [`Reward-Prediction-Error-and-Declarative-Memory-Ergo.pdf`](01_Educational_Neuroscience/Reward-Prediction-Error-and-Declarative-Memory-Ergo.pdf)

### Signed reward prediction errors drive declarative learning

- **Authors:** Esther De Loof, Kate Ergo, Lien Naert, Clio Janssens, Durk Talsma, Filip Van Opstal, Tom Verguts
- **Year:** 2018 · **Venue:** PLoS ONE
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1371/journal.pone.0189212>
- **Evidence:** Preliminary
- **About:** Better-than-expected outcomes improved word-pair learning, tying surprise to memory formation.
- **File:** [`Signed-reward-prediction-errors-drive-declarative-learning-De-Loof.pdf`](01_Educational_Neuroscience/Signed-reward-prediction-errors-drive-declarative-learning-De-Loof.pdf)

### Sleep Benefits Prose Memory Consolidation in University Students

- **Authors:** Francesca Conte, Serena Malloggi, Oreste De Rosa, Gianluca Ficca, Stefania Righi, Maria Pia Viggiano, Fiorenza Giganti
- **Year:** 2025 · **Venue:** Brain Sciences
- **Category:** 01_Educational_Neuroscience
- **Source:** <https://doi.org/10.3390/brainsci15030265>
- **Evidence:** Preliminary
- **About:** Sleep, compared with wakefulness, reduced forgetting of prose passages in university students.
- **File:** [`Sleep-Benefits-Prose-Memory-Consolidation-in-University-Students-Conte.pdf`](01_Educational_Neuroscience/Sleep-Benefits-Prose-Memory-Consolidation-in-University-Students-Conte.pdf)

### Sleep deprivation and memory: Meta-analytic reviews of studies on sleep deprivation before and after learning

- **Authors:** Chloe Rhianne Newbury, Rebecca Crowley, Kathleen Rastle, Jakke Tamminen
- **Year:** 2021 · **Venue:** Psychological Bulletin
- **Category:** 01_Educational_Neuroscience
- **Source:** <https://doi.org/10.1037/bul0000348>
- **Evidence:** Established
- **About:** Meta-analyses showing that sleep loss before or after learning impairs memory.
- **File:** [`Sleep-deprivation-and-memory-Meta-analytic-reviews-of-studies-on-sleep-deprivation-before-and-after-learning-Newbury.pdf`](01_Educational_Neuroscience/Sleep-deprivation-and-memory-Meta-analytic-reviews-of-studies-on-sleep-deprivation-before-and-after-learning-Newbury.pdf)

### Sleep quality, duration, and consistency are associated with better academic performance in college students

- **Authors:** Kana Okano, Jakub Kaczmarzyk, Neha Dave, John D. E. Gabrieli, Jeffrey C. Grossman
- **Year:** 2019 · **Venue:** npj Science of Learning
- **Category:** 01_Educational_Neuroscience
- **Source:** <https://doi.org/10.1038/s41539-019-0055-z>
- **Evidence:** Preliminary
- **About:** Wearable-tracked sleep quality, duration and consistency correlated with grades in a college course (correlational).
- **File:** [`Sleep-quality-duration-and-consistency-are-associated-with-better-academic-performance-in-college-students-Okano.pdf`](01_Educational_Neuroscience/Sleep-quality-duration-and-consistency-are-associated-with-better-academic-performance-in-college-students-Okano.pdf)

### ‘Sleep-dependent’ memory consolidation? Brief periods of post-training rest and sleep provide an equivalent benefit for both declarative and procedural memory

- **Authors:** Serene Y. Wang, Kirsten C. Baker, Jessica L. Culbreth, Olivia Tracy, Madison Arora, Tingtong Liu, Sydney Morris, Megan B. Collins et al.
- **Year:** 2021 · **Venue:** Learning & Memory
- **Category:** 01_Educational_Neuroscience
- **Source:** <https://doi.org/10.1101/lm.053330.120>
- **Evidence:** Debated
- **About:** Brief post-learning rest and brief sleep both aid retention, questioning whether consolidation is strictly sleep-dependent.
- **File:** [`Sleep-dependent-memory-consolidation-Brief-periods-of-post-training-rest-and-sleep-provide-an-equivalent-benefit-for-both-declarative-and-procedural-memory-Wang.pdf`](01_Educational_Neuroscience/Sleep-dependent-memory-consolidation-Brief-periods-of-post-training-rest-and-sleep-provide-an-equivalent-benefit-for-both-declarative-and-procedural-memory-Wang.pdf)

### Targeted memory reactivation of face-name learning depends on ample and undisturbed slow-wave sleep

- **Authors:** Nathan W. Whitmore, Adrianna M. Bassard, Ken A. Paller
- **Year:** 2022 · **Venue:** npj Science of Learning · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience
- **Source:** <https://doi.org/10.1038/s41539-021-00119-2>
- **Evidence:** Preliminary
- **About:** Replaying face-name cues during sleep strengthened those memories, but only with ample, undisturbed slow-wave sleep.
- **File:** [`Targeted-memory-reactivation-of-face-name-learning-depends-on-ample-and-undisturbed-slow-wave-sleep-Whitmore.pdf`](01_Educational_Neuroscience/Targeted-memory-reactivation-of-face-name-learning-depends-on-ample-and-undisturbed-slow-wave-sleep-Whitmore.pdf)

### The benefit of generating errors during learning: What is the locus of the effect?

- **Authors:** R B Potts, Gabriella Davies, David R. Shanks
- **Year:** 2019 · **Venue:** Journal of Experimental Psychology: Learning, Memory, and Cognition · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1037/xlm0000637>
- **Evidence:** Preliminary
- **About:** Generating errors before feedback improves learning, apparently by raising curiosity and feedback processing.
- **File:** [`The-benefit-of-generating-errors-during-learning-What-is-the-locus-of-the-effect-Potts.pdf`](01_Educational_Neuroscience/The-benefit-of-generating-errors-during-learning-What-is-the-locus-of-the-effect-Potts.pdf)

### The Development of Academic Achievement and Cognitive Abilities: A Bidirectional Perspective

- **Authors:** Peng Peng, Rogier Andrew Kievit
- **Year:** 2020 · **Venue:** Child Development Perspectives
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1111/cdep.12352>
- **Evidence:** Established
- **About:** Review and meta-analysis arguing that academic learning and cognitive ability build each other.
- **File:** [`The-Development-of-Academic-Achievement-and-Cognitive-Abilities-A-Bidirectional-Perspective-Peng.pdf`](01_Educational_Neuroscience/The-Development-of-Academic-Achievement-and-Cognitive-Abilities-A-Bidirectional-Perspective-Peng.pdf)

### The Geometry of Abstraction in the Hippocampus and Prefrontal Cortex

- **Authors:** Silvia Bernardi, Marcus K. Benna, Mattia Rigotti, Jérôme Munuera, Stefano Fusi, C. Daniel Salzman
- **Year:** 2020 · **Venue:** Cell · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1016/j.cell.2020.09.031>
- **Evidence:** Preliminary
- **About:** Shows how hippocampus and prefrontal cortex encode variables abstractly enough to generalise to new conditions (monkeys and neural networks).
- **File:** [`The-Geometry-of-Abstraction-in-the-Hippocampus-and-Prefrontal-Cortex-Bernardi.pdf`](01_Educational_Neuroscience/The-Geometry-of-Abstraction-in-the-Hippocampus-and-Prefrontal-Cortex-Bernardi.pdf)

### The Influence of Prior Knowledge on Memory: A Developmental Cognitive Neuroscience Perspective

- **Authors:** Garvin Brod, Markus Werkle-Bergner, Yee Lee Shing
- **Year:** 2013 · **Venue:** Frontiers in Behavioral Neuroscience
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.3389/fnbeh.2013.00139>
- **Evidence:** Established
- **About:** Review of how prior knowledge shapes memory across development.
- **File:** [`The-Influence-of-Prior-Knowledge-on-Memory-A-Developmental-Cognitive-Neuroscience-Perspective-Brod.pdf`](01_Educational_Neuroscience/The-Influence-of-Prior-Knowledge-on-Memory-A-Developmental-Cognitive-Neuroscience-Perspective-Brod.pdf)

### The magical number 4 in short-term memory: A reconsideration of mental storage capacity

- **Authors:** Nelson Cowan
- **Year:** 2001 · **Venue:** Behavioral and Brain Sciences
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1017/s0140525x01003922>
- **Evidence:** Established
- **About:** Foundational review placing working-memory capacity at about four chunks, a key constraint on instruction.
- **File:** [`The-magical-number-4-in-short-term-memory-A-reconsideration-of-mental-storage-capacity-Cowan.pdf`](01_Educational_Neuroscience/The-magical-number-4-in-short-term-memory-A-reconsideration-of-mental-storage-capacity-Cowan.pdf)

### The principles and practices of educational neuroscience: Comment on Bowers (2016)

- **Authors:** Paul A. Howard-Jones, Sashank Varma, Daniel Ansari, Brian L. Butterworth, Bert De Smedt, Usha Goswami, Diana Laurillard, Michael S. C. Thomas
- **Year:** 2016 · **Venue:** Psychological Review
- **Category:** 01_Educational_Neuroscience (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1037/rev0000036>
- **Evidence:** Debated
- **About:** Reply to Bowers defending educational neuroscience; read with the paywalled critique in pending.txt.
- **File:** [`The-principles-and-practices-of-educational-neuroscience-Comment-on-Bowers-2016-Howard-Jones.pdf`](01_Educational_Neuroscience/The-principles-and-practices-of-educational-neuroscience-Comment-on-Bowers-2016-Howard-Jones.pdf)

### The right time to learn: mechanisms and optimization of spaced learning

- **Authors:** Paul D. Smolen, Yili Zhang, John H. Byrne
- **Year:** 2016 · **Venue:** Nature reviews. Neuroscience · **PDF version:** preprint
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1038/nrn.2015.18>
- **Evidence:** Established
- **About:** Molecular and cellular mechanisms behind the spacing effect, with implications for optimal timing.
- **File:** [`The-right-time-to-learn-mechanisms-and-optimization-of-spaced-learning-Smolen.pdf`](01_Educational_Neuroscience/The-right-time-to-learn-mechanisms-and-optimization-of-spaced-learning-Smolen.pdf)

### The structure of prior knowledge enhances memory in experts by reducing interference

- **Authors:** Erik A. Wing, Ford Burles, Jennifer D. Ryan, Asaf Gilboa
- **Year:** 2022 · **Venue:** Proceedings of the National Academy of Sciences
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1073/pnas.2204172119>
- **Evidence:** Preliminary
- **About:** Expert knowledge protects memory by reducing interference between similar items.
- **File:** [`The-structure-of-prior-knowledge-enhances-memory-in-experts-by-reducing-interference-Wing.pdf`](01_Educational_Neuroscience/The-structure-of-prior-knowledge-enhances-memory-in-experts-by-reducing-interference-Wing.pdf)

### Working memory training involves learning new skills

- **Authors:** Susan Elizabeth Gathercole, Darren Lee Dunning, Joni Holmes, Dennis Graham Norris
- **Year:** 2018 · **Venue:** Journal of Memory and Language · **PDF version:** accepted manuscript
- **Category:** 01_Educational_Neuroscience (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1016/j.jml.2018.10.003>
- **Evidence:** Established
- **About:** Argues that working-memory training teaches task-specific routines, which explains why transfer is so narrow.
- **File:** [`Working-memory-training-involves-learning-new-skills-Gathercole.pdf`](01_Educational_Neuroscience/Working-memory-training-involves-learning-new-skills-Gathercole.pdf)

### Working Memory Underpins Cognitive Development, Learning, and Education

- **Authors:** Nelson Cowan
- **Year:** 2013 · **Venue:** Educational Psychology Review
- **Category:** 01_Educational_Neuroscience (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1007/s10648-013-9246-y>
- **Evidence:** Established
- **About:** Connects working-memory development to learning and educational practice.
- **File:** [`Working-Memory-Underpins-Cognitive-Development-Learning-and-Education-Cowan.pdf`](01_Educational_Neuroscience/Working-Memory-Underpins-Cognitive-Development-Learning-and-Education-Cowan.pdf)


## 02 Cognitive Science (75)

### A Cognitive Load Theory Approach to Defining and Measuring Task Complexity Through Element Interactivity

- **Authors:** Ouhao Chen, Fred G. W. C. Paas, John Sweller
- **Year:** 2023 · **Venue:** Educational Psychology Review
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1007/s10648-023-09782-w>
- **Evidence:** Debated
- **About:** How to define task complexity through element interactivity in cognitive load theory.
- **File:** [`A-Cognitive-Load-Theory-Approach-to-Defining-and-Measuring-Task-Complexity-Through-Element-Interactivity-Chen.pdf`](02_Cognitive_Science/A-Cognitive-Load-Theory-Approach-to-Defining-and-Measuring-Task-Complexity-Through-Element-Interactivity-Chen.pdf)

### A Meta-Analysis of Ten Learning Techniques

- **Authors:** Gregory M. Donoghue, John A. C. Hattie
- **Year:** 2021 · **Venue:** Frontiers in Education
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.3389/feduc.2021.581216>
- **Evidence:** Established
- **About:** Meta-analysis of the ten techniques reviewed by Dunlosky and colleagues.
- **File:** [`A-Meta-Analysis-of-Ten-Learning-Techniques-Donoghue.pdf`](02_Cognitive_Science/A-Meta-Analysis-of-Ten-Learning-Techniques-Donoghue.pdf)

### A national experiment reveals where a growth mindset improves achievement

- **Authors:** David Scott Yeager, Paul Hanselman, Gregory M. Walton, Jared S. Murray, Robert L. Crosnoe, Chandra L. Muller, Elizabeth Tipton, Barbara Schneider et al.
- **Year:** 2019 · **Venue:** Nature
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1038/s41586-019-1466-y>
- **Evidence:** Established
- **About:** National RCT: a short online growth-mindset programme modestly raised grades of lower-achieving students.
- **File:** [`A-national-experiment-reveals-where-a-growth-mindset-improves-achievement-Yeager.pdf`](02_Cognitive_Science/A-national-experiment-reveals-where-a-growth-mindset-improves-achievement-Yeager.pdf)

### A randomized controlled trial of interleaved mathematics practice

- **Authors:** Doug Rohrer, Robert F. Dedrick, Marissa K. Hartwig, Chi-Ngai Cheung
- **Year:** 2020 · **Venue:** Journal of Educational Psychology
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1037/edu0000367>
- **Evidence:** Established
- **About:** Preregistered RCT in 54 Grade 7 classes: interleaved practice gave a large delayed-test advantage (d = 0.83).
- **File:** [`A-randomized-controlled-trial-of-interleaved-mathematics-practice-Rohrer.pdf`](02_Cognitive_Science/A-randomized-controlled-trial-of-interleaved-mathematics-practice-Rohrer.pdf)

### A Test of the Testing Effect: Acquiring Problem-Solving Skills From Worked Examples

- **Authors:** Tamara van Gog, Liesbeth Kester
- **Year:** 2012 · **Venue:** Cognitive Science
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1111/cogs.12002>
- **Evidence:** Debated
- **About:** No testing effect for problem-solving skill learned from worked examples.
- **File:** [`A-Test-of-the-Testing-Effect-Acquiring-Problem-Solving-Skills-From-Worked-Examples-van-Gog.pdf`](02_Cognitive_Science/A-Test-of-the-Testing-Effect-Acquiring-Problem-Solving-Skills-From-Worked-Examples-van-Gog.pdf)

### A Trainable Spaced Repetition Model for Language Learning

- **Authors:** Burr Settles, Brendan Meeder
- **Year:** 2016 · **Venue:** Proceedings of the conference - Association for Computational Linguistics. Meeting
- **Category:** 02_Cognitive_Science (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.18653/v1/p16-1174>
- **Evidence:** Preliminary
- **About:** Duolingo's half-life regression model for scheduling vocabulary review.
- **File:** [`A-Trainable-Spaced-Repetition-Model-for-Language-Learning-Settles.pdf`](02_Cognitive_Science/A-Trainable-Spaced-Repetition-Model-for-Language-Learning-Settles.pdf)

### Cognitive Architecture and Instructional Design: 20 Years Later

- **Authors:** John Sweller, Jeroen J. G. van Merriënboer, Fred G. W. C. Paas
- **Year:** 2019 · **Venue:** Educational Psychology Review
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1007/s10648-019-09465-5>
- **Evidence:** Established
- **About:** Twenty-year update of cognitive load theory and its instructional effects.
- **File:** [`Cognitive-Architecture-and-Instructional-Design-20-Years-Later-Sweller.pdf`](02_Cognitive_Science/Cognitive-Architecture-and-Instructional-Design-20-Years-Later-Sweller.pdf)

### DAS3H: Modeling Student Learning and Forgetting for Optimally Scheduling Distributed Practice of Skills

- **Authors:** Benoît Choffin, Fabrice Popineau, Yolaine Bourda, Jill-Jênn Vie
- **Year:** 2019 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.48550/arxiv.1905.06873>
- **Evidence:** Preliminary
- **About:** Student model combining skills and forgetting to schedule distributed practice.
- **File:** [`DAS3H-Modeling-Student-Learning-and-Forgetting-for-Optimally-Scheduling-Distributed-Practice-of-Skills-Choffin.pdf`](02_Cognitive_Science/DAS3H-Modeling-Student-Learning-and-Forgetting-for-Optimally-Scheduling-Distributed-Practice-of-Skills-Choffin.pdf)

### Do growth mindset interventions impact students’ academic achievement? A systematic review and meta-analysis with recommendations for best practices

- **Authors:** Brooke Noel Macnamara, Alexander P. Burgoyne
- **Year:** 2023 · **Venue:** Psychological Bulletin · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1037/bul0000352>
- **Evidence:** Debated
- **About:** Critical meta-analysis attributing apparent mindset effects largely to weak designs and bias.
- **File:** [`Do-growth-mindset-interventions-impact-students-academic-achievement-A-systematic-review-and-meta-analysis-with-recommendations-for-best-practices-Macnamara.pdf`](02_Cognitive_Science/Do-growth-mindset-interventions-impact-students-academic-achievement-A-systematic-review-and-meta-analysis-with-recommendations-for-best-practices-Macnamara.pdf)

### Do Practice Tests (Quizzes) Reduce or Provoke Test Anxiety? A Meta-Analytic Review

- **Authors:** Chunliang Yang, Jiaojiao Li, Wenbo Zhao, Liang Luo, David R. Shanks
- **Year:** 2023 · **Venue:** Educational Psychology Review · **PDF version:** preprint
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1007/s10648-023-09801-w>
- **Evidence:** Established
- **About:** Meta-analysis on whether practice quizzes reduce or provoke test anxiety.
- **File:** [`Do-Practice-Tests-Quizzes-Reduce-or-Provoke-Test-Anxiety-A-Meta-Analytic-Review-Yang.pdf`](02_Cognitive_Science/Do-Practice-Tests-Quizzes-Reduce-or-Provoke-Test-Anxiety-A-Meta-Analytic-Review-Yang.pdf)

### Does pre-testing promote better retention than post-testing?

- **Authors:** Alice Latimier, Arnaud Riegert, Hugo Peyre, Son Thierry Ly, Roberto Casati, Franck Ramus
- **Year:** 2019 · **Venue:** npj Science of Learning · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1038/s41539-019-0053-1>
- **Evidence:** Preliminary
- **About:** Post-testing beat pre-testing for retention, and only post-testing transferred to untested questions.
- **File:** [`Does-pre-testing-promote-better-retention-than-post-testing-Latimier.pdf`](02_Cognitive_Science/Does-pre-testing-promote-better-retention-than-post-testing-Latimier.pdf)

### Don’t Ditch the Laptop Just Yet: A Direct Replication of Mueller and Oppenheimer’s (2014) Study 1 Plus Mini Meta-Analyses Across Similar Studies

- **Authors:** Heather L. Urry, Chelsea S. Crittle, Victoria A. Floerke, Michael Z. Leonard, Clinton S. Perry, Naz Akdilek, Erica R. Albert, Avram Block et al.
- **Year:** 2021 · **Venue:** Psychological Science · **PDF version:** preprint
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1177/0956797620965541>
- **Evidence:** Debated
- **About:** Direct replication that did not support the longhand note-taking advantage.
- **File:** [`Dont-Ditch-the-Laptop-Just-Yet-A-Direct-Replication-of-Mueller-and-Oppenheimers-2014-Study-1-Plus-Mini-Meta-Analyses-Across-Similar-Studies-Urry.pdf`](02_Cognitive_Science/Dont-Ditch-the-Laptop-Just-Yet-A-Direct-Replication-of-Mueller-and-Oppenheimers-2014-Study-1-Plus-Mini-Meta-Analyses-Across-Similar-Studies-Urry.pdf)

### Effects of worked examples, example-problem, and problem-example pairs on novices’ learning

- **Authors:** Tamara van Gog, Liesbeth Kester, Fred G. W. C. Paas
- **Year:** 2010 · **Venue:** Contemporary Educational Psychology
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1016/j.cedpsych.2010.10.004>
- **Evidence:** Established
- **About:** Worked examples and example-problem pairs beat problem solving alone for novices.
- **File:** [`Effects-of-worked-examples-example-problem-and-problem-example-pairs-on-novices-learning-van-Gog.pdf`](02_Cognitive_Science/Effects-of-worked-examples-example-problem-and-problem-example-pairs-on-novices-learning-van-Gog.pdf)

### Emerging and Future Directions in Test-Enhanced Learning Research

- **Authors:** Steven C. Pan, John T. Dunlosky, Man Kate Xu, Kim Ouwehand
- **Year:** 2024 · **Venue:** Educational Psychology Review · **PDF version:** preprint
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1007/s10648-024-09857-2>
- **Evidence:** Preliminary
- **About:** Overview of open questions in test-enhanced learning.
- **File:** [`Emerging-and-Future-Directions-in-Test-Enhanced-Learning-Research-Pan.pdf`](02_Cognitive_Science/Emerging-and-Future-Directions-in-Test-Enhanced-Learning-Research-Pan.pdf)

### Enhancing human learning via spaced repetition optimization

- **Authors:** Behzad Tabibian, Utkarsh Upadhyay, Abir De, Ali Zarezade, Bernhard Schölkopf, Manuel Gomez-Rodriguez
- **Year:** 2019 · **Venue:** Proceedings of the National Academy of Sciences
- **Category:** 02_Cognitive_Science (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1073/pnas.1815156116>
- **Evidence:** Preliminary
- **About:** Derives optimal review timing with stochastic control and tests it on Duolingo data.
- **File:** [`Enhancing-human-learning-via-spaced-repetition-optimization-Tabibian.pdf`](02_Cognitive_Science/Enhancing-human-learning-via-spaced-repetition-optimization-Tabibian.pdf)

### Enhancing learning and retarding forgetting: Choices and consequences

- **Authors:** Harold Pashler, Doug Rohrer, Nicholas J. Cepeda, Shana K. Carpenter
- **Year:** 2007 · **Venue:** Psychonomic Bulletin & Review
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.3758/bf03194050>
- **Evidence:** Established
- **About:** Research-based advice on spacing, testing and feedback for durable retention.
- **File:** [`Enhancing-learning-and-retarding-forgetting-Choices-and-consequences-Pashler.pdf`](02_Cognitive_Science/Enhancing-learning-and-retarding-forgetting-Choices-and-consequences-Pashler.pdf)

### Feedback enhances the positive effects and reduces the negative effects of multiple-choice testing

- **Authors:** Andrew C. Butler, Henry Lederer Roediger III
- **Year:** 2008 · **Venue:** Memory & Cognition
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.3758/mc.36.3.604>
- **Evidence:** Established
- **About:** Feedback increases the benefits of multiple-choice tests and reduces learning of wrong answers.
- **File:** [`Feedback-enhances-the-positive-effects-and-reduces-the-negative-effects-of-multiple-choice-testing-Butler.pdf`](02_Cognitive_Science/Feedback-enhances-the-positive-effects-and-reduces-the-negative-effects-of-multiple-choice-testing-Butler.pdf)

### Growing Out of the Experience: How Subjective Experiences of Effort and Learning Influence the Use of Interleaved Practice

- **Authors:** Erdem Onan, Wisnu Wiradhany, Felicitas Biwer, Eva M. Janssen, Anique B. H. de Bruin
- **Year:** 2022 · **Venue:** Educational Psychology Review
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1007/s10648-022-09692-3>
- **Evidence:** Preliminary
- **About:** Experiencing one's own learning results shifted students towards interleaving.
- **File:** [`Growing-Out-of-the-Experience-How-Subjective-Experiences-of-Effort-and-Learning-Influence-the-Use-of-Interleaved-Practice-Onan.pdf`](02_Cognitive_Science/Growing-Out-of-the-Experience-How-Subjective-Experiences-of-Effort-and-Learning-Influence-the-Use-of-Interleaved-Practice-Onan.pdf)

### Interleaved Learning in Elementary School Mathematics: Effects on the Flexible and Adaptive Use of Subtraction Strategies

- **Authors:** Lea Nemeth, Katharina Werker, Julia Arend, Sebastian T. Vogel, Frank Lipowsky
- **Year:** 2019 · **Venue:** Frontiers in Psychology
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.3389/fpsyg.2019.00086>
- **Evidence:** Preliminary
- **About:** Interleaved subtraction lessons made primary pupils more flexible and adaptive in strategy choice.
- **File:** [`Interleaved-Learning-in-Elementary-School-Mathematics-Effects-on-the-Flexible-and-Adaptive-Use-of-Subtraction-Strategies-Nemeth.pdf`](02_Cognitive_Science/Interleaved-Learning-in-Elementary-School-Mathematics-Effects-on-the-Flexible-and-Adaptive-Use-of-Subtraction-Strategies-Nemeth.pdf)

### Interleaved practice enhances memory and problem-solving ability in undergraduate physics

- **Authors:** Joshua Samani, Steven C. Pan
- **Year:** 2021 · **Venue:** npj Science of Learning · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1038/s41539-021-00110-x>
- **Evidence:** Established
- **About:** Interleaved homework in undergraduate physics improved memory and novel problem solving, though students felt they learned less.
- **File:** [`Interleaved-practice-enhances-memory-and-problem-solving-ability-in-undergraduate-physics-Samani.pdf`](02_Cognitive_Science/Interleaved-practice-enhances-memory-and-problem-solving-ability-in-undergraduate-physics-Samani.pdf)

### Interleaved practice improves mathematics learning

- **Authors:** Doug Rohrer, Robert F. Dedrick, Sandra Stershic
- **Year:** 2015 · **Venue:** Journal of Educational Psychology
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1037/edu0000001>
- **Evidence:** Established
- **About:** Classroom experiment: interleaved maths practice improved delayed test scores.
- **File:** [`Interleaved-practice-improves-mathematics-learning-Rohrer.pdf`](02_Cognitive_Science/Interleaved-practice-improves-mathematics-learning-Rohrer.pdf)

### Interleaving Retrieval Practice Promotes Science Learning

- **Authors:** Faria Sana, Veronica X. Yan
- **Year:** 2022 · **Venue:** Psychological Science · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1177/09567976211057507>
- **Evidence:** Established
- **About:** Classroom study: retrieval quizzes improved science learning, and interleaving those quizzes improved it further.
- **File:** [`Interleaving-Retrieval-Practice-Promotes-Science-Learning-Sana.pdf`](02_Cognitive_Science/Interleaving-Retrieval-Practice-Promotes-Science-Learning-Sana.pdf)

### Interpolated memory tests reduce mind wandering and improve learning of online lectures

- **Authors:** Karl K. Szpunar, Novall Y. Khan, Daniel L. Schacter
- **Year:** 2013 · **Venue:** Proceedings of the National Academy of Sciences · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1073/pnas.1221764110>
- **Evidence:** Established
- **About:** Short tests between lecture segments cut mind wandering and improved learning.
- **File:** [`Interpolated-memory-tests-reduce-mind-wandering-and-improve-learning-of-online-lectures-Szpunar.pdf`](02_Cognitive_Science/Interpolated-memory-tests-reduce-mind-wandering-and-improve-learning-of-online-lectures-Szpunar.pdf)

### Learning Concepts and Categories: Is Spacing the “Enemy of Induction”?

- **Authors:** Nate Kornell, Robert A. Bjork
- **Year:** 2008 · **Venue:** Psychological Science
- **Category:** 02_Cognitive_Science (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1111/j.1467-9280.2008.02127.x>
- **Evidence:** Established
- **About:** Interleaving painters' works improved category induction even though learners believed blocking was better.
- **File:** [`Learning-Concepts-and-Categories-Is-Spacing-the-Enemy-of-Induction-Kornell.pdf`](02_Cognitive_Science/Learning-Concepts-and-Categories-Is-Spacing-the-Enemy-of-Induction-Kornell.pdf)

### Learning from Errors

- **Authors:** Janet Metcalfe
- **Year:** 2016 · **Venue:** Annual Review of Psychology
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1146/annurev-psych-010416-044022>
- **Evidence:** Established
- **About:** Review showing that errors followed by corrective feedback aid learning.
- **File:** [`Learning-from-Errors-Metcalfe.pdf`](02_Cognitive_Science/Learning-from-Errors-Metcalfe.pdf)

### Learning from errors versus explicit instruction in preparation for a test that counts

- **Authors:** Janet Metcalfe, Judy Xu, Matti Vuorre, Robert S. Siegler, Dylan Wiliam, Robert A. Bjork
- **Year:** 2024 · **Venue:** British Journal of Educational Psychology
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1111/bjep.12651>
- **Evidence:** Preliminary
- **About:** Interactive focus on students' own errors beat explicit instruction for an exam that counted.
- **File:** [`Learning-from-errors-versus-explicit-instruction-in-preparation-for-a-test-that-counts-Metcalfe.pdf`](02_Cognitive_Science/Learning-from-errors-versus-explicit-instruction-in-preparation-for-a-test-that-counts-Metcalfe.pdf)

### Learning Styles: Concepts and Evidence

- **Authors:** Harold Pashler, Mark A. McDaniel, Doug Rohrer, Robert A. Bjork
- **Year:** 2008 · **Venue:** Gothic.net
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1111/j.1539-6053.2009.01038.x>
- **Evidence:** Established
- **About:** Finds no adequate evidence for matching teaching to learning styles.
- **File:** [`Learning-Styles-Concepts-and-Evidence-Pashler.pdf`](02_Cognitive_Science/Learning-Styles-Concepts-and-Evidence-Pashler.pdf)

### Learning Versus Performance: An Integrative Review

- **Authors:** Nicholas C. Soderstrom, Robert A. Bjork
- **Year:** 2015 · **Venue:** Perspectives on Psychological Science
- **Category:** 02_Cognitive_Science (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1177/1745691615569000>
- **Evidence:** Established
- **About:** Why performance during practice is a poor guide to durable, transferable learning.
- **File:** [`Learning-Versus-Performance-An-Integrative-Review-Soderstrom.pdf`](02_Cognitive_Science/Learning-Versus-Performance-An-Integrative-Review-Soderstrom.pdf)

### LECTOR: LLM-Enhanced Concept-based Test-Oriented Repetition for Adaptive Spaced Learning

- **Authors:** Jiahao Zhao
- **Year:** 2025 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.48550/arxiv.2508.03275>
- **Evidence:** Preliminary
- **About:** Uses an LLM to account for semantic confusion between items in spaced-repetition scheduling (mainly simulation).
- **File:** [`LECTOR-LLM-Enhanced-Concept-based-Test-Oriented-Repetition-for-Adaptive-Spaced-Learning-Zhao.pdf`](02_Cognitive_Science/LECTOR-LLM-Enhanced-Concept-based-Test-Oriented-Repetition-for-Adaptive-Spaced-Learning-Zhao.pdf)

### ManyClasses 1: Assessing the Generalizable Effect of Immediate Feedback Versus Delayed Feedback Across Many College Classes

- **Authors:** Emily R. Fyfe, Joshua R. de Leeuw, Paulo F. Carvalho, Robert L. Goldstone, Janelle Sherman, David M. Admiraal, Laura K. Alford, Alison Bonner et al.
- **Year:** 2021 · **Venue:** Advances in Methods and Practices in Psychological Science · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1177/25152459211027575>
- **Evidence:** Established
- **About:** Across 38 classes, immediate versus delayed feedback made no overall difference; a model for scalable experiments.
- **File:** [`ManyClasses-1-Assessing-the-Generalizable-Effect-of-Immediate-Feedback-Versus-Delayed-Feedback-Across-Many-College-Classes-Fyfe.pdf`](02_Cognitive_Science/ManyClasses-1-Assessing-the-Generalizable-Effect-of-Immediate-Feedback-Versus-Delayed-Feedback-Across-Many-College-Classes-Fyfe.pdf)

### ManyClasses 2: The effects of prequestions on media interactions and learning

- **Authors:** Benjamin A. Motz, Anna Chinni, Joshua R. de Leeuw, Harmony E. Jankowski, Ashish Aggarwal, Mariaelena Amato, Kathryn L. Berlin, Kelli Britten et al.
- **Year:** 2026 · **Venue:** Journal of Educational Psychology · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1037/edu0000978>
- **Evidence:** Preliminary
- **About:** Many-classroom experiment finding weaker, conditional prequestion effects in authentic courses.
- **File:** [`ManyClasses-2-The-effects-of-prequestions-on-media-interactions-and-learning-Motz.pdf`](02_Cognitive_Science/ManyClasses-2-The-effects-of-prequestions-on-media-interactions-and-learning-Motz.pdf)

### Memory out of context: Spacing effects and decontextualization in a computational model of the medial temporal lobe

- **Authors:** James W. Antony, Xiaonan L. Liu, Yicong Zheng, Charan Ranganath, Randall C. O’Reilly
- **Year:** 2026 · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 01_Educational_Neuroscience)
- **Source:** <https://doi.org/10.21428/8e6ba8ef.d9f5dd19>
- **Evidence:** Preliminary
- **About:** Computational hippocampal model explaining spacing and gradual decontextualisation.
- **File:** [`Memory-out-of-context-Spacing-effects-and-decontextualization-in-a-computational-model-of-the-medial-temporal-lobe-Antony.pdf`](02_Cognitive_Science/Memory-out-of-context-Spacing-effects-and-decontextualization-in-a-computational-model-of-the-medial-temporal-lobe-Antony.pdf)

### Metacognitive strategies in student learning: Do students practise retrieval when they study on their own?

- **Authors:** Jeffrey D. Karpicke, Andrew C. Butler, Henry Lederer Roediger III
- **Year:** 2009 · **Venue:** Memory
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1080/09658210802647009>
- **Evidence:** Established
- **About:** Survey: most students reread and few use self-testing.
- **File:** [`Metacognitive-strategies-in-student-learning-Do-students-practise-retrieval-when-they-study-on-their-own-Karpicke.pdf`](02_Cognitive_Science/Metacognitive-strategies-in-student-learning-Do-students-practise-retrieval-when-they-study-on-their-own-Karpicke.pdf)

### New Conceptualizations of Practice: Common Principles in Three Paradigms Suggest New Concepts for Training

- **Authors:** Richard A. Schmidt, Robert A. Bjork
- **Year:** 1992 · **Venue:** Psychological Science
- **Category:** 02_Cognitive_Science (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1111/j.1467-9280.1992.tb00029.x>
- **Evidence:** Established
- **About:** Classic argument that varied, spaced and less-guided practice slows training but improves transfer.
- **File:** [`New-Conceptualizations-of-Practice-Common-Principles-in-Three-Paradigms-Suggest-New-Concepts-for-Training-Schmidt.pdf`](02_Cognitive_Science/New-Conceptualizations-of-Practice-Common-Principles-in-Three-Paradigms-Suggest-New-Concepts-for-Training-Schmidt.pdf)

### Not New, but Nearly Forgotten: the Testing Effect Decreases or even Disappears as the Complexity of Learning Materials Increases

- **Authors:** Tamara van Gog, John Sweller
- **Year:** 2015 · **Venue:** Educational Psychology Review
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1007/s10648-015-9310-x>
- **Evidence:** Debated
- **About:** Argues that the testing effect shrinks as materials become more complex.
- **File:** [`Not-New-but-Nearly-Forgotten-the-Testing-Effect-Decreases-or-even-Disappears-as-the-Complexity-of-Learning-Materials-Increases-van-Gog.pdf`](02_Cognitive_Science/Not-New-but-Nearly-Forgotten-the-Testing-Effect-Decreases-or-even-Disappears-as-the-Complexity-of-Learning-Materials-Increases-van-Gog.pdf)

### Optimizing practice scheduling requires quantitative tracking of individual item performance

- **Authors:** Luke G. Eglington, Philip I. Pavlik
- **Year:** 2020 · **Venue:** npj Science of Learning · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1038/s41539-020-00074-4>
- **Evidence:** Preliminary
- **About:** Scheduling by a per-item memory model beat conventional spacing schedules.
- **File:** [`Optimizing-practice-scheduling-requires-quantitative-tracking-of-individual-item-performance-Eglington.pdf`](02_Cognitive_Science/Optimizing-practice-scheduling-requires-quantitative-tracking-of-individual-item-performance-Eglington.pdf)

### Prequestioning and Pretesting Effects: a Review of Empirical Research, Theoretical Perspectives, and Implications for Educational Practice

- **Authors:** Steven C. Pan, Shana K. Carpenter
- **Year:** 2023 · **Venue:** Educational Psychology Review · **PDF version:** preprint
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1007/s10648-023-09814-5>
- **Evidence:** Established
- **About:** Review of prequestioning and pretesting evidence, mechanisms and boundary conditions.
- **File:** [`Prequestioning-and-Pretesting-Effects-a-Review-of-Empirical-Research-Theoretical-Perspectives-and-Implications-for-Educational-Practice-Pan.pdf`](02_Cognitive_Science/Prequestioning-and-Pretesting-Effects-a-Review-of-Empirical-Research-Theoretical-Perspectives-and-Implications-for-Educational-Practice-Pan.pdf)

### Pretesting reduces mind wandering and enhances learning during online lectures

- **Authors:** Steven C. Pan, Alexandra G. Schmitt, Elizabeth Ligon Bjork, Faria Sana
- **Year:** 2020 · **Venue:** Journal of Applied Research in Memory and Cognition · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1016/j.jarmac.2020.07.004>
- **Evidence:** Preliminary
- **About:** Pretests in online lectures reduced mind wandering and improved learning.
- **File:** [`Pretesting-reduces-mind-wandering-and-enhances-learning-during-online-lectures-Pan.pdf`](02_Cognitive_Science/Pretesting-reduces-mind-wandering-and-enhances-learning-during-online-lectures-Pan.pdf)

### Pretesting versus posttesting: Comparing the pedagogical benefits of errorful generation and retrieval practice

- **Authors:** Steven C. Pan, Faria Sana
- **Year:** 2021 · **Venue:** Journal of Experimental Psychology: Applied · **PDF version:** preprint
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1037/xap0000345>
- **Evidence:** Preliminary
- **About:** Pretesting matched or beat posttesting in direct comparisons.
- **File:** [`Pretesting-versus-posttesting-Comparing-the-pedagogical-benefits-of-errorful-generation-and-retrieval-practice-Pan.pdf`](02_Cognitive_Science/Pretesting-versus-posttesting-Comparing-the-pedagogical-benefits-of-errorful-generation-and-retrieval-practice-Pan.pdf)

### Replication and Analysis of Ebbinghaus’ Forgetting Curve

- **Authors:** Jaap M. J. Murre, Joeri Dros
- **Year:** 2015 · **Venue:** PLoS ONE
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1371/journal.pone.0120644>
- **Evidence:** Established
- **About:** Successful modern replication of the Ebbinghaus forgetting curve.
- **File:** [`Replication-and-Analysis-of-Ebbinghaus-Forgetting-Curve-Murre.pdf`](02_Cognitive_Science/Replication-and-Analysis-of-Ebbinghaus-Forgetting-Curve-Murre.pdf)

### Retrieval Practice Consistently Benefits Student Learning: a Systematic Review of Applied Research in Schools and Classrooms

- **Authors:** Pooja K. Agarwal, Ludmila Nunes, Janell R. Blunt
- **Year:** 2021 · **Venue:** Educational Psychology Review · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1007/s10648-021-09595-9>
- **Evidence:** Established
- **About:** Systematic review of school and classroom studies finding mostly medium to large retrieval benefits.
- **File:** [`Retrieval-Practice-Consistently-Benefits-Student-Learning-a-Systematic-Review-of-Applied-Research-in-Schools-and-Classrooms-Agarwal.pdf`](02_Cognitive_Science/Retrieval-Practice-Consistently-Benefits-Student-Learning-a-Systematic-Review-of-Applied-Research-in-Schools-and-Classrooms-Agarwal.pdf)

### Retrieval practice enhances learning in real primary school settings, whether distributed or not

- **Authors:** Laura Franzoi, Veronica Cembrani, Claudio Mulatti, Barbara Treccani
- **Year:** 2025 · **Venue:** Frontiers in Psychology
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.3389/fpsyg.2025.1632206>
- **Evidence:** Preliminary
- **About:** Retrieval practice helped in real primary classrooms, whether practice was distributed or massed.
- **File:** [`Retrieval-practice-enhances-learning-in-real-primary-school-settings-whether-distributed-or-not-Franzoi.pdf`](02_Cognitive_Science/Retrieval-practice-enhances-learning-in-real-primary-school-settings-whether-distributed-or-not-Franzoi.pdf)

### Retrieval Practice Produces More Learning than Elaborative Studying with Concept Mapping

- **Authors:** Jeffrey D. Karpicke, Janell R. Blunt
- **Year:** 2011 · **Venue:** Science
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1126/science.1199327>
- **Evidence:** Debated
- **About:** Retrieval practice beat elaborative concept mapping on delayed conceptual and inference tests.
- **File:** [`Retrieval-Practice-Produces-More-Learning-than-Elaborative-Studying-with-Concept-Mapping-Karpicke.pdf`](02_Cognitive_Science/Retrieval-Practice-Produces-More-Learning-than-Elaborative-Studying-with-Concept-Mapping-Karpicke.pdf)

### Retrieval-Based Learning: A Decade of Progress

- **Authors:** Jeffrey D. Karpicke
- **Year:** 2017 · **Venue:** Elsevier eBooks
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1016/b978-0-12-809324-5.21055-9>
- **Evidence:** Established
- **About:** Reviews a decade of retrieval-based learning across learners, materials and classrooms.
- **File:** [`Retrieval-Based-Learning-A-Decade-of-Progress-Karpicke.pdf`](02_Cognitive_Science/Retrieval-Based-Learning-A-Decade-of-Progress-Karpicke.pdf)

### Retrieval-Based Learning: An Episodic Context Account

- **Authors:** Jeffrey D. Karpicke, Melissa S. Lehman, William R. Aue
- **Year:** 2014 · **Venue:** The Psychology of learning and motivation
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1016/b978-0-12-800283-4.00007-1>
- **Evidence:** Debated
- **About:** Episodic context account: a leading theory of why retrieval strengthens memory.
- **File:** [`Retrieval-Based-Learning-An-Episodic-Context-Account-Karpicke.pdf`](02_Cognitive_Science/Retrieval-Based-Learning-An-Episodic-Context-Account-Karpicke.pdf)

### Retrieval-Based Learning: Positive Effects of Retrieval Practice in Elementary School Children

- **Authors:** Jeffrey D. Karpicke, Janell R. Blunt, Megan A. Smith
- **Year:** 2016 · **Venue:** Frontiers in Psychology
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.3389/fpsyg.2016.00350>
- **Evidence:** Preliminary
- **About:** Retrieval practice benefits in elementary-school children across reading and processing levels.
- **File:** [`Retrieval-Based-Learning-Positive-Effects-of-Retrieval-Practice-in-Elementary-School-Children-Karpicke.pdf`](02_Cognitive_Science/Retrieval-Based-Learning-Positive-Effects-of-Retrieval-Practice-in-Elementary-School-Children-Karpicke.pdf)

### Self-determination theory and the facilitation of intrinsic motivation, social development, and well-being

- **Authors:** Richard M. Ryan, Edward L. Deci
- **Year:** 2000 · **Venue:** American Psychologist
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1037/0003-066x.55.1.68>
- **Evidence:** Established
- **About:** Foundational statement of autonomy, competence and relatedness as drivers of motivation.
- **File:** [`Self-determination-theory-and-the-facilitation-of-intrinsic-motivation-social-development-and-well-being-Ryan.pdf`](02_Cognitive_Science/Self-determination-theory-and-the-facilitation-of-intrinsic-motivation-social-development-and-well-being-Ryan.pdf)

### Self-explanations: How students study and use examples in learning to solve problems

- **Authors:** Michelene T. H. Chi, Miriam Bassok, Matthew W. Lewis, Peter Reimann, Robert A. Glaser
- **Year:** 1989 · **Venue:** Cognitive Science
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1016/0364-0213(89)90002-5>
- **Evidence:** Established
- **About:** Strong students explain worked examples to themselves; origin of the self-explanation effect (correlational).
- **File:** [`Self-explanations-How-students-study-and-use-examples-in-learning-to-solve-problems-Chi.pdf`](02_Cognitive_Science/Self-explanations-How-students-study-and-use-examples-in-learning-to-solve-problems-Chi.pdf)

### Self-Regulated Learning: Beliefs, Techniques, and Illusions

- **Authors:** Robert A. Bjork, John T. Dunlosky, Nate Kornell
- **Year:** 2012 · **Venue:** Annual Review of Psychology
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1146/annurev-psych-113011-143823>
- **Evidence:** Established
- **About:** Why learners misjudge their own learning and choose weak study strategies.
- **File:** [`Self-Regulated-Learning-Beliefs-Techniques-and-Illusions-Bjork.pdf`](02_Cognitive_Science/Self-Regulated-Learning-Beliefs-Techniques-and-Illusions-Bjork.pdf)

### Side Effects of Motivational Interventions? Effects of an Intervention in Math Classrooms on Motivation in Verbal Domains

- **Authors:** Hanna Gaspard, Anna-Lena Dicke, Barbara Flunger, Isabelle Häfner, Brigitte Maria Brisson, Ulrich Trautwein, Benjamin Nagengast
- **Year:** 2016 · **Venue:** AERA Open · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1177/2332858416649168>
- **Evidence:** Preliminary
- **About:** A maths relevance intervention lowered value for another subject, a caution about side effects.
- **File:** [`Side-Effects-of-Motivational-Interventions-Effects-of-an-Intervention-in-Math-Classrooms-on-Motivation-in-Verbal-Domains-Gaspard.pdf`](02_Cognitive_Science/Side-Effects-of-Motivational-Interventions-Effects-of-an-Intervention-in-Math-Classrooms-on-Motivation-in-Verbal-Domains-Gaspard.pdf)

### Single-paper meta-analyses of the effects of spaced retrieval practice in nine introductory STEM courses: is the glass half full or half empty?

- **Authors:** Campbell Rightmyer Bego, Keith B. Lyle, Patricia A. S. Ralston, Jason C. Immekus, Raymond J. Chastain, Lora D. Haynes, Lenore K. Hoyt, Rachel M. Pigg et al.
- **Year:** 2024 · **Venue:** International Journal of STEM Education
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1186/s40594-024-00468-5>
- **Evidence:** Debated
- **About:** Spaced retrieval in nine introductory STEM courses gave mixed but promising results.
- **File:** [`Single-paper-meta-analyses-of-the-effects-of-spaced-retrieval-practice-in-nine-introductory-STEM-courses-is-the-glass-half-full-or-half-empty-Bego.pdf`](02_Cognitive_Science/Single-paper-meta-analyses-of-the-effects-of-spaced-retrieval-practice-in-nine-introductory-STEM-courses-is-the-glass-half-full-or-half-empty-Bego.pdf)

### Spaced Retrieval Practice: Can Restudying Trump Retrieval?

- **Authors:** Philip Anthony Higham, Greta M. Fastrich, Rosalind Potts, Kou Murayama, Jade Pickering, Julie A. Hadwin
- **Year:** 2023 · **Venue:** Educational Psychology Review · **PDF version:** preprint
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1007/s10648-023-09809-2>
- **Evidence:** Debated
- **About:** Conditions under which spaced restudy matched or beat retrieval, a boundary on the testing effect.
- **File:** [`Spaced-Retrieval-Practice-Can-Restudying-Trump-Retrieval-Higham.pdf`](02_Cognitive_Science/Spaced-Retrieval-Practice-Can-Restudying-Trump-Retrieval-Higham.pdf)

### Spacing Effects in Learning: A Temporal Ridgeline of Optimal Retention

- **Authors:** Nicholas J. Cepeda, Edward Vul, Doug Rohrer, John T. Wixted, Harold Pashler
- **Year:** 2008 · **Venue:** Psychological Science
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1111/j.1467-9280.2008.02209.x>
- **Evidence:** Established
- **About:** Maps the optimal study gap as a function of how long knowledge must last; basis for review schedulers.
- **File:** [`Spacing-Effects-in-Learning-A-Temporal-Ridgeline-of-Optimal-Retention-Cepeda.pdf`](02_Cognitive_Science/Spacing-Effects-in-Learning-A-Temporal-Ridgeline-of-Optimal-Retention-Cepeda.pdf)

### Supporting learning from text: A meta-analysis on the timing and content of effective feedback

- **Authors:** Elise K. Swart, Thijs M. J. Nielen, Maria T. Sikkema-de Jong
- **Year:** 2019 · **Venue:** Educational Research Review
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1016/j.edurev.2019.100296>
- **Evidence:** Established
- **About:** Meta-analysis on when and what kind of feedback helps learning from text.
- **File:** [`Supporting-learning-from-text-A-meta-analysis-on-the-timing-and-content-of-effective-feedback-Swart.pdf`](02_Cognitive_Science/Supporting-learning-from-text-A-meta-analysis-on-the-timing-and-content-of-effective-feedback-Swart.pdf)

### Teaching the science of learning

- **Authors:** Yana Weinstein, Christopher R. Madan, Megan A. Sumeracki
- **Year:** 2018 · **Venue:** Cognitive Research: Principles and Implications
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1186/s41235-017-0087-y>
- **Evidence:** Established
- **About:** Practical review of six evidence-based learning strategies.
- **File:** [`Teaching-the-science-of-learning-Weinstein.pdf`](02_Cognitive_Science/Teaching-the-science-of-learning-Weinstein.pdf)

### Test-Enhanced Learning: Taking Memory Tests Improves Long-Term Retention

- **Authors:** Henry Lederer Roediger III, Jeffrey D. Karpicke
- **Year:** 2006 · **Venue:** Psychological Science
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1111/j.1467-9280.2006.01693.x>
- **Evidence:** Established
- **About:** Landmark experiment: testing beats restudy after a delay, although restudy looks better at first.
- **File:** [`Test-Enhanced-Learning-Taking-Memory-Tests-Improves-Long-Term-Retention-Roediger.pdf`](02_Cognitive_Science/Test-Enhanced-Learning-Taking-Memory-Tests-Improves-Long-Term-Retention-Roediger.pdf)

### Test-Enhanced Learning: The Potential for Testing to Promote Greater Learning in Undergraduate Science Courses

- **Authors:** Cynthia Jan Brame, Rachel Biel
- **Year:** 2015 · **Venue:** CBE—Life Sciences Education
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1187/cbe.14-11-0208>
- **Evidence:** Established
- **About:** Review of test-enhanced learning with applications for undergraduate science teaching.
- **File:** [`Test-Enhanced-Learning-The-Potential-for-Testing-to-Promote-Greater-Learning-in-Undergraduate-Science-Courses-Brame.pdf`](02_Cognitive_Science/Test-Enhanced-Learning-The-Potential-for-Testing-to-Promote-Greater-Learning-in-Undergraduate-Science-Courses-Brame.pdf)

### Testing before learning: Exploring the robustness of the pretesting effect

- **Authors:** Yeray Mera, Nataliya Dianova, Eugenia Marin-Garcia
- **Year:** 2025 · **Venue:** Memory & Cognition
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.3758/s13421-025-01813-x>
- **Evidence:** Preliminary
- **About:** Pretesting effect held across several procedures while learners underestimated it.
- **File:** [`Testing-before-learning-Exploring-the-robustness-of-the-pretesting-effect-Mera.pdf`](02_Cognitive_Science/Testing-before-learning-Exploring-the-robustness-of-the-pretesting-effect-Mera.pdf)

### The Critical Importance of Retrieval for Learning

- **Authors:** Jeffrey D. Karpicke, Henry Lederer Roediger III
- **Year:** 2008 · **Venue:** Science
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1126/science.1152408>
- **Evidence:** Established
- **About:** Repeated retrieval, not repeated study, drove long-term vocabulary retention.
- **File:** [`The-Critical-Importance-of-Retrieval-for-Learning-Karpicke.pdf`](02_Cognitive_Science/The-Critical-Importance-of-Retrieval-for-Learning-Karpicke.pdf)

### The critical role of retrieval practice in long-term retention

- **Authors:** Henry Lederer Roediger III, Andrew C. Butler
- **Year:** 2010 · **Venue:** Trends in Cognitive Sciences
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1016/j.tics.2010.09.003>
- **Evidence:** Established
- **About:** Concise review of why retrieval produces long-term retention and how feedback adds to it.
- **File:** [`The-critical-role-of-retrieval-practice-in-long-term-retention-Roediger.pdf`](02_Cognitive_Science/The-critical-role-of-retrieval-practice-in-long-term-retention-Roediger.pdf)

### The Distributed Practice Effect on Classroom Learning: A Meta-Analytic Review of Applied Research

- **Authors:** Rhys D. Mawson, Sean H. K. Kang
- **Year:** 2025 · **Venue:** Behavioral Sciences
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.3390/bs15060771>
- **Evidence:** Established
- **About:** Meta-analysis of classroom studies finding a benefit of distributed practice.
- **File:** [`The-Distributed-Practice-Effect-on-Classroom-Learning-A-Meta-Analytic-Review-of-Applied-Research-Mawson.pdf`](02_Cognitive_Science/The-Distributed-Practice-Effect-on-Classroom-Learning-A-Meta-Analytic-Review-of-Applied-Research-Mawson.pdf)

### The Eighty Five Percent Rule for optimal learning

- **Authors:** Robert C. Wilson, Amitai Shenhav, Mark A. Straccia, Jonathan D. Cohen
- **Year:** 2019 · **Venue:** Nature Communications · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1038/s41467-019-12552-4>
- **Evidence:** Preliminary
- **About:** Mathematical argument that training is fastest near 85% accuracy; derived for learning algorithms, not proven for classrooms.
- **File:** [`The-Eighty-Five-Percent-Rule-for-optimal-learning-Wilson.pdf`](02_Cognitive_Science/The-Eighty-Five-Percent-Rule-for-optimal-learning-Wilson.pdf)

### The Expertise Reversal Effect

- **Authors:** Slava Kalyuga, Paul Ayres, Paul Chandler, John Sweller
- **Year:** 2003 · **Venue:** Educational Psychologist
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1207/s15326985ep3801_4>
- **Evidence:** Established
- **About:** Guidance that helps novices can hinder experts, the core argument for adaptive support.
- **File:** [`The-Expertise-Reversal-Effect-Kalyuga.pdf`](02_Cognitive_Science/The-Expertise-Reversal-Effect-Kalyuga.pdf)

### The generation effect: A meta-analytic review

- **Authors:** Sharon Bertsch, Bryan J. Pesta, Richard Wiscott, Michael A. McDaniel
- **Year:** 2007 · **Venue:** Memory & Cognition
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.3758/bf03193441>
- **Evidence:** Established
- **About:** Meta-analysis of 86 studies: generated information is remembered better than read information.
- **File:** [`The-generation-effect-A-meta-analytic-review-Bertsch.pdf`](02_Cognitive_Science/The-generation-effect-A-meta-analytic-review-Bertsch.pdf)

### The potential of relevance interventions for scaling up: A cluster-randomized trial testing the effectiveness of a relevance intervention in math classrooms

- **Authors:** Hanna Gaspard, Cora Parrisius, Heide Piesch, Markus Kleinhansl, Eike Wille, Benjamin Nagengast, Ulrich Trautwein, Chris S. Hulleman
- **Year:** 2021 · **Venue:** Journal of Educational Psychology · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1037/edu0000663>
- **Evidence:** Debated
- **About:** Cluster-randomised scale-up of a relevance intervention with mixed effects.
- **File:** [`The-potential-of-relevance-interventions-for-scaling-up-A-cluster-randomized-trial-testing-the-effectiveness-of-a-relevance-intervention-in-math-classrooms-Gaspard.pdf`](02_Cognitive_Science/The-potential-of-relevance-interventions-for-scaling-up-A-cluster-randomized-trial-testing-the-effectiveness-of-a-relevance-intervention-in-math-classrooms-Gaspard.pdf)

### The Power of Feedback Revisited: A Meta-Analysis of Educational Feedback Research

- **Authors:** Benedikt Wisniewski, Klaus Zierer, John A. C. Hattie
- **Year:** 2020 · **Venue:** Frontiers in Psychology
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.3389/fpsyg.2019.03087>
- **Evidence:** Established
- **About:** Meta-analysis of 435 feedback studies: average effect d = 0.48, with information content mattering most.
- **File:** [`The-Power-of-Feedback-Revisited-A-Meta-Analysis-of-Educational-Feedback-Research-Wisniewski.pdf`](02_Cognitive_Science/The-Power-of-Feedback-Revisited-A-Meta-Analysis-of-Educational-Feedback-Research-Wisniewski.pdf)

### The Power of Testing Memory: Basic Research and Implications for Educational Practice

- **Authors:** Henry Lederer Roediger III, Jeffrey D. Karpicke
- **Year:** 2006 · **Venue:** Perspectives on Psychological Science
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1111/j.1745-6916.2006.00012.x>
- **Evidence:** Established
- **About:** The review that established retrieval practice as an educational tool.
- **File:** [`The-Power-of-Testing-Memory-Basic-Research-and-Implications-for-Educational-Practice-Roediger.pdf`](02_Cognitive_Science/The-Power-of-Testing-Memory-Basic-Research-and-Implications-for-Educational-Practice-Roediger.pdf)

### The role of deliberate practice in expert performance: revisiting Ericsson, Krampe & Tesch-Römer (1993)

- **Authors:** Brooke Noel Macnamara, Megha Maitra
- **Year:** 2019 · **Venue:** Royal Society Open Science
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1098/rsos.190327>
- **Evidence:** Debated
- **About:** Preregistered replication finding that deliberate practice explains less of violin expertise than first claimed.
- **File:** [`The-role-of-deliberate-practice-in-expert-performance-revisiting-Ericsson-Krampe-Tesch-Romer-1993-Macnamara.pdf`](02_Cognitive_Science/The-role-of-deliberate-practice-in-expert-performance-revisiting-Ericsson-Krampe-Tesch-Romer-1993-Macnamara.pdf)

### The science of effective learning with spacing and retrieval practice

- **Authors:** Shana K. Carpenter, Steven C. Pan, Andrew C. Butler
- **Year:** 2022 · **Venue:** Nature Reviews Psychology
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1038/s44159-022-00089-1>
- **Evidence:** Established
- **About:** Current review of spacing and retrieval practice, including what limits their use.
- **File:** [`The-science-of-effective-learning-with-spacing-and-retrieval-practice-Carpenter.pdf`](02_Cognitive_Science/The-science-of-effective-learning-with-spacing-and-retrieval-practice-Carpenter.pdf)

### The Testing Effect Is Alive and Well with Complex Materials

- **Authors:** Jeffrey D. Karpicke, William R. Aue
- **Year:** 2015 · **Venue:** Educational Psychology Review
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1007/s10648-015-9309-3>
- **Evidence:** Debated
- **About:** Direct rebuttal showing testing effects with complex materials; read with van Gog and Sweller.
- **File:** [`The-Testing-Effect-Is-Alive-and-Well-with-Complex-Materials-Karpicke.pdf`](02_Cognitive_Science/The-Testing-Effect-Is-Alive-and-Well-with-Complex-Materials-Karpicke.pdf)

### Unbounded Human Learning: Optimal Scheduling for Spaced Repetition

- **Authors:** Siddharth Reddy, Igor Labutov, Siddhartha Banerjee, Thorsten Joachims
- **Year:** 2016 · **Venue:** ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD) · **PDF version:** preprint
- **Category:** 02_Cognitive_Science (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.48550/arxiv.1602.07032>
- **Evidence:** Preliminary
- **About:** Queueing model of flashcard review predicting a sharp collapse when new items arrive too fast.
- **File:** [`Unbounded-Human-Learning-Optimal-Scheduling-for-Spaced-Repetition-Reddy.pdf`](02_Cognitive_Science/Unbounded-Human-Learning-Optimal-Scheduling-for-Spaced-Repetition-Reddy.pdf)

### Undesirable Difficulty Effects in the Learning of High-Element Interactivity Materials

- **Authors:** Ouhao Chen, Juan Cristobal Castro-Alonso, Fred G. W. C. Paas, John Sweller
- **Year:** 2018 · **Venue:** Frontiers in Psychology
- **Category:** 02_Cognitive_Science (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.3389/fpsyg.2018.01483>
- **Evidence:** Debated
- **About:** Argues that extra difficulty can hurt when the material already overloads working memory.
- **File:** [`Undesirable-Difficulty-Effects-in-the-Learning-of-High-Element-Interactivity-Materials-Chen.pdf`](02_Cognitive_Science/Undesirable-Difficulty-Effects-in-the-Learning-of-High-Element-Interactivity-Materials-Chen.pdf)

### Unsuccessful retrieval attempts enhance subsequent learning

- **Authors:** Nate Kornell, Matthew Jensen Hays, Robert A. Bjork
- **Year:** 2009 · **Venue:** Journal of Experimental Psychology: Learning, Memory, and Cognition
- **Category:** 02_Cognitive_Science
- **Source:** <https://doi.org/10.1037/a0015729>
- **Evidence:** Established
- **About:** Failed retrieval attempts followed by the answer improved later memory.
- **File:** [`Unsuccessful-retrieval-attempts-enhance-subsequent-learning-Kornell.pdf`](02_Cognitive_Science/Unsuccessful-retrieval-attempts-enhance-subsequent-learning-Kornell.pdf)

### Utility-value intervention promotes persistence and diversity in STEM

- **Authors:** Michael W. Asher, Judith M. Harackiewicz, Patrick N. Beymer, Cameron A. Hecht, Liana B. Lamont, Nicole Meredith Else-Quest, Stacy J. Priniski, Dustin B. Thoman et al.
- **Year:** 2023 · **Venue:** Proceedings of the National Academy of Sciences
- **Category:** 02_Cognitive_Science (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1073/pnas.2300463120>
- **Evidence:** Preliminary
- **About:** A utility-value writing intervention improved STEM persistence among underrepresented students.
- **File:** [`Utility-value-intervention-promotes-persistence-and-diversity-in-STEM-Asher.pdf`](02_Cognitive_Science/Utility-value-intervention-promotes-persistence-and-diversity-in-STEM-Asher.pdf)

### Whether Interleaving or Blocking Is More Effective for Long-Term Learning Depends on One’s Learning Strategy

- **Authors:** Jeri L. Little, Jexy A. Nepangue
- **Year:** 2025 · **Venue:** Behavioral Sciences
- **Category:** 02_Cognitive_Science (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.3390/bs15050662>
- **Evidence:** Debated
- **About:** Interleaving or blocking wins depending on whether learners memorise examples or infer rules.
- **File:** [`Whether-Interleaving-or-Blocking-Is-More-Effective-for-Long-Term-Learning-Depends-on-Ones-Learning-Strategy-Little.pdf`](02_Cognitive_Science/Whether-Interleaving-or-Blocking-Is-More-Effective-for-Long-Term-Learning-Depends-on-Ones-Learning-Strategy-Little.pdf)


## 03 Learning Sciences (22)

### A Time For Telling

- **Authors:** Daniel L. Schwartz, John D. Bransford
- **Year:** 1998 · **Venue:** Cognition and Instruction · **PDF version:** preprint
- **Category:** 03_Learning_Sciences (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1207/s1532690xci1604_4>
- **Evidence:** Established
- **About:** Analysing contrasting cases prepares learners to benefit from a lecture.
- **File:** [`A-Time-For-Telling-Schwartz.pdf`](03_Learning_Sciences/A-Time-For-Telling-Schwartz.pdf)

### Active learning narrows achievement gaps for underrepresented students in undergraduate science, technology, engineering, and math

- **Authors:** Elli J. Theobald, Mariah J. Hill, Elisa T. Tran, Sweta Agrawal, E. Nicole Arroyo, Shawn Behling, Nyasha Chambwe, Dianne Laboy Cintrón et al.
- **Year:** 2020 · **Venue:** Proceedings of the National Academy of Sciences
- **Category:** 03_Learning_Sciences (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1073/pnas.1916903117>
- **Evidence:** Established
- **About:** Meta-analysis: active learning narrows STEM exam and pass-rate gaps for underrepresented students.
- **File:** [`Active-learning-narrows-achievement-gaps-for-underrepresented-students-in-undergraduate-science-technology-engineering-and-math-Theobald.pdf`](03_Learning_Sciences/Active-learning-narrows-achievement-gaps-for-underrepresented-students-in-undergraduate-science-technology-engineering-and-math-Theobald.pdf)

### An astonishing regularity in student learning rate

- **Authors:** Kenneth R. Koedinger, Paulo F. Carvalho, Ran Liu, Elizabeth A. McLaughlin
- **Year:** 2023 · **Venue:** Proceedings of the National Academy of Sciences · **PDF version:** preprint
- **Category:** 03_Learning_Sciences (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1073/pnas.2221311120>
- **Evidence:** Debated
- **About:** Across 27 datasets, students started at different levels but improved at similar rates per practice opportunity.
- **File:** [`An-astonishing-regularity-in-student-learning-rate-Koedinger.pdf`](03_Learning_Sciences/An-astonishing-regularity-in-student-learning-rate-Koedinger.pdf)

### Bringing exploratory learning online: problem-solving before instruction improves remote undergraduate physics learning

- **Authors:** Marci S. DeCaro, Raina A. Isaacs, Campbell Rightmyer Bego, Raymond J. Chastain
- **Year:** 2023 · **Venue:** Frontiers in Education
- **Category:** 03_Learning_Sciences (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.3389/feduc.2023.1215975>
- **Evidence:** Preliminary
- **About:** Problem solving before instruction improved understanding in remote undergraduate classes.
- **File:** [`Bringing-exploratory-learning-online-problem-solving-before-instruction-improves-remote-undergraduate-physics-learning-DeCaro.pdf`](03_Learning_Sciences/Bringing-exploratory-learning-online-problem-solving-before-instruction-improves-remote-undergraduate-physics-learning-DeCaro.pdf)

### Combining Retrieval Practice and Generative Learning in Educational Contexts: Promises and Challenges

- **Authors:** Julian Roelle, Judith Schweppe, Tino Endres, Andreas Lachner, Claudia von Aufschnaiter, Alexander Renkl, Alexander Eitel, Detlev Leutner et al.
- **Year:** 2022 · **Venue:** Zeitschrift für Entwicklungspsychologie und Pädagogische Psychologie · **PDF version:** preprint
- **Category:** 03_Learning_Sciences (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1026/0049-8637/a000261>
- **Evidence:** Preliminary
- **About:** How retrieval practice and generative activities might be combined.
- **File:** [`Combining-Retrieval-Practice-and-Generative-Learning-in-Educational-Contexts-Promises-and-Challenges-Roelle.pdf`](03_Learning_Sciences/Combining-Retrieval-Practice-and-Generative-Learning-in-Educational-Contexts-Promises-and-Challenges-Roelle.pdf)

### Does discovery-based instruction enhance learning?

- **Authors:** Louis Alfieri, Patricia J. Brooks, Naomi J. Aldrich, Harriet R. Tenenbaum
- **Year:** 2011 · **Venue:** Journal of Educational Psychology · **PDF version:** preprint
- **Category:** 03_Learning_Sciences
- **Source:** <https://doi.org/10.1037/a0021017>
- **Evidence:** Established
- **About:** Meta-analyses: unassisted discovery is weak, while guided discovery works well.
- **File:** [`Does-discovery-based-instruction-enhance-learning-Alfieri.pdf`](03_Learning_Sciences/Does-discovery-based-instruction-enhance-learning-Alfieri.pdf)

### Drawing as a versatile cognitive tool

- **Authors:** Judith E. Fan, Wilma Alice Bainbridge, Rebecca Chamberlain, Jeffrey D. Wammes
- **Year:** 2023 · **Venue:** Nature Reviews Psychology · **PDF version:** accepted manuscript
- **Category:** 03_Learning_Sciences (also: 01_Educational_Neuroscience)
- **Source:** <https://doi.org/10.1038/s44159-023-00212-w>
- **Evidence:** Preliminary
- **About:** Review of drawing as a tool for perception, memory, thinking and communication.
- **File:** [`Drawing-as-a-versatile-cognitive-tool-Fan.pdf`](03_Learning_Sciences/Drawing-as-a-versatile-cognitive-tool-Fan.pdf)

### Generative Learning: Which Strategies for What Age?

- **Authors:** Garvin Brod
- **Year:** 2020 · **Venue:** Educational Psychology Review
- **Category:** 03_Learning_Sciences (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1007/s10648-020-09571-9>
- **Evidence:** Established
- **About:** Which generative strategies work at which age, for matching software features to learners.
- **File:** [`Generative-Learning-Which-Strategies-for-What-Age-Brod.pdf`](03_Learning_Sciences/Generative-Learning-Which-Strategies-for-What-Age-Brod.pdf)

### Happy Together? On the Relationship Between Research on Retrieval Practice and Generative Learning Using the Case of Follow-Up Learning Tasks

- **Authors:** Julian Roelle, Tino Endres, Roman Abel, Niklas Obergassel, Matthias Nückles, Alexander Renkl
- **Year:** 2023 · **Venue:** Educational Psychology Review · **PDF version:** preprint
- **Category:** 03_Learning_Sciences (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1007/s10648-023-09810-9>
- **Evidence:** Preliminary
- **About:** Maps overlaps and gaps between retrieval-practice and generative-learning research.
- **File:** [`Happy-Together-On-the-Relationship-Between-Research-on-Retrieval-Practice-and-Generative-Learning-Using-the-Case-of-Follow-Up-Learning-Tasks-Roelle.pdf`](03_Learning_Sciences/Happy-Together-On-the-Relationship-Between-Research-on-Retrieval-Practice-and-Generative-Learning-Using-the-Case-of-Follow-Up-Learning-Tasks-Roelle.pdf)

### Inventing to Prepare for Future Learning: The Hidden Efficiency of Encouraging Original Student Production in Statistics Instruction

- **Authors:** Daniel L. Schwartz, Taylor Martin
- **Year:** 2004 · **Venue:** Cognition and Instruction
- **Category:** 03_Learning_Sciences (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1207/s1532690xci2202_1>
- **Evidence:** Established
- **About:** Inventing solutions first prepared students to learn from later instruction; introduces hidden transfer effects.
- **File:** [`Inventing-to-Prepare-for-Future-Learning-The-Hidden-Efficiency-of-Encouraging-Original-Student-Production-in-Statistics-Instruction-Schwartz.pdf`](03_Learning_Sciences/Inventing-to-Prepare-for-Future-Learning-The-Hidden-Efficiency-of-Encouraging-Original-Student-Production-in-Statistics-Instruction-Schwartz.pdf)

### Learning by writing explanations: Is explaining to a fictitious student more effective than self-explaining?

- **Authors:** Andreas Lachner, Leonie Jacob, Vincent Hoogerheide
- **Year:** 2020 · **Venue:** Learning and Instruction · **PDF version:** preprint
- **Category:** 03_Learning_Sciences (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1016/j.learninstruc.2020.101438>
- **Evidence:** Preliminary
- **About:** Tests whether writing explanations for a fictitious student improves learning.
- **File:** [`Learning-by-writing-explanations-Is-explaining-to-a-fictitious-student-more-effective-than-self-explaining-Lachner.pdf`](03_Learning_Sciences/Learning-by-writing-explanations-Is-explaining-to-a-fictitious-student-more-effective-than-self-explaining-Lachner.pdf)

### Let Learners Monitor the Learning Content and Their Learning Behavior! A Meta-analysis on the Effectiveness of Tools to Foster Monitoring

- **Authors:** Charlotte Dignath, Reyn J. G. van Ewijk, Franziska Perels, Sabine Fabriz
- **Year:** 2023 · **Venue:** Educational Psychology Review · **PDF version:** preprint
- **Category:** 03_Learning_Sciences (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1007/s10648-023-09718-4>
- **Evidence:** Established
- **About:** Meta-analysis of monitoring tools such as diaries and dashboards for self-regulated learning.
- **File:** [`Let-Learners-Monitor-the-Learning-Content-and-Their-Learning-Behavior-A-Meta-analysis-on-the-Effectiveness-of-Tools-to-Foster-Monitoring-Dignath.pdf`](03_Learning_Sciences/Let-Learners-Monitor-the-Learning-Content-and-Their-Learning-Behavior-A-Meta-analysis-on-the-Effectiveness-of-Tools-to-Foster-Monitoring-Dignath.pdf)

### Let's talk evidence – The case for combining inquiry-based and direct instruction

- **Authors:** Ton de Jong, Ard W. Lazonder, Clark A. Chinn, Frank Fischer, Janice D. Gobert, Cindy E. Hmelo-Silver, Kenneth R. Koedinger, Joseph S. Krajcik et al.
- **Year:** 2023 · **Venue:** Educational Research Review · **PDF version:** preprint
- **Category:** 03_Learning_Sciences (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1016/j.edurev.2023.100536>
- **Evidence:** Debated
- **About:** Argues for combining inquiry and direct instruction rather than choosing one.
- **File:** [`Lets-talk-evidence-The-case-for-combining-inquiry-based-and-direct-instruction-de-Jong.pdf`](03_Learning_Sciences/Lets-talk-evidence-The-case-for-combining-inquiry-based-and-direct-instruction-de-Jong.pdf)

### Measuring actual learning versus feeling of learning in response to being actively engaged in the classroom

- **Authors:** Louis Deslauriers, Logan S. McCarty, Kelly Miller, Kristina Callaghan, Greg Kestin
- **Year:** 2019 · **Venue:** Proceedings of the National Academy of Sciences
- **Category:** 03_Learning_Sciences (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1073/pnas.1821936116>
- **Evidence:** Established
- **About:** Harvard physics study (Kestin and Miller are co-authors): students learned more with active learning but felt they learned less.
- **File:** [`Measuring-actual-learning-versus-feeling-of-learning-in-response-to-being-actively-engaged-in-the-classroom-Deslauriers.pdf`](03_Learning_Sciences/Measuring-actual-learning-versus-feeling-of-learning-in-response-to-being-actively-engaged-in-the-classroom-Deslauriers.pdf)

### Meta-Analysis of Inquiry-Based Learning: Effects of Guidance

- **Authors:** Ard W. Lazonder, Ruth Harmsen
- **Year:** 2016 · **Venue:** Review of Educational Research
- **Category:** 03_Learning_Sciences
- **Source:** <https://doi.org/10.3102/0034654315627366>
- **Evidence:** Established
- **About:** Meta-analysis showing that guidance makes inquiry-based learning effective.
- **File:** [`Meta-Analysis-of-Inquiry-Based-Learning-Effects-of-Guidance-Lazonder.pdf`](03_Learning_Sciences/Meta-Analysis-of-Inquiry-Based-Learning-Effects-of-Guidance-Lazonder.pdf)

### Robust effects of the efficacy of explicit failure-driven scaffolding in problem-solving prior to instruction: A replication and extension

- **Authors:** Tanmay Sinha, Manu Kapur
- **Year:** 2021 · **Venue:** Learning and Instruction
- **Category:** 03_Learning_Sciences (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1016/j.learninstruc.2021.101488>
- **Evidence:** Preliminary
- **About:** Deliberately designing failure into problem solving improved transfer and reasoning quality.
- **File:** [`Robust-effects-of-the-efficacy-of-explicit-failure-driven-scaffolding-in-problem-solving-prior-to-instruction-A-replication-and-extension-Sinha.pdf`](03_Learning_Sciences/Robust-effects-of-the-efficacy-of-explicit-failure-driven-scaffolding-in-problem-solving-prior-to-instruction-A-replication-and-extension-Sinha.pdf)

### Self-regulated learning partially mediates the effect of self-regulated learning interventions on achievement in higher education: A meta-analysis

- **Authors:** Renée S. Jansen, Anouschka van Leeuwen, Jeroen J. H. M. Janssen, Suzanne Jak, Liesbeth Kester
- **Year:** 2019 · **Venue:** Educational Research Review
- **Category:** 03_Learning_Sciences (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1016/j.edurev.2019.100292>
- **Evidence:** Established
- **About:** Meta-analysis: self-regulation interventions raise achievement, only partly through measured self-regulation.
- **File:** [`Self-regulated-learning-partially-mediates-the-effect-of-self-regulated-learning-interventions-on-achievement-in-higher-education-A-meta-analysis-Jansen.pdf`](03_Learning_Sciences/Self-regulated-learning-partially-mediates-the-effect-of-self-regulated-learning-interventions-on-achievement-in-higher-education-A-meta-analysis-Jansen.pdf)

### Situated Cognition and the Culture of Learning

- **Authors:** John Seely Brown, Allan Collins, Paul Duguid
- **Year:** 1989 · **Venue:** Educational Researcher
- **Category:** 03_Learning_Sciences (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.3102/0013189x018001032>
- **Evidence:** Established
- **About:** Influential theory that knowledge is tied to the activity and context in which it is learned.
- **File:** [`Situated-Cognition-and-the-Culture-of-Learning-Brown.pdf`](03_Learning_Sciences/Situated-Cognition-and-the-Culture-of-Learning-Brown.pdf)

### The Effects of Problem-Based, Project-Based, and Case-Based Learning on Students’ Motivation: a Meta-Analysis

- **Authors:** Lisette Wijnia, Gera Noordzij, Lidia R. Arends, Remy M. J. P. Rikers, Sofie M. M. Loyens
- **Year:** 2024 · **Venue:** Educational Psychology Review
- **Category:** 03_Learning_Sciences (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1007/s10648-024-09864-3>
- **Evidence:** Established
- **About:** Meta-analysis: problem-, project- and case-based learning have a small positive effect on motivation.
- **File:** [`The-Effects-of-Problem-Based-Project-Based-and-Case-Based-Learning-on-Students-Motivation-a-Meta-Analysis-Wijnia.pdf`](03_Learning_Sciences/The-Effects-of-Problem-Based-Project-Based-and-Case-Based-Learning-on-Students-Motivation-a-Meta-Analysis-Wijnia.pdf)

### The Knowledge-Learning-Instruction Framework: Bridging the Science-Practice Chasm to Enhance Robust Student Learning

- **Authors:** Kenneth R. Koedinger, Albert T. Corbett, Charles A. Perfetti
- **Year:** 2012 · **Venue:** Cognitive Science · **PDF version:** preprint
- **Category:** 03_Learning_Sciences (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1111/j.1551-6709.2012.01245.x>
- **Evidence:** Established
- **About:** Framework linking kinds of knowledge to learning processes and instruction; useful for tutor design.
- **File:** [`The-Knowledge-Learning-Instruction-Framework-Bridging-the-Science-Practice-Chasm-to-Enhance-Robust-Student-Learning-Koedinger.pdf`](03_Learning_Sciences/The-Knowledge-Learning-Instruction-Framework-Bridging-the-Science-Practice-Chasm-to-Enhance-Robust-Student-Learning-Koedinger.pdf)

### Timing matters! Explaining between study phases enhances students’ learning

- **Authors:** Andreas Lachner, Iris Backfisch, Vincent Hoogerheide, Tamara van Gog, Alexander Renkl
- **Year:** 2020 · **Venue:** Journal of Educational Psychology · **PDF version:** preprint
- **Category:** 03_Learning_Sciences (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1037/edu0000396>
- **Evidence:** Preliminary
- **About:** Explaining between study phases beat explaining afterwards and beat written retrieval.
- **File:** [`Timing-matters-Explaining-between-study-phases-enhances-students-learning-Lachner.pdf`](03_Learning_Sciences/Timing-matters-Explaining-between-study-phases-enhances-students-learning-Lachner.pdf)

### When failure fails to be productive: probing the effectiveness of productive failure for learning beyond STEM domains

- **Authors:** Valentina Nachtigall, Katja Serova, Nikol Rummel
- **Year:** 2020 · **Venue:** Instructional Science · **PDF version:** preprint
- **Category:** 03_Learning_Sciences (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1007/s11251-020-09525-2>
- **Evidence:** Debated
- **About:** Productive failure did not beat direct instruction for social-science methods.
- **File:** [`When-failure-fails-to-be-productive-probing-the-effectiveness-of-productive-failure-for-learning-beyond-STEM-domains-Nachtigall.pdf`](03_Learning_Sciences/When-failure-fails-to-be-productive-probing-the-effectiveness-of-productive-failure-for-learning-beyond-STEM-domains-Nachtigall.pdf)


## 04 AI in Education (89)

### A Meta-Analysis of Moderators of the Effects of Technology-Enhanced Adaptive Learning on Primary and Secondary Students' Learning Outcomes

- **Authors:** Jingxian Wang, Dineke E.H. Tigelaar, Tong Ye, Wilfried F. Admiraal
- **Year:** 2025 · **Venue:** Journal of Computer Assisted Learning
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1002/jcal.70168>
- **Evidence:** Established
- **About:** Meta-analysis of what moderates the effects of adaptive learning technology.
- **File:** [`A-Meta-Analysis-of-Moderators-of-the-Effects-of-Technology-Enhanced-Adaptive-Learning-on-Primary-and-Secondary-Students-Learning-Outcomes-Wang.pdf`](04_AI_in_Education/A-Meta-Analysis-of-Moderators-of-the-Effects-of-Technology-Enhanced-Adaptive-Learning-on-Primary-and-Secondary-Students-Learning-Outcomes-Wang.pdf)

### A systematic review of AI-driven intelligent tutoring systems (ITS) in K-12 education

- **Authors:** Angélique Létourneau, Marion Deslandes Martineau, Patrick Charland, Alexander John Karran, Jared Boasen, Pierre-Majorique Léger
- **Year:** 2025 · **Venue:** npj Science of Learning · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1038/s41539-025-00320-7>
- **Evidence:** Established
- **About:** Systematic review of intelligent tutoring in K-12: mostly positive, weaker against other tutoring systems.
- **File:** [`A-systematic-review-of-AI-driven-intelligent-tutoring-systems-ITS-in-K-12-education-Letourneau.pdf`](04_AI_in_Education/A-systematic-review-of-AI-driven-intelligent-tutoring-systems-ITS-in-K-12-education-Letourneau.pdf)

### AI Agents and Education: Simulated Practice at Scale

- **Authors:** Ethan R. Mollick, Lilach Mollick, Natalie Bach, LJ Ciccarelli, Ben Przystanski, Daniel Ravipinto
- **Year:** 2024 · **Venue:** SSRN Electronic Journal · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.2139/ssrn.4871171>
- **Evidence:** Preliminary
- **About:** Design and prototype of multi-agent simulated practice with feedback; limited outcome evidence.
- **File:** [`AI-Agents-and-Education-Simulated-Practice-at-Scale-Mollick.pdf`](04_AI_in_Education/AI-Agents-and-Education-Simulated-Practice-at-Scale-Mollick.pdf)

### AI Assistance Reduces Persistence and Hurts Independent Performance

- **Authors:** Grace Liu, Brian Christian, Tsvetomira Dumbalska, Michiel A. Bakker, Rachit Dubey
- **Year:** 2026 · **PDF version:** accepted manuscript
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.52202/087202-0651>
- **Evidence:** Preliminary
- **About:** Randomised studies (N = 1,222): AI help raised immediate performance but reduced persistence and unaided performance.
- **File:** [`AI-Assistance-Reduces-Persistence-and-Hurts-Independent-Performance-Liu.pdf`](04_AI_in_Education/AI-Assistance-Reduces-Persistence-and-Hurts-Independent-Performance-Liu.pdf)

### AI Meets the Classroom: When Do Large Language Models Harm Learning?

- **Authors:** Matthias Lehmann, Philipp Benjamin Cornelius, Fabian J. Sting
- **Year:** 2024 · **Venue:** SSRN Electronic Journal · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.48550/arxiv.2409.09047>
- **Evidence:** Preliminary
- **About:** LLM use helps or harms learning depending on whether it complements or replaces effort.
- **File:** [`AI-Meets-the-Classroom-When-Do-Large-Language-Models-Harm-Learning-Lehmann.pdf`](04_AI_in_Education/AI-Meets-the-Classroom-When-Do-Large-Language-Models-Harm-Learning-Lehmann.pdf)

### AI Tools in Society: Impacts on Cognitive Offloading and the Future of Critical Thinking

- **Authors:** Michael Gerlich
- **Year:** 2025 · **Venue:** Societies
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.3390/soc15010006>
- **Evidence:** Debated
- **About:** Survey correlating AI use with lower critical thinking; cannot show causation.
- **File:** [`AI-Tools-in-Society-Impacts-on-Cognitive-Offloading-and-the-Future-of-Critical-Thinking-Gerlich.pdf`](04_AI_in_Education/AI-Tools-in-Society-Impacts-on-Cognitive-Offloading-and-the-Future-of-Critical-Thinking-Gerlich.pdf)

### AI tutoring can safely and effectively support students: An exploratory RCT in UK classrooms

- **Authors:** LearnLM Team, Eedi, :, Albert Wang, Aliya Rysbek, Andrea Huber, Anjali Nambiar, Anna Kenolty et al.
- **Year:** 2025 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.48550/arxiv.2512.23633>
- **Evidence:** Preliminary
- **About:** Exploratory RCT (N = 165): human-supervised LearnLM tutoring did at least as well as human tutors alone.
- **File:** [`AI-tutoring-can-safely-and-effectively-support-students-An-exploratory-RCT-in-UK-classrooms-LearnLM-Team.pdf`](04_AI_in_Education/AI-tutoring-can-safely-and-effectively-support-students-An-exploratory-RCT-in-UK-classrooms-LearnLM-Team.pdf)

### AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting

- **Authors:** Greg Kestin, Kelly Miller, Anna Klales, Timothy Milbourne, Gregorio Ponti
- **Year:** 2025 · **Venue:** Scientific Reports
- **Category:** 04_AI_in_Education (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1038/s41598-025-97652-6>
- **Evidence:** Preliminary
- **About:** MANDATORY PAPER 2. Crossover RCT, Harvard physics (N = 194): a purpose-built AI tutor beat in-class active learning in less time.
- **File:** [`AI-tutoring-outperforms-in-class-active-learning-an-RCT-introducing-a-novel-research-based-design-in-an-authentic-educational-setting-Kestin.pdf`](04_AI_in_Education/AI-tutoring-outperforms-in-class-active-learning-an-RCT-introducing-a-novel-research-based-design-in-an-authentic-educational-setting-Kestin.pdf)

### Automated Grading and Feedback Tools for Programming Education: A Systematic Review

- **Authors:** Marcus Messer, Neil C. C. Brown, Michael Kölling, Miaojing Shi
- **Year:** 2024 · **Venue:** ACM Transactions on Computing Education
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1145/3636515>
- **Evidence:** Established
- **About:** Systematic review of automated grading and feedback for programming.
- **File:** [`Automated-Grading-and-Feedback-Tools-for-Programming-Education-A-Systematic-Review-Messer.pdf`](04_AI_in_Education/Automated-Grading-and-Feedback-Tools-for-Programming-Education-A-Systematic-Review-Messer.pdf)

### Automating Human Tutor-Style Programming Feedback: Leveraging GPT-4 Tutor Model for Hint Generation and GPT-3.5 Student Model for Hint Validation

- **Authors:** Tung Phung, Victor-Alexandru Pădurean, Anjali Singh, Christopher A. Brooks, Jose Pablo Cambronero, Sumit Gulwani, Adish Kumar Singla, Gustavo Soares
- **Year:** 2024 · **Venue:** International Conference on Learning Analytics and Knowledge (LAK) · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1145/3636555.3636846>
- **Evidence:** Preliminary
- **About:** Uses a simulated student model to check hints before showing them.
- **File:** [`Automating-Human-Tutor-Style-Programming-Feedback-Leveraging-GPT-4-Tutor-Model-for-Hint-Generation-and-GPT-3-5-Student-Model-for-Hint-Validation-Phung.pdf`](04_AI_in_Education/Automating-Human-Tutor-Style-Programming-Feedback-Leveraging-GPT-4-Tutor-Model-for-Hint-Generation-and-GPT-3-5-Student-Model-for-Hint-Validation-Phung.pdf)

### AutoTutor and Family: A Review of 17 Years of Natural Language Tutoring

- **Authors:** Benjamin D. Nye, Arthur C. Graesser, Xiangen Hu
- **Year:** 2014 · **Venue:** International Journal of Artificial Intelligence in Education
- **Category:** 04_AI_in_Education (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1007/s40593-014-0029-5>
- **Evidence:** Established
- **About:** Seventeen years of dialogue tutoring research: direct precedent for LLM tutors.
- **File:** [`AutoTutor-and-Family-A-Review-of-17-Years-of-Natural-Language-Tutoring-Nye.pdf`](04_AI_in_Education/AutoTutor-and-Family-A-Review-of-17-Years-of-Natural-Language-Tutoring-Nye.pdf)

### AutoTutor meets Large Language Models: A Language Model Tutor with Rich Pedagogy and Guardrails

- **Authors:** Sankalan Pal Chowdhury, Vilém Zouhar, Mrinmaya Sachan
- **Year:** 2024 · **Venue:** ACM Conference on Learning @ Scale (L@S) · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2402.09216>
- **Evidence:** Preliminary
- **About:** Combines AutoTutor-style structure with an LLM for more controllable tutoring.
- **File:** [`AutoTutor-meets-Large-Language-Models-A-Language-Model-Tutor-with-Rich-Pedagogy-and-Guardrails-Chowdhury.pdf`](04_AI_in_Education/AutoTutor-meets-Large-Language-Models-A-Language-Model-Tutor-with-Rich-Pedagogy-and-Guardrails-Chowdhury.pdf)

### Beware of metacognitive laziness: Effects of generative artificial intelligence on learning motivation, processes, and performance

- **Authors:** Yizhou Fan, Luzhen Tang, Huixiao Le, Kejie Shen, Shufang Tan, Yueying Zhao, Yüan Shen, Xinyu Li et al.
- **Year:** 2024 · **Venue:** British Journal of Educational Technology · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1111/bjet.13544>
- **Evidence:** Preliminary
- **About:** ChatGPT improved essays but not knowledge or transfer; coined metacognitive laziness.
- **File:** [`Beware-of-metacognitive-laziness-Effects-of-generative-artificial-intelligence-on-learning-motivation-processes-and-performance-Fan.pdf`](04_AI_in_Education/Beware-of-metacognitive-laziness-Effects-of-generative-artificial-intelligence-on-learning-motivation-processes-and-performance-Fan.pdf)

### BIPED: Pedagogically Informed Tutoring System for ESL Education

- **Authors:** Soonwoo Kwon, So-Jung Kim, Minju Park, Seunghyun Lee, Kyuseok Kim
- **Year:** 2024 · **Venue:** Proceedings of the conference - Association for Computational Linguistics. Meeting · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2406.03486>
- **Evidence:** Preliminary
- **About:** Dataset and models for tutoring moves in English language teaching.
- **File:** [`BIPED-Pedagogically-Informed-Tutoring-System-for-ESL-Education-Kwon.pdf`](04_AI_in_Education/BIPED-Pedagogically-Informed-Tutoring-System-for-ESL-Education-Kwon.pdf)

### Breaking human dominance: Investigating learners' preferences for learning feedback from generative AI and human tutors

- **Authors:** Huixiao Le, Yüan Shen, Zijian Li, Mengyu Xia, Luzhen Tang, Xinyu Li, Jiyou Jia, Qiong Wang et al.
- **Year:** 2025 · **Venue:** British Journal of Educational Technology
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1111/bjet.13614>
- **Evidence:** Preliminary
- **About:** Learners preferred AI feedback more when it came through dialogue.
- **File:** [`Breaking-human-dominance-Investigating-learners-preferences-for-learning-feedback-from-generative-AI-and-human-tutors-Le.pdf`](04_AI_in_Education/Breaking-human-dominance-Investigating-learners-preferences-for-learning-feedback-from-generative-AI-and-human-tutors-Le.pdf)

### Bridging the Novice-Expert Gap via Models of Decision-Making: A Case Study on Remediating Math Mistakes

- **Authors:** Rose Wang, Qingyang Zhang, Carly D. Robinson, Susanna Loeb, Dorottya Demszky
- **Year:** 2024 · **Venue:** Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (NAACL-HLT)
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.18653/v1/2024.naacl-long.120>
- **Evidence:** Preliminary
- **About:** Models expert tutors' decisions so LLMs can fix maths mistakes better.
- **File:** [`Bridging-the-Novice-Expert-Gap-via-Models-of-Decision-Making-A-Case-Study-on-Remediating-Math-Mistakes-Wang.pdf`](04_AI_in_Education/Bridging-the-Novice-Expert-Gap-via-Models-of-Decision-Making-A-Case-Study-on-Remediating-Math-Mistakes-Wang.pdf)

### Can Automated Feedback Improve Teachers’ Uptake of Student Ideas? Evidence From a Randomized Controlled Trial in a Large-Scale Online Course

- **Authors:** Dorottya Demszky, Jing Liu, Heather C. Hill, Dan Jurafsky, Chris Piech
- **Year:** 2023 · **Venue:** Educational Evaluation and Policy Analysis
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.3102/01623737231169270>
- **Evidence:** Established
- **About:** RCT: automated feedback increased instructors' use of student ideas in an online course.
- **File:** [`Can-Automated-Feedback-Improve-Teachers-Uptake-of-Student-Ideas-Evidence-From-a-Randomized-Controlled-Trial-in-a-Large-Scale-Online-Course-Demszky.pdf`](04_AI_in_Education/Can-Automated-Feedback-Improve-Teachers-Uptake-of-Student-Ideas-Evidence-From-a-Randomized-Controlled-Trial-in-a-Large-Scale-Online-Course-Demszky.pdf)

### Can Large Language Models Match Tutoring System Adaptivity? A Benchmarking Study

- **Authors:** Conrad Borchers, Tianze Shou
- **Year:** 2025 · **Venue:** Lecture Notes in Computer Science · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2504.05570>
- **Evidence:** Preliminary
- **About:** Benchmark finding that LLM tutors adapt poorly to student state compared with established tutoring systems.
- **File:** [`Can-Large-Language-Models-Match-Tutoring-System-Adaptivity-A-Benchmarking-Study-Borchers.pdf`](04_AI_in_Education/Can-Large-Language-Models-Match-Tutoring-System-Adaptivity-A-Benchmarking-Study-Borchers.pdf)

### Can LLM-Simulated Practice and Feedback Upskill Human Counselors? A Randomized Study with 90+ Novice Counselors

- **Authors:** Ryan Louie, Raj Sanjay Shah, Ifdita Hasan Orney, Juan Pablo Pacheco, Emma Brunskill, Diyi Yang
- **Year:** 2026 · **Venue:** CHI Conference on Human Factors in Computing Systems · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1145/3772318.3791821>
- **Evidence:** Preliminary
- **About:** Randomised study: simulated practice improved counselling skill only when paired with AI feedback.
- **File:** [`Can-LLM-Simulated-Practice-and-Feedback-Upskill-Human-Counselors-A-Randomized-Study-with-90-Novice-Counselors-Louie.pdf`](04_AI_in_Education/Can-LLM-Simulated-Practice-and-Feedback-Upskill-Human-Counselors-A-Randomized-Study-with-90-Novice-Counselors-Louie.pdf)

### ChatGPT for good? On opportunities and challenges of large language models for education

- **Authors:** Enkelejda Kasneci, Kathrin Seßler, Stefan Küchemann, Maria Bannert, Daryna Dementieva, Frank Fischer, Urs Gasser, Georg Groh et al.
- **Year:** 2023 · **Venue:** Learning and Individual Differences · **PDF version:** accepted manuscript
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1016/j.lindif.2023.102274>
- **Evidence:** Debated
- **About:** Widely cited position paper on LLM opportunities and risks in education.
- **File:** [`ChatGPT-for-good-On-opportunities-and-challenges-of-large-language-models-for-education-Kasneci.pdf`](04_AI_in_Education/ChatGPT-for-good-On-opportunities-and-challenges-of-large-language-models-for-education-Kasneci.pdf)

### ChatGPT in Education: An Effect in Search of a Cause

- **Authors:** Joshua Weidlich, Dragan Gašević, Hendrik Drachsler, Paul A. Kirschner
- **Year:** 2025 · **Venue:** Journal of Computer Assisted Learning
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1111/jcal.70105>
- **Evidence:** Debated
- **About:** Argues that most ChatGPT achievement studies cannot support causal claims; a guide to reading this literature.
- **File:** [`ChatGPT-in-Education-An-Effect-in-Search-of-a-Cause-Weidlich.pdf`](04_AI_in_Education/ChatGPT-in-Education-An-Effect-in-Search-of-a-Cause-Weidlich.pdf)

### ChatGPT-generated help produces learning gains equivalent to human tutor-authored help on mathematics skills

- **Authors:** Zachary A. Pardos, Shreya Bhandari
- **Year:** 2024 · **Venue:** PLoS ONE
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1371/journal.pone.0304013>
- **Evidence:** Preliminary
- **About:** ChatGPT-written maths hints produced learning gains similar to human tutor-written help.
- **File:** [`ChatGPT-generated-help-produces-learning-gains-equivalent-to-human-tutor-authored-help-on-mathematics-skills-Pardos.pdf`](04_AI_in_Education/ChatGPT-generated-help-produces-learning-gains-equivalent-to-human-tutor-authored-help-on-mathematics-skills-Pardos.pdf)

### CLASS: A Design Framework for Building Intelligent Tutoring Systems Based on Learning Science principles

- **Authors:** Shashank Sonkar, Naiming Liu, Debshila Basu Mallick, Richard G. Baraniuk
- **Year:** 2023 · **Venue:** Findings of the Association for Computational Linguistics: EMNLP (Findings of EMNLP)
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.18653/v1/2023.findings-emnlp.130>
- **Evidence:** Preliminary
- **About:** Framework for building tutors from learning-science principles.
- **File:** [`CLASS-A-Design-Framework-for-Building-Intelligent-Tutoring-Systems-Based-on-Learning-Science-principles-Sonkar.pdf`](04_AI_in_Education/CLASS-A-Design-Framework-for-Building-Intelligent-Tutoring-Systems-Based-on-Learning-Science-principles-Sonkar.pdf)

### Coach not crutch: Evidence that AI can improve writing skill despite reducing effort

- **Authors:** Benjamín Lira, Todd Rogers, Daniel G. Goldstein, Lyle Ungar, Angela Lee Duckworth
- **Year:** 2025 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.48550/arxiv.2502.02880>
- **Evidence:** Preliminary
- **About:** Practising writing with AI examples improved later unaided writing.
- **File:** [`Coach-not-crutch-Evidence-that-AI-can-improve-writing-skill-despite-reducing-effort-Lira.pdf`](04_AI_in_Education/Coach-not-crutch-Evidence-that-AI-can-improve-writing-skill-despite-reducing-effort-Lira.pdf)

### CodeAid: Evaluating a Classroom Deployment of an LLM-based Programming Assistant that Balances Student and Educator Needs

- **Authors:** Majeed Kazemitabaar, Runlong Ye, X.-H. Wang, Austin Zachary Henley, Paul C. Denny, Michelle Craig, Tovi Grossman
- **Year:** 2024 · **Venue:** CHI Conference on Human Factors in Computing Systems · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1145/3613904.3642773>
- **Evidence:** Preliminary
- **About:** Classroom deployment of a programming assistant that helps without revealing solutions.
- **File:** [`CodeAid-Evaluating-a-Classroom-Deployment-of-an-LLM-based-Programming-Assistant-that-Balances-Student-and-Educator-Needs-Kazemitabaar.pdf`](04_AI_in_Education/CodeAid-Evaluating-a-Classroom-Deployment-of-an-LLM-based-Programming-Assistant-that-Balances-Student-and-Educator-Needs-Kazemitabaar.pdf)

### Cognitive ease at a cost: LLMs reduce mental effort but compromise depth in student scientific inquiry

- **Authors:** Matthias J. Stadler, Maria Bannert, Michael Sailer
- **Year:** 2024 · **Venue:** Computers in Human Behavior · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1016/j.chb.2024.108386>
- **Evidence:** Preliminary
- **About:** LLM use lowered mental effort but led to weaker reasoning than web search.
- **File:** [`Cognitive-ease-at-a-cost-LLMs-reduce-mental-effort-but-compromise-depth-in-student-scientific-inquiry-Stadler.pdf`](04_AI_in_Education/Cognitive-ease-at-a-cost-LLMs-reduce-mental-effort-but-compromise-depth-in-student-scientific-inquiry-Stadler.pdf)

### Cognitive Tutors: Lessons Learned

- **Authors:** John R. Anderson, Albert T. Corbett, Kenneth R. Koedinger, Ray Pelletier
- **Year:** 1995 · **Venue:** Journal of the Learning Sciences
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1207/s15327809jls0402_2>
- **Evidence:** Established
- **About:** Ten years of lessons from building ACT-based tutors that teach step by step; core design reference.
- **File:** [`Cognitive-Tutors-Lessons-Learned-Anderson.pdf`](04_AI_in_Education/Cognitive-Tutors-Lessons-Learned-Anderson.pdf)

### Comparing AI chatbot, tiered, and textual support in physics problem solving: Effects on cognitive load and affective-motivational outcomes

- **Authors:** Eleonore Becker, Johannes Wünsche, Joaquin Marc Veith, Johanna Schrader, Philipp Bitzenbauer
- **Year:** 2026 · **Venue:** Physical Review Physics Education Research · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1103/nvf1-zrq8>
- **Evidence:** Preliminary
- **About:** Compares chatbot, tiered and text support during physics problem solving.
- **File:** [`Comparing-AI-chatbot-tiered-and-textual-support-in-physics-problem-solving-Effects-on-cognitive-load-and-affective-motivational-outcomes-Becker.pdf`](04_AI_in_Education/Comparing-AI-chatbot-tiered-and-textual-support-in-physics-problem-solving-Effects-on-cognitive-load-and-affective-motivational-outcomes-Becker.pdf)

### Contrastive Explanations That Anticipate Human Misconceptions Can Improve Human Decision-Making Skills

- **Authors:** Zana Buçinca, Siddharth Swaroop, Amanda E. Paluch, Finale Doshi-Velez, Krzysztof Z. Gajos
- **Year:** 2025 · **Venue:** CHI Conference on Human Factors in Computing Systems · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1145/3706598.3713229>
- **Evidence:** Preliminary
- **About:** AI explanations that contrast with the user's likely misconception improved independent decision skill.
- **File:** [`Contrastive-Explanations-That-Anticipate-Human-Misconceptions-Can-Improve-Human-Decision-Making-Skills-Bucinca.pdf`](04_AI_in_Education/Contrastive-Explanations-That-Anticipate-Human-Misconceptions-Can-Improve-Human-Decision-Making-Skills-Bucinca.pdf)

### Deep Knowledge Tracing

- **Authors:** Chris Piech, Spencer, Jonathan, Jonathan Huang, Surya Ganguli, Mehran Sahami, Leonidas J. Guibas, Jascha Sohl-Dickstein
- **Year:** 2015 · **Venue:** neural information processing systems · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.1506.05908>
- **Evidence:** Established
- **About:** Introduced recurrent neural networks for modelling student knowledge.
- **File:** [`Deep-Knowledge-Tracing-Piech.pdf`](04_AI_in_Education/Deep-Knowledge-Tracing-Piech.pdf)

### Do LLM Tutors Actually Teach? A Process-Centered Synthesis of the Tutoring Loop

- **Authors:** Sayantan Adak, Rima Hazra, Koyel Mukherjee, Digbalay Bose, Somnath Banerjee
- **Year:** 2026 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2610.15692>
- **Evidence:** Preliminary
- **About:** Synthesis asking whether LLM tutors teach, organised by stage of the tutoring loop.
- **File:** [`Do-LLM-Tutors-Actually-Teach-A-Process-Centered-Synthesis-of-the-Tutoring-Loop-Adak.pdf`](04_AI_in_Education/Do-LLM-Tutors-Actually-Teach-A-Process-Centered-Synthesis-of-the-Tutoring-Loop-Adak.pdf)

### Does the Use of Generative AI Undermine Learning: A Randomized Controlled Trial

- **Authors:** Koichi Yano, Tae Okada, Masakazu Hojo, Mikito Masuda, Tomohiro Inoue, Shin Fukuda, Hirofumi Yamamura, Kanji Muramatsu
- **Year:** 2025 · **Venue:** OSF Preprints (OSF Preprints) · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.31219/osf.io/w3fr9_v1>
- **Evidence:** Preliminary
- **About:** Small Japanese RCT measuring learning 14 days after AI-permitted work.
- **File:** [`Does-the-Use-of-Generative-AI-Undermine-Learning-A-Randomized-Controlled-Trial-Yano.pdf`](04_AI_in_Education/Does-the-Use-of-Generative-AI-Undermine-Learning-A-Randomized-Controlled-Trial-Yano.pdf)

### EduAgent: Generative Student Agents in Learning

- **Authors:** Songlin Xu, Xinyu Zhang, Lianhui Qin
- **Year:** 2024 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2404.07963>
- **Evidence:** Preliminary
- **About:** LLM agents that simulate student learning behaviour using cognitive-science priors.
- **File:** [`EduAgent-Generative-Student-Agents-in-Learning-Xu.pdf`](04_AI_in_Education/EduAgent-Generative-Student-Agents-in-Learning-Xu.pdf)

### Effective and Scalable Math Support: Evidence on the Impact of an AI- Tutor on Math Achievement in Ghana

- **Authors:** Owen Henkel, Hannah Horne-Robinson, Nessie Kozhakhmetova, Amanda Lee
- **Year:** 2024 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.48550/arxiv.2402.09809>
- **Evidence:** Preliminary
- **About:** A WhatsApp maths tutor in Ghana gave an effect of 0.37 SD over eight months.
- **File:** [`Effective-and-Scalable-Math-Support-Evidence-on-the-Impact-of-an-AI-Tutor-on-Math-Achievement-in-Ghana-Henkel.pdf`](04_AI_in_Education/Effective-and-Scalable-Math-Support-Evidence-on-the-Impact-of-an-AI-Tutor-on-Math-Achievement-in-Ghana-Henkel.pdf)

### Effective learning with a personal AI tutor: A case study

- **Authors:** Ambroise Baillifard, Maxime Gabella, Pamela Banta Lavenex, Corinna S. Martarelli
- **Year:** 2024 · **Venue:** Education and Information Technologies · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1007/s10639-024-12888-5>
- **Evidence:** Preliminary
- **About:** Course deployment of a tutor built on retrieval, spacing and personalisation; observational.
- **File:** [`Effective-learning-with-a-personal-AI-tutor-A-case-study-Baillifard.pdf`](04_AI_in_Education/Effective-learning-with-a-personal-AI-tutor-A-case-study-Baillifard.pdf)

### Efficacy of adaptive e-learning for health professionals and students: a systematic review and meta-analysis

- **Authors:** Guillaume Fontaine, Sylvie Cossette, Marc-André Maheu-Cadotte, Tanya Mailhot, Marie-France Deschênes, Gabrielle Mathieu-Dupuis, José Côté, Marie-Pierre Gagnon et al.
- **Year:** 2019 · **Venue:** BMJ Open
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1136/bmjopen-2018-025252>
- **Evidence:** Established
- **About:** Meta-analysis of adaptive e-learning in health education, with stronger effects on skills than knowledge.
- **File:** [`Efficacy-of-adaptive-e-learning-for-health-professionals-and-students-a-systematic-review-and-meta-analysis-Fontaine.pdf`](04_AI_in_Education/Efficacy-of-adaptive-e-learning-for-health-professionals-and-students-a-systematic-review-and-meta-analysis-Fontaine.pdf)

### Experimental evidence of the effects of large language models versus web search on depth of learning

- **Authors:** Shiri Melumad, Jin Ho Yun
- **Year:** 2025 · **Venue:** PNAS Nexus
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1093/pnasnexus/pgaf316>
- **Evidence:** Preliminary
- **About:** Learning from LLM summaries produced shallower knowledge than web search.
- **File:** [`Experimental-evidence-of-the-effects-of-large-language-models-versus-web-search-on-depth-of-learning-Melumad.pdf`](04_AI_in_Education/Experimental-evidence-of-the-effects-of-large-language-models-versus-web-search-on-depth-of-learning-Melumad.pdf)

### Experimental Evidence on the Learning Impact of Generative AI

- **Authors:** Zara Contractor, Germán Reyes
- **Year:** 2026 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.48550/arxiv.2607.08849>
- **Evidence:** Preliminary
- **About:** Proctored experiment: AI access raised learning, but gains lasted only for students using it as a tutor.
- **File:** [`Experimental-Evidence-on-the-Learning-Impact-of-Generative-AI-Contractor.pdf`](04_AI_in_Education/Experimental-Evidence-on-the-Learning-Impact-of-Generative-AI-Contractor.pdf)

### From Chalkboards to Chatbots: Evaluating the Impact of Generative AI on Learning Outcomes in Nigeria

- **Authors:** Martin Elias De Simone, Federico Tiberti, Maria Barron Rodriguez, Federico Manolio, Wuraola Mosuro, Eliot Jolomi Dikoru
- **Year:** 2025 · **Venue:** World Bank, Washington, DC eBooks
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1596/1813-9450-11125>
- **Evidence:** Preliminary
- **About:** RCT of a six-week, teacher-guided GPT-4 after-school programme in Nigeria with substantial learning gains.
- **File:** [`From-Chalkboards-to-Chatbots-Evaluating-the-Impact-of-Generative-AI-on-Learning-Outcomes-in-Nigeria-De-Simone.pdf`](04_AI_in_Education/From-Chalkboards-to-Chatbots-Evaluating-the-Impact-of-Generative-AI-on-Learning-Outcomes-in-Nigeria-De-Simone.pdf)

### From MOOC to MAIC: Reimagine Online Teaching and Learning Through LLM-Driven Agents

- **Authors:** Ji-Fan Yu, Daniel Zhang-Li, Zhe-Yuan Zhang, Yucheng Wang, Hao-Xuan Li, Joy Jia Yin Lim, Zhan-Xin Hao, Shang-Qing Tu et al.
- **Year:** 2026 · **Venue:** Journal of Computer Science and Technology · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1007/s11390-025-6000-0>
- **Evidence:** Preliminary
- **About:** LLM multi-agent classroom deployed at scale, with teacher and classmate agents.
- **File:** [`From-MOOC-to-MAIC-Reimagine-Online-Teaching-and-Learning-Through-LLM-Driven-Agents-Yu.pdf`](04_AI_in_Education/From-MOOC-to-MAIC-Reimagine-Online-Teaching-and-Learning-Through-LLM-Driven-Agents-Yu.pdf)

### Generating High-Precision Feedback for Programming Syntax Errors using Large Language Models

- **Authors:** Tung Phung, Jose Pablo Cambronero, Sumit Gulwani, Tobias Kohn, Rupak Majumdar, Adish Kumar Singla, Gustavo Soares
- **Year:** 2023 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.48550/arxiv.2302.04662>
- **Evidence:** Preliminary
- **About:** LLM feedback on syntax errors with validation to control precision.
- **File:** [`Generating-High-Precision-Feedback-for-Programming-Syntax-Errors-using-Large-Language-Models-Phung.pdf`](04_AI_in_Education/Generating-High-Precision-Feedback-for-Programming-Syntax-Errors-using-Large-Language-Models-Phung.pdf)

### Generative AI in higher education: a meta-analysis of intellectual and social–emotional outcomes

- **Authors:** Chunai Liu, Lidong Xie, Gang Xu
- **Year:** 2026 · **Venue:** Frontiers in Psychology
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.3389/fpsyg.2026.1848745>
- **Evidence:** Debated
- **About:** Meta-analysis of generative AI in higher education; promising but heterogeneous evidence.
- **File:** [`Generative-AI-in-higher-education-a-meta-analysis-of-intellectual-and-social-emotional-outcomes-Liu.pdf`](04_AI_in_Education/Generative-AI-in-higher-education-a-meta-analysis-of-intellectual-and-social-emotional-outcomes-Liu.pdf)

### Generative AI without guardrails can harm learning: Evidence from high school mathematics

- **Authors:** Hamsa Bastani, Osbert Bastani, Alp Sungu, Haosen Ge, Özge Kabakcı, Rei Mariman
- **Year:** 2025 · **Venue:** Proceedings of the National Academy of Sciences
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1073/pnas.2422633122>
- **Evidence:** Established
- **About:** Field RCT with about 1,000 students: unguarded GPT-4 raised practice scores but lowered later unaided exam scores by 17%; guardrails largely removed the harm.
- **File:** [`Generative-AI-without-guardrails-can-harm-learning-Evidence-from-high-school-mathematics-Bastani.pdf`](04_AI_in_Education/Generative-AI-without-guardrails-can-harm-learning-Evidence-from-high-school-mathematics-Bastani.pdf)

### GPT-4 as a Homework Tutor Can Improve Student Engagement and Learning Outcomes

- **Authors:** Alessandro Vanzo, Sankalan Pal Chowdhury, Mrinmaya Sachan
- **Year:** 2025 · **Venue:** Proceedings of the conference - Association for Computational Linguistics. Meeting
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.18653/v1/2025.acl-long.1502>
- **Evidence:** Preliminary
- **About:** Classroom trial of GPT-4 homework tutoring with gains in learning and engagement.
- **File:** [`GPT-4-as-a-Homework-Tutor-Can-Improve-Student-Engagement-and-Learning-Outcomes-Vanzo.pdf`](04_AI_in_Education/GPT-4-as-a-Homework-Tutor-Can-Improve-Student-Engagement-and-Learning-Outcomes-Vanzo.pdf)

### GPTeach: Interactive TA Training with GPT-based Students

- **Authors:** Julia M. Markel, Steven G. Opferman, James A. Landay, Chris Piech
- **Year:** 2023 · **Venue:** ACM Conference on Learning @ Scale (L@S) · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1145/3573051.3593393>
- **Evidence:** Preliminary
- **About:** Simulated students let novice teachers practise safely.
- **File:** [`GPTeach-Interactive-TA-Training-with-GPT-based-Students-Markel.pdf`](04_AI_in_Education/GPTeach-Interactive-TA-Training-with-GPT-based-Students-Markel.pdf)

### How AI Impacts Skill Formation

- **Authors:** Judy Hanwen Shen, Alex Tamkin
- **Year:** 2026 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.48550/arxiv.2601.20245>
- **Evidence:** Preliminary
- **About:** Developers using AI scored lower on a mastery quiz; engaged patterns of use preserved learning.
- **File:** [`How-AI-Impacts-Skill-Formation-Shen.pdf`](04_AI_in_Education/How-AI-Impacts-Skill-Formation-Shen.pdf)

### How Real Is AI Tutoring? Comparing Simulated and Human Dialogues in One-on-One Instruction

- **Authors:** Ruijia Li, Yuan-Hao Jiang, Jiatong Wang, Bo Jiang
- **Year:** 2025 · **Venue:** International Conference on Computers in Education · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2509.01914>
- **Evidence:** Preliminary
- **About:** Real tutoring dialogues use richer moves than AI-simulated ones.
- **File:** [`How-Real-Is-AI-Tutoring-Comparing-Simulated-and-Human-Dialogues-in-One-on-One-Instruction-Li.pdf`](04_AI_in_Education/How-Real-Is-AI-Tutoring-Comparing-Simulated-and-Human-Dialogues-in-One-on-One-Instruction-Li.pdf)

### How Students Use AI Feedback Matters: Experimental Evidence on Physics Achievement and Autonomy

- **Authors:** Xusheng Dai, Zhaochun Wen, Jianxiao Jiang, Huiqin Liu, Yu Zhang
- **Year:** 2025 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2505.08672>
- **Evidence:** Preliminary
- **About:** Physics experiment: requiring AI feedback and leaving it on demand had different effects on achievement and autonomy.
- **File:** [`How-Students-Use-AI-Feedback-Matters-Experimental-Evidence-on-Physics-Achievement-and-Autonomy-Dai.pdf`](04_AI_in_Education/How-Students-Use-AI-Feedback-Matters-Experimental-Evidence-on-Physics-Achievement-and-Autonomy-Dai.pdf)

### Impact of AI assistance on student agency

- **Authors:** Ali Darvishi, Hassan Khosravi, Shazia Wasim Sadiq, Dragan Gašević, George Siemens
- **Year:** 2023 · **Venue:** Computers & Education
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1016/j.compedu.2023.104967>
- **Evidence:** Preliminary
- **About:** When AI prompts were removed, students' peer-feedback quality fell, suggesting reliance.
- **File:** [`Impact-of-AI-assistance-on-student-agency-Darvishi.pdf`](04_AI_in_Education/Impact-of-AI-assistance-on-student-agency-Darvishi.pdf)

### Intelligent Tutoring Goes To School in the Big City

- **Authors:** Kenneth R. Koedinger, John R. Anderson, William H. Hadley, Mary A. Mark
- **Year:** 1997 · **Venue:** International Journal of Artificial Intelligence in Education
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://telearn.hal.science/hal-00197383>
- **Evidence:** Established
- **About:** Landmark field evaluation of an intelligent algebra tutor in urban schools.
- **File:** [`Intelligent-Tutoring-Goes-To-School-in-the-Big-City-Koedinger.pdf`](04_AI_in_Education/Intelligent-Tutoring-Goes-To-School-in-the-Big-City-Koedinger.pdf)

### Large Language Models for Education: A survey and outlook

- **Authors:** Shen Wang, Tianlong Xu, Hang Li, Chaoli Zhang, Joleen Liang, Jiliang Tang, Philip S. Yu, Qingsong Wen
- **Year:** 2025 · **Venue:** IEEE Signal Processing Magazine · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2403.18105>
- **Evidence:** Preliminary
- **About:** Survey of LLM applications, datasets and risks in education.
- **File:** [`Large-Language-Models-for-Education-A-survey-and-outlook-Wang.pdf`](04_AI_in_Education/Large-Language-Models-for-Education-A-survey-and-outlook-Wang.pdf)

### LearnLM: Improving Gemini for Learning

- **Authors:** LearnLM Team, Abhinit Modi, Aditya Srikanth Veerubhotla, Aliya Rysbek, Andrea Huber, Brett Wiltshire, Brian Veprek, Daniel Gillick et al.
- **Year:** 2024 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2412.16429>
- **Evidence:** Preliminary
- **About:** Technical report on training LLMs to follow teaching instructions.
- **File:** [`LearnLM-Improving-Gemini-for-Learning-LearnLM-Team.pdf`](04_AI_in_Education/LearnLM-Improving-Gemini-for-Learning-LearnLM-Team.pdf)

### Less stress, better scores, same learning: The dissociation of performance and learning in AI-supported programming education

- **Authors:** Patrick Bassner, Ben Lenk-Ostendorf, Ramona Beinstingel, Tobias Wasner, Stephan Krusche
- **Year:** 2025 · **Venue:** Computers and Education: Artificial Intelligence
- **Category:** 04_AI_in_Education (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1016/j.caeai.2025.100537>
- **Evidence:** Preliminary
- **About:** Three-arm RCT (N = 275): AI raised programming scores without raising learning.
- **File:** [`Less-stress-better-scores-same-learning-The-dissociation-of-performance-and-learning-in-AI-supported-programming-education-Bassner.pdf`](04_AI_in_Education/Less-stress-better-scores-same-learning-The-dissociation-of-performance-and-learning-in-AI-supported-programming-education-Bassner.pdf)

### Leveraging LLM respondents for item evaluation: A psychometric analysis

- **Authors:** Yunting Liu, Shreya Bhandari, Zachary A. Pardos
- **Year:** 2025 · **Venue:** British Journal of Educational Technology · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1111/bjet.13570>
- **Evidence:** Preliminary
- **About:** Uses LLMs as stand-in test takers to screen question quality.
- **File:** [`Leveraging-LLM-respondents-for-item-evaluation-A-psychometric-analysis-Liu.pdf`](04_AI_in_Education/Leveraging-LLM-respondents-for-item-evaluation-A-psychometric-analysis-Liu.pdf)

### MathDial: A Dialogue Tutoring Dataset with Rich Pedagogical Properties Grounded in Math Reasoning Problems

- **Authors:** Jakub Mačina, Nico Daheim, Sankalan Pal Chowdhury, Tanmay Sinha, Manu Kapur, Iryna Gurevych, Mrinmaya Sachan
- **Year:** 2023 · **Venue:** Findings of the Association for Computational Linguistics: EMNLP (Findings of EMNLP)
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.18653/v1/2023.findings-emnlp.372>
- **Evidence:** Preliminary
- **About:** Teacher-LLM tutoring dataset for maths focused on guiding rather than telling.
- **File:** [`MathDial-A-Dialogue-Tutoring-Dataset-with-Rich-Pedagogical-Properties-Grounded-in-Math-Reasoning-Problems-Macina.pdf`](04_AI_in_Education/MathDial-A-Dialogue-Tutoring-Dataset-with-Rich-Pedagogical-Properties-Grounded-in-Math-Reasoning-Problems-Macina.pdf)

### Off-task behavior in the cognitive tutor classroom: when students "game the system"

- **Authors:** Ryan S. Baker, Albert T. Corbett, Kenneth R. Koedinger, Angela Z. Wagner
- **Year:** 2004 · **Venue:** CHI Conference on Human Factors in Computing Systems · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1145/985692.985741>
- **Evidence:** Established
- **About:** Gaming the system is linked to lower learning in tutoring software (correlational).
- **File:** [`Off-task-behavior-in-the-cognitive-tutor-classroom-when-students-game-the-system-Baker.pdf`](04_AI_in_Education/Off-task-behavior-in-the-cognitive-tutor-classroom-when-students-game-the-system-Baker.pdf)

### Online Mathematics Homework Increases Student Achievement

- **Authors:** Jeremy Roschelle, Mingyu Feng, Robert F. Murphy, Craig A. Mason
- **Year:** 2016 · **Venue:** AERA Open
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1177/2332858416673968>
- **Evidence:** Established
- **About:** RCT: ASSISTments online maths homework raised achievement.
- **File:** [`Online-Mathematics-Homework-Increases-Student-Achievement-Roschelle.pdf`](04_AI_in_Education/Online-Mathematics-Homework-Increases-Student-Achievement-Roschelle.pdf)

### Practical and ethical challenges of large language models in education: A systematic scoping review

- **Authors:** Lixiang Yan, Lele Sha, Linxuan Zhao, Yuheng Li, Roberto Martínez-Maldonado, Guanliang Chen, Xinyu Li, Yueqiao Jin et al.
- **Year:** 2023 · **Venue:** British Journal of Educational Technology · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1111/bjet.13370>
- **Evidence:** Established
- **About:** Scoping review of practical and ethical limits of LLMs in education.
- **File:** [`Practical-and-ethical-challenges-of-large-language-models-in-education-A-systematic-scoping-review-Yan.pdf`](04_AI_in_Education/Practical-and-ethical-challenges-of-large-language-models-in-education-A-systematic-scoping-review-Yan.pdf)

### Reflective Dialogue or Prompt Refinement? Effects of Tutor Scaffolding on Students’ Independent LLM Use for Programming

- **Authors:** Jérôme Brender, Laila El-Hamamsy, Kim Uittenhove, Aitor Pérez, Patrick Jermann, Francesco Mondada, Engin W. Bumbacher
- **Year:** 2026 · **Venue:** Lecture Notes in Computer Science · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.48550/arxiv.2607.03303>
- **Evidence:** Preliminary
- **About:** Socratic guidance improved students' later ability to learn with LLMs on their own.
- **File:** [`Reflective-Dialogue-or-Prompt-Refinement-Effects-of-Tutor-Scaffolding-on-Students-Independent-LLM-Use-for-Programming-Brender.pdf`](04_AI_in_Education/Reflective-Dialogue-or-Prompt-Refinement-Effects-of-Tutor-Scaffolding-on-Students-Independent-LLM-Use-for-Programming-Brender.pdf)

### Reinforcement learning tutor better supported lower performers in a math task

- **Authors:** Sherry Ruan, Allen Nie, William Steenbergen, Jiayu He, Jiequan Zhang, Meng Guo, Yao Liu, Kyle Dang Nguyen et al.
- **Year:** 2024 · **Venue:** Machine Learning · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1007/s10994-023-06423-9>
- **Evidence:** Preliminary
- **About:** A reinforcement-learning maths tutor helped the lowest-scoring children most.
- **File:** [`Reinforcement-learning-tutor-better-supported-lower-performers-in-a-math-task-Ruan.pdf`](04_AI_in_Education/Reinforcement-learning-tutor-better-supported-lower-performers-in-a-math-task-Ruan.pdf)

### Ruffle&Riley: Insights from Designing and Evaluating a Large Language Model-Based Conversational Tutoring System

- **Authors:** Robin Schmucker, Meng Fen Xia, Amos Azaria, Tom M. Mitchell
- **Year:** 2024 · **Venue:** Lecture Notes in Computer Science · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.48550/arxiv.2404.17460>
- **Evidence:** Preliminary
- **About:** LLM tutor in a learning-by-teaching format; no significant short-term gain over reading.
- **File:** [`Ruffle-Riley-Insights-from-Designing-and-Evaluating-a-Large-Language-Model-Based-Conversational-Tutoring-System-Schmucker.pdf`](04_AI_in_Education/Ruffle-Riley-Insights-from-Designing-and-Evaluating-a-Large-Language-Model-Based-Conversational-Tutoring-System-Schmucker.pdf)

### SafeTutors: Benchmarking Pedagogical Safety in AI Tutoring Systems

- **Authors:** Rima Hazra, Bikram Ghuku, Ilona Marchenko, Yaroslava Tokarieva, Sayan Layek, Somnath Banerjee, Julia Stoyanovich, Mykola Pechenizkiy
- **Year:** 2026 · **Venue:** Findings of the Association for Computational Linguistics: EMNLP (Findings of EMNLP) · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2603.17373>
- **Evidence:** Preliminary
- **About:** Benchmark of pedagogical harms: failures rise sharply across multi-turn tutoring.
- **File:** [`SafeTutors-Benchmarking-Pedagogical-Safety-in-AI-Tutoring-Systems-Hazra.pdf`](04_AI_in_Education/SafeTutors-Benchmarking-Pedagogical-Safety-in-AI-Tutoring-Systems-Hazra.pdf)

### Socratic wisdom in the age of AI: a comparative study of ChatGPT and human tutors in enhancing critical thinking skills

- **Authors:** Hoda Fakour, Moslem Imani
- **Year:** 2025 · **Venue:** Frontiers in Education
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.3389/feduc.2025.1528603>
- **Evidence:** Preliminary
- **About:** Compares ChatGPT and human tutors in Socratic questioning; perception-based measures.
- **File:** [`Socratic-wisdom-in-the-age-of-AI-a-comparative-study-of-ChatGPT-and-human-tutors-in-enhancing-critical-thinking-skills-Fakour.pdf`](04_AI_in_Education/Socratic-wisdom-in-the-age-of-AI-a-comparative-study-of-ChatGPT-and-human-tutors-in-enhancing-critical-thinking-skills-Fakour.pdf)

### Stepwise Verification and Remediation of Student Reasoning Errors with Large Language Model Tutors

- **Authors:** Nico Daheim, Jakub Mačina, Manu Kapur, Iryna Gurevych, Mrinmaya Sachan
- **Year:** 2024 · **Venue:** Conference on Empirical Methods in Natural Language Processing (EMNLP)
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.18653/v1/2024.emnlp-main.478>
- **Evidence:** Preliminary
- **About:** Verifying a student's reasoning step by step before replying improves tutor accuracy.
- **File:** [`Stepwise-Verification-and-Remediation-of-Student-Reasoning-Errors-with-Large-Language-Model-Tutors-Daheim.pdf`](04_AI_in_Education/Stepwise-Verification-and-Remediation-of-Student-Reasoning-Errors-with-Large-Language-Model-Tutors-Daheim.pdf)

### StudentBench: AI and human tutoring yield equivalent GRE learning gains

- **Authors:** Curtis G. Northcutt, Inaara Hasmani, Kevin Feng, Trevor Khangi, Andreas Lindhardt Plesner, Jonas Mueller
- **Year:** 2026 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2609.28470>
- **Evidence:** Preliminary
- **About:** GRE tutoring with 2,383 participants: AI and expert human tutoring were statistically equivalent.
- **File:** [`StudentBench-AI-and-human-tutoring-yield-equivalent-GRE-learning-gains-Northcutt.pdf`](04_AI_in_Education/StudentBench-AI-and-human-tutoring-yield-equivalent-GRE-learning-gains-Northcutt.pdf)

### Studying the effect of AI Code Generators on Supporting Novice Learners in Introductory Programming

- **Authors:** Majeed Kazemitabaar, Justin Chow, Carl Ka To, Barbara Jane Ericson, David Weintrop, Tovi Grossman
- **Year:** 2023 · **Venue:** CHI Conference on Human Factors in Computing Systems · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1145/3544548.3580919>
- **Evidence:** Preliminary
- **About:** Young novices with an AI code generator completed more without losing later manual coding skill.
- **File:** [`Studying-the-effect-of-AI-Code-Generators-on-Supporting-Novice-Learners-in-Introductory-Programming-Kazemitabaar.pdf`](04_AI_in_Education/Studying-the-effect-of-AI-Code-Generators-on-Supporting-Novice-Learners-in-Introductory-Programming-Kazemitabaar.pdf)

### Systematic review of research on artificial intelligence applications in higher education – where are the educators?

- **Authors:** Olaf Zawacki-Richter, Victoria I. Marín, Melissa Bond, Franziska Gouverneur
- **Year:** 2019 · **Venue:** International Journal of Educational Technology in Higher Education
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1186/s41239-019-0171-0>
- **Evidence:** Established
- **About:** Systematic review of AI in higher education that criticises weak links to pedagogy.
- **File:** [`Systematic-review-of-research-on-artificial-intelligence-applications-in-higher-education-where-are-the-educators-Zawacki-Richter.pdf`](04_AI_in_Education/Systematic-review-of-research-on-artificial-intelligence-applications-in-higher-education-where-are-the-educators-Zawacki-Richter.pdf)

### Teach AI How to Code: Using Large Language Models as Teachable Agents for Programming Education

- **Authors:** Hyoungwook Jin, Seong Hee Lee, Hyungyu Shin, Juho Kim
- **Year:** 2024 · **Venue:** CHI Conference on Human Factors in Computing Systems · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1145/3613904.3642349>
- **Evidence:** Preliminary
- **About:** Teachable agent that learns to code from students, promoting knowledge-building.
- **File:** [`Teach-AI-How-to-Code-Using-Large-Language-Models-as-Teachable-Agents-for-Programming-Education-Jin.pdf`](04_AI_in_Education/Teach-AI-How-to-Code-Using-Large-Language-Models-as-Teachable-Agents-for-Programming-Education-Jin.pdf)

### Teaching CS50 with AI: Leveraging Generative Artificial Intelligence in Computer Science Education

- **Authors:** Rongxin Liu, Carter Zenke, C. Liu, Andrew Holmes, Patrick Thornton, David J. Malan
- **Year:** 2024 · **Venue:** ACM Technical Symposium on Computer Science Education (SIGCSE)
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1145/3626252.3630938>
- **Evidence:** Preliminary
- **About:** Harvard CS50's guardrailed AI duck: design and course-scale deployment.
- **File:** [`Teaching-CS50-with-AI-Leveraging-Generative-Artificial-Intelligence-in-Computer-Science-Education-Liu.pdf`](04_AI_in_Education/Teaching-CS50-with-AI-Leveraging-Generative-Artificial-Intelligence-in-Computer-Science-Education-Liu.pdf)

### The AI Teacher Test: Measuring the Pedagogical Ability of Blender and GPT-3 in Educational Dialogues

- **Authors:** Anaïs Tack, Chris Piech
- **Year:** 2022 · **Venue:** Lirias · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2205.07540>
- **Evidence:** Preliminary
- **About:** Early test showing dialogue models fell well short of teachers in pedagogical ability.
- **File:** [`The-AI-Teacher-Test-Measuring-the-Pedagogical-Ability-of-Blender-and-GPT-3-in-Educational-Dialogues-Tack.pdf`](04_AI_in_Education/The-AI-Teacher-Test-Measuring-the-Pedagogical-Ability-of-Blender-and-GPT-3-in-Educational-Dialogues-Tack.pdf)

### The Assistance Dilemma: Learning to Teach via Multi-Turn Reinforcement Learning

- **Authors:** Jakub Mačina, Manu Kapur, Mrinmaya Sachan
- **Year:** 2026 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2610.06446>
- **Evidence:** Preliminary
- **About:** Trains tutors with multi-turn reinforcement learning and shows which teaching moves get lost.
- **File:** [`The-Assistance-Dilemma-Learning-to-Teach-via-Multi-Turn-Reinforcement-Learning-Macina.pdf`](04_AI_in_Education/The-Assistance-Dilemma-Learning-to-Teach-via-Multi-Turn-Reinforcement-Learning-Macina.pdf)

### The effectiveness of technology-supported personalised learning in low- and middle-income countries: A meta-analysis

- **Authors:** Louis Major, Gill Althia Francis, Maria Tsapali
- **Year:** 2021 · **Venue:** British Journal of Educational Technology · **PDF version:** accepted manuscript
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1111/bjet.13116>
- **Evidence:** Established
- **About:** Meta-analysis of 16 RCTs in low- and middle-income countries: personalised technology gave a modest positive effect.
- **File:** [`The-effectiveness-of-technology-supported-personalised-learning-in-low-and-middle-income-countries-A-meta-analysis-Major.pdf`](04_AI_in_Education/The-effectiveness-of-technology-supported-personalised-learning-in-low-and-middle-income-countries-A-meta-analysis-Major.pdf)

### The Effects of Course-integrated AI Tutoring on Student Performance and Engagement: A Randomized University Trial

- **Authors:** Jing Liu, Tracy Morrison Sweet, Marty Haoyuan Chen, Jonathan Engelberg, Megan C. Masters, Martyn Clark, Axel Persaud, Alia K. Lancaster et al.
- **Year:** 2026 · **Venue:** SSRN Electronic Journal
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.2139/ssrn.7546479>
- **Evidence:** Preliminary
- **About:** RCT with 2,379 undergraduates: access to a course-integrated AI tutor lowered final grades by 0.37 SD.
- **File:** [`The-Effects-of-Course-integrated-AI-Tutoring-on-Student-Performance-and-Engagement-A-Randomized-University-Trial-Liu.pdf`](04_AI_in_Education/The-Effects-of-Course-integrated-AI-Tutoring-on-Student-Performance-and-Engagement-A-Randomized-University-Trial-Liu.pdf)

### The GPT Surprise: Offering Large Language Model Chat in a Massive Coding Class Reduced Engagement But May Increase Adopters' Exam Performances

- **Authors:** Allen Nie, Yash Chandak, Miroslav Suzara, Ali Malik, Juliette Woodrow, Matt Peng, Mehran Sahami, Emma Brunskill et al.
- **Year:** 2025 · **Venue:** ACM Conference on Learning @ Scale (L@S) · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.31219/osf.io/qy8zd>
- **Evidence:** Preliminary
- **About:** Large coding course: offering GPT-4 lowered engagement on average but was associated with better exam scores among adopters.
- **File:** [`The-GPT-Surprise-Offering-Large-Language-Model-Chat-in-a-Massive-Coding-Class-Reduced-Engagement-But-May-Increase-Adopters-Exam-Performances-Nie.pdf`](04_AI_in_Education/The-GPT-Surprise-Offering-Large-Language-Model-Chat-in-a-Massive-Coding-Class-Reduced-Engagement-But-May-Increase-Adopters-Exam-Performances-Nie.pdf)

### The Impact of Generative AI on Critical Thinking: Self-Reported Reductions in Cognitive Effort and Confidence Effects From a Survey of Knowledge Workers

- **Authors:** Hao-Ping Lee, Advait Sarkar, Lev Tankelevitch, Ian Drosos, Sean Rintel, Richard Banks, Nicholas Wilson
- **Year:** 2025 · **Venue:** CHI Conference on Human Factors in Computing Systems
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1145/3706598.3713778>
- **Evidence:** Preliminary
- **About:** Survey of 319 knowledge workers: more confidence in AI went with less reported critical thinking (self-report).
- **File:** [`The-Impact-of-Generative-AI-on-Critical-Thinking-Self-Reported-Reductions-in-Cognitive-Effort-and-Confidence-Effects-From-a-Survey-of-Knowledge-Workers-Lee.pdf`](04_AI_in_Education/The-Impact-of-Generative-AI-on-Critical-Thinking-Self-Reported-Reductions-in-Cognitive-Effort-and-Confidence-Effects-From-a-Survey-of-Knowledge-Workers-Lee.pdf)

### The learner who does not learn: when optimizing a pedagogical metric degrades LLM tutoring

- **Authors:** Daniel Domínguez Figaredo, Rafael Fernández De la Cruz
- **Year:** 2026 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2610.12125>
- **Evidence:** Preliminary
- **About:** Optimising a tutor on a teaching metric can make the tutoring worse, a warning for reward design.
- **File:** [`The-learner-who-does-not-learn-when-optimizing-a-pedagogical-metric-degrades-LLM-tutoring-Figaredo.pdf`](04_AI_in_Education/The-learner-who-does-not-learn-when-optimizing-a-pedagogical-metric-degrades-LLM-tutoring-Figaredo.pdf)

### The Memory Paradox: Why Our Brains Need Knowledge in an Age of AI

- **Authors:** Barbara Ann Oakley, Michael Johnston, Ken-Zen Chen, Eulho Jung, Terrence J. Sejnowski A B
- **Year:** 2026 · **Venue:** Springer eBooks · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 01_Educational_Neuroscience)
- **Source:** <https://doi.org/10.1007/978-3-032-11814-1_22>
- **Evidence:** Debated
- **About:** Theoretical chapter: offloading memory to AI may weaken the knowledge needed for expertise.
- **File:** [`The-Memory-Paradox-Why-Our-Brains-Need-Knowledge-in-an-Age-of-AI-Oakley.pdf`](04_AI_in_Education/The-Memory-Paradox-Why-Our-Brains-Need-Knowledge-in-an-Age-of-AI-Oakley.pdf)

### The Widening Gap: The Benefits and Harms of Generative AI for Novice Programmers

- **Authors:** James E. Prather, Brent N. Reeves, Juho Leinonen, Stephen MacNeil, Arisoa S. Randrianasolo, Brett A. Becker, Bailey Kimmel, Jared Wright et al.
- **Year:** 2024 · **Venue:** ACM Conference on International Computing Education Research (ICER) · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1145/3632620.3671116>
- **Evidence:** Preliminary
- **About:** Eye-tracking study: generative AI sped up strong novices but gave weaker ones an illusion of competence.
- **File:** [`The-Widening-Gap-The-Benefits-and-Harms-of-Generative-AI-for-Novice-Programmers-Prather.pdf`](04_AI_in_Education/The-Widening-Gap-The-Benefits-and-Harms-of-Generative-AI-for-Novice-Programmers-Prather.pdf)

### Towards Responsible Development of Generative AI for Education: An Evaluation-Driven Approach

- **Authors:** Irina Jurenka, Markus Kunesch, Kevin R. McKee, Daniel Gillick, Shaojian Zhu, Sara Wiltberger, Shubham Milind Phal, Katherine L. Hermann et al.
- **Year:** 2024 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2407.12687>
- **Evidence:** Preliminary
- **About:** How Google defined and evaluated pedagogical quality in LLM tutors.
- **File:** [`Towards-Responsible-Development-of-Generative-AI-for-Education-An-Evaluation-Driven-Approach-Jurenka.pdf`](04_AI_in_Education/Towards-Responsible-Development-of-Generative-AI-for-Education-An-Evaluation-Driven-Approach-Jurenka.pdf)

### Towards the Pedagogical Steering of Large Language Models for Tutoring: A Case Study with Modeling Productive Failure

- **Authors:** Romain Puech, Jakub Mačina, Julia Chatain, Mrinmaya Sachan, Manu Kapur
- **Year:** 2025 · **Venue:** Findings of the Association for Computational Linguistics: ACL (Findings of ACL) · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.48550/arxiv.2410.03781>
- **Evidence:** Preliminary
- **About:** Steers an LLM to follow productive failure instead of giving answers; small field test.
- **File:** [`Towards-the-Pedagogical-Steering-of-Large-Language-Models-for-Tutoring-A-Case-Study-with-Modeling-Productive-Failure-Puech.pdf`](04_AI_in_Education/Towards-the-Pedagogical-Steering-of-Large-Language-Models-for-Tutoring-A-Case-Study-with-Modeling-Productive-Failure-Puech.pdf)

### Training LLM-Based Tutors to Improve Student Learning Outcomes in Dialogues

- **Authors:** Alexander Scarlatos, N.-S. Liu, Jaewook Lee, Richard G. Baraniuk, Andrew S. Lan
- **Year:** 2025 · **Venue:** Lecture Notes in Computer Science · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1007/978-3-031-98414-3_18>
- **Evidence:** Preliminary
- **About:** Trains tutors on predicted student success rather than on sounding helpful.
- **File:** [`Training-LLM-Based-Tutors-to-Improve-Student-Learning-Outcomes-in-Dialogues-Scarlatos.pdf`](04_AI_in_Education/Training-LLM-Based-Tutors-to-Improve-Student-Learning-Outcomes-in-Dialogues-Scarlatos.pdf)

### Tutor CoPilot: A Human-AI Approach for Scaling Real-Time Expertise

- **Authors:** Rose Wang, Ana Trindade Ribeiro, Carly D. Robinson, Susanna Loeb, Dorottya Demszky
- **Year:** 2024 · **Venue:** Research Square · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.21203/rs.3.rs-5363154/v1>
- **Evidence:** Preliminary
- **About:** RCT of AI support for human tutors: topic mastery rose 4 points, and 9 for students of weaker tutors.
- **File:** [`Tutor-CoPilot-A-Human-AI-Approach-for-Scaling-Real-Time-Expertise-Wang.pdf`](04_AI_in_Education/Tutor-CoPilot-A-Human-AI-Approach-for-Scaling-Real-Time-Expertise-Wang.pdf)

### TutorBench: A Benchmark To Assess Tutoring Capabilities Of Large Language Models

- **Authors:** Rakshith Sharma Srinivasa, Zora Che, Chen Bo Calvin Zhang, Diego Mares, Ernesto Hernandez, Jayeon Park, Dean Lee, Guillermo Mangialardi et al.
- **Year:** 2025 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2510.02663>
- **Evidence:** Preliminary
- **About:** Benchmark of LLM tutoring ability across explanation, feedback and active learning.
- **File:** [`TutorBench-A-Benchmark-To-Assess-Tutoring-Capabilities-Of-Large-Language-Models-Srinivasa.pdf`](04_AI_in_Education/TutorBench-A-Benchmark-To-Assess-Tutoring-Capabilities-Of-Large-Language-Models-Srinivasa.pdf)

### TutorGym: A Testbed for Evaluating AI Agents as Tutors and Students

- **Authors:** Daniel Weitekamp, Momin N. Siddiqui, Christopher J. MacLellan
- **Year:** 2025 · **Venue:** Lecture Notes in Computer Science · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1007/978-3-031-98420-4_26>
- **Evidence:** Preliminary
- **About:** Tests AI agents as tutors and students inside existing tutoring systems.
- **File:** [`TutorGym-A-Testbed-for-Evaluating-AI-Agents-as-Tutors-and-Students-Weitekamp.pdf`](04_AI_in_Education/TutorGym-A-Testbed-for-Evaluating-AI-Agents-as-Tutors-and-Students-Weitekamp.pdf)

### Unifying AI Tutor Evaluation: An Evaluation Taxonomy for Pedagogical Ability Assessment of LLM-Powered AI Tutors

- **Authors:** Kaushal Kumar Maurya, KV Aditya Srivatsa, Kseniia Petukhova, Ekaterina Kochmar
- **Year:** 2025 · **Venue:** Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (NAACL-HLT) · **PDF version:** preprint
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.48550/arxiv.2412.09416>
- **Evidence:** Preliminary
- **About:** Eight-dimension taxonomy for evaluating AI tutors.
- **File:** [`Unifying-AI-Tutor-Evaluation-An-Evaluation-Taxonomy-for-Pedagogical-Ability-Assessment-of-LLM-Powered-AI-Tutors-Maurya.pdf`](04_AI_in_Education/Unifying-AI-Tutor-Evaluation-An-Evaluation-Taxonomy-for-Pedagogical-Ability-Assessment-of-LLM-Powered-AI-Tutors-Maurya.pdf)

### Unreflected Acceptance – Investigating the Negative Consequences of ChatGPT-Assisted Problem Solving in Physics Education

- **Authors:** Lars Krupp, Steffen Steinert, Maximilian Kiefer-Emmanouilidis, Karina E. Avila, Paul Lukowicz, Jochen Kühn, Stefan Küchemann, Jakob Karolus
- **Year:** 2024 · **Venue:** Frontiers in artificial intelligence and applications · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.3233/faia240195>
- **Evidence:** Preliminary
- **About:** Physics students using ChatGPT copied more and reflected less than those using a search engine.
- **File:** [`Unreflected-Acceptance-Investigating-the-Negative-Consequences-of-ChatGPT-Assisted-Problem-Solving-in-Physics-Education-Krupp.pdf`](04_AI_in_Education/Unreflected-Acceptance-Investigating-the-Negative-Consequences-of-ChatGPT-Assisted-Problem-Solving-in-Physics-Education-Krupp.pdf)

### Using ChatGPT-generated prequestions to improve memory and text comprehension

- **Authors:** Steven C. Pan, Judith Schweppe, Andy Z. J. Teo, Alyssa Indrajaya, Niklas Wenzel
- **Year:** 2026 · **Venue:** Journal of Applied Research in Memory and Cognition · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1037/mac0000254>
- **Evidence:** Preliminary
- **About:** AI-written prequestions improved memory for texts comparably to human-written ones.
- **File:** [`Using-ChatGPT-generated-prequestions-to-improve-memory-and-text-comprehension-Pan.pdf`](04_AI_in_Education/Using-ChatGPT-generated-prequestions-to-improve-memory-and-text-comprehension-Pan.pdf)

### What if the devil is my guardian angel: ChatGPT as a case study of using chatbots in education

- **Authors:** Ahmed Tlili, Boulus Shehata, Michael Agyemang Adarkwah, Aras Bozkurt, Daniel Thomas Hickey, Ronghuai Huang, Brighter Agyemang
- **Year:** 2023 · **Venue:** Smart Learning Environments
- **Category:** 04_AI_in_Education
- **Source:** <https://doi.org/10.1186/s40561-023-00237-x>
- **Evidence:** Debated
- **About:** Early case study of ChatGPT in education.
- **File:** [`What-if-the-devil-is-my-guardian-angel-ChatGPT-as-a-case-study-of-using-chatbots-in-education-Tlili.pdf`](04_AI_in_Education/What-if-the-devil-is-my-guardian-angel-ChatGPT-as-a-case-study-of-using-chatbots-in-education-Tlili.pdf)

### Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant for Essay Writing Task

- **Authors:** Nataliya Kosmyna, Eugene Hauptmann, Ye Yuan, Jessica Situ, Xian-Hao Liao, Ashly Vivian Beresnitzky, Iris Braunstein, Pattie Maes
- **Year:** 2025 · **Venue:** arXiv · **PDF version:** preprint
- **Category:** 04_AI_in_Education (also: 01_Educational_Neuroscience)
- **Source:** <https://doi.org/10.48550/arxiv.2506.08872>
- **Evidence:** Debated
- **About:** EEG during essay writing: LLM users showed weaker connectivity; small sample, preprint, widely over-interpreted.
- **File:** [`Your-Brain-on-ChatGPT-Accumulation-of-Cognitive-Debt-when-Using-an-AI-Assistant-for-Essay-Writing-Task-Kosmyna.pdf`](04_AI_in_Education/Your-Brain-on-ChatGPT-Accumulation-of-Cognitive-Debt-when-Using-an-AI-Assistant-for-Essay-Writing-Task-Kosmyna.pdf)


## 05 Transfer of Learning (41)

### Changes in semantic memory structure support successful problem-solving and analogical transfer

- **Authors:** Théophile Bieth, Yoed Nissan Kenett, Marcela Ovando-Tellez, Alizée Lopez-Persem, Célia Lacaux, Marie Scuccimarra, Inès Maye, Jade Sénéchal et al.
- **Year:** 2024 · **Venue:** Communications Psychology
- **Category:** 05_Transfer_of_Learning (also: 01_Educational_Neuroscience)
- **Source:** <https://doi.org/10.1038/s44271-024-00100-w>
- **Evidence:** Preliminary
- **About:** Solving problems reorganises semantic memory, which relates to analogical transfer.
- **File:** [`Changes-in-semantic-memory-structure-support-successful-problem-solving-and-analogical-transfer-Bieth.pdf`](05_Transfer_of_Learning/Changes-in-semantic-memory-structure-support-successful-problem-solving-and-analogical-transfer-Bieth.pdf)

### Chess Training and Mathematical Problem-Solving: The Role of Teaching Heuristics in Transfer of Learning

- **Authors:** Giovanni Sala, Roberto Trinchero
- **Year:** 2016 · **Venue:** Eurasia Journal of Mathematics, Science and Technology Education
- **Category:** 05_Transfer_of_Learning (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.12973/eurasia.2016.1255a>
- **Evidence:** Debated
- **About:** Chess training helped maths mainly when problem-solving heuristics were taught.
- **File:** [`Chess-Training-and-Mathematical-Problem-Solving-The-Role-of-Teaching-Heuristics-in-Transfer-of-Learning-Sala.pdf`](05_Transfer_of_Learning/Chess-Training-and-Mathematical-Problem-Solving-The-Role-of-Teaching-Heuristics-in-Transfer-of-Learning-Sala.pdf)

### Children’s arithmetic skills do not transfer between applied and academic mathematics

- **Authors:** Abhijit Banerjee, Swati Bhattacharjee, Raghabendra Chattopadhyay, Esther Duflo, Alejandro Ganimian, Kailash Rajah, Elizabeth S. Spelke
- **Year:** 2025 · **Venue:** Nature
- **Category:** 05_Transfer_of_Learning (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1038/s41586-024-08502-w>
- **Evidence:** Established
- **About:** Working children in India mastered market arithmetic but not school arithmetic, and the reverse, a striking transfer failure.
- **File:** [`Childrens-arithmetic-skills-do-not-transfer-between-applied-and-academic-mathematics-Banerjee.pdf`](05_Transfer_of_Learning/Childrens-arithmetic-skills-do-not-transfer-between-applied-and-academic-mathematics-Banerjee.pdf)

### Cognitive and academic benefits of music training with children: A multilevel meta-analysis

- **Authors:** Giovanni Sala, Fernand R. Gobet
- **Year:** 2020 · **Venue:** Memory & Cognition
- **Category:** 05_Transfer_of_Learning (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.3758/s13421-020-01060-2>
- **Evidence:** Established
- **About:** Meta-analysis: music training shows no reliable general cognitive or academic benefit in well-controlled studies.
- **File:** [`Cognitive-and-academic-benefits-of-music-training-with-children-A-multilevel-meta-analysis-Sala.pdf`](05_Transfer_of_Learning/Cognitive-and-academic-benefits-of-music-training-with-children-A-multilevel-meta-analysis-Sala.pdf)

### Cognitive Training: A Field in Search of a Phenomenon

- **Authors:** Fernand R. Gobet, Giovanni Sala
- **Year:** 2022 · **Venue:** Perspectives on Psychological Science
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1177/17456916221091830>
- **Evidence:** Established
- **About:** Critical review: far transfer from cognitive training is unlikely, so effort should go elsewhere.
- **File:** [`Cognitive-Training-A-Field-in-Search-of-a-Phenomenon-Gobet.pdf`](05_Transfer_of_Learning/Cognitive-Training-A-Field-in-Search-of-a-Phenomenon-Gobet.pdf)

### Does Far Transfer Exist? Negative Evidence From Chess, Music, and Working Memory Training

- **Authors:** Giovanni Sala, Fernand R. Gobet
- **Year:** 2017 · **Venue:** Current Directions in Psychological Science · **PDF version:** accepted manuscript
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1177/0963721417712760>
- **Evidence:** Established
- **About:** Chess, music and working-memory training show little far transfer once controls are adequate.
- **File:** [`Does-Far-Transfer-Exist-Negative-Evidence-From-Chess-Music-and-Working-Memory-Training-Sala.pdf`](05_Transfer_of_Learning/Does-Far-Transfer-Exist-Negative-Evidence-From-Chess-Music-and-Working-Memory-Training-Sala.pdf)

### Does interleaved practice enhance foreign language learning? The effects of training schedule on Spanish verb conjugation skills

- **Authors:** Steven C. Pan, Jahan Tajran, Jarrett T. Lovelett, Jessica Osuna, Timothy Charles Rickard
- **Year:** 2019 · **Venue:** Journal of Educational Psychology · **PDF version:** preprint
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1037/edu0000336>
- **Evidence:** Preliminary
- **About:** Interleaved verb training needed multiple sessions to pay off.
- **File:** [`Does-interleaved-practice-enhance-foreign-language-learning-The-effects-of-training-schedule-on-Spanish-verb-conjugation-skills-Pan.pdf`](05_Transfer_of_Learning/Does-interleaved-practice-enhance-foreign-language-learning-The-effects-of-training-schedule-on-Spanish-verb-conjugation-skills-Pan.pdf)

### Evidence and Theory for why the Best Example-Problem Ratio To Optimize Learning Gain Depends on Knowledge Content

- **Authors:** Napol Rachatasumrit, Kenneth R. Koedinger, Paulo F. Carvalho
- **Year:** 2025 · **Venue:** International Journal of Artificial Intelligence in Education · **PDF version:** preprint
- **Category:** 05_Transfer_of_Learning (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1007/s40593-025-00511-8>
- **Evidence:** Preliminary
- **About:** Best mix of examples and practice depends on whether the goal is facts or general skills.
- **File:** [`Evidence-and-Theory-for-why-the-Best-Example-Problem-Ratio-To-Optimize-Learning-Gain-Depends-on-Knowledge-Content-Rachatasumrit.pdf`](05_Transfer_of_Learning/Evidence-and-Theory-for-why-the-Best-Example-Problem-Ratio-To-Optimize-Learning-Gain-Depends-on-Knowledge-Content-Rachatasumrit.pdf)

### Examining the benefits of spaced retrieval practice on transfer and the student experience in the classroom

- **Authors:** Varun Ramgopal, Greta M. Fastrich, Philip Anthony Higham, Ariana Modirrousta-Galian, Mansi Pattni, Rosalind Potts, Tina Seabrooke
- **Year:** 2026 · **Venue:** Memory · **PDF version:** preprint
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1080/09658211.2026.2733327>
- **Evidence:** Preliminary
- **About:** Tests spaced retrieval on transfer and on motivation and anxiety; transfer results were mixed.
- **File:** [`Examining-the-benefits-of-spaced-retrieval-practice-on-transfer-and-the-student-experience-in-the-classroom-Ramgopal.pdf`](05_Transfer_of_Learning/Examining-the-benefits-of-spaced-retrieval-practice-on-transfer-and-the-student-experience-in-the-classroom-Ramgopal.pdf)

### Explanation feedback is better than correct answer feedback for promoting transfer of learning

- **Authors:** Andrew C. Butler, Namrata R. Godbole, Elizabeth J. Marsh
- **Year:** 2013 · **Venue:** Journal of Educational Psychology
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1037/a0031026>
- **Evidence:** Preliminary
- **About:** Butler and Marsh follow-up: explaining answers, not just giving them, improved transfer to new inference questions.
- **File:** [`Explanation-feedback-is-better-than-correct-answer-feedback-for-promoting-transfer-of-learning-Butler.pdf`](05_Transfer_of_Learning/Explanation-feedback-is-better-than-correct-answer-feedback-for-promoting-transfer-of-learning-Butler.pdf)

### Far transfer of retrieval-practice benefits: rule-based learning as the underlying mechanism

- **Authors:** Bertram Opitz, Veit Kubik
- **Year:** 2024 · **Venue:** Cognitive Research: Principles and Implications
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1186/s41235-024-00598-y>
- **Evidence:** Preliminary
- **About:** Retrieval practice of grammar transferred far because learners acquired the underlying rules.
- **File:** [`Far-transfer-of-retrieval-practice-benefits-rule-based-learning-as-the-underlying-mechanism-Opitz.pdf`](05_Transfer_of_Learning/Far-transfer-of-retrieval-practice-benefits-rule-based-learning-as-the-underlying-mechanism-Opitz.pdf)

### Gaining Mathematical Understanding: The Effects of Creative Mathematical Reasoning and Cognitive Proficiency

- **Authors:** Bert Jonsson, Carina Granberg, Johan Lithner
- **Year:** 2020 · **Venue:** Frontiers in Psychology
- **Category:** 05_Transfer_of_Learning (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.3389/fpsyg.2020.574366>
- **Evidence:** Preliminary
- **About:** Creating one's own solution method beat practising a given algorithm on later tests.
- **File:** [`Gaining-Mathematical-Understanding-The-Effects-of-Creative-Mathematical-Reasoning-and-Cognitive-Proficiency-Jonsson.pdf`](05_Transfer_of_Learning/Gaining-Mathematical-Understanding-The-Effects-of-Creative-Mathematical-Reasoning-and-Cognitive-Proficiency-Jonsson.pdf)

### Learning and transfer: A general role for analogical encoding

- **Authors:** Dedre Gentner, Jeffrey Loewenstein, Leigh Thompson
- **Year:** 2003 · **Venue:** Journal of Educational Psychology
- **Category:** 05_Transfer_of_Learning (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1037/0022-0663.95.2.393>
- **Evidence:** Established
- **About:** Comparing two cases roughly tripled transfer of a negotiation strategy relative to studying them separately.
- **File:** [`Learning-and-transfer-A-general-role-for-analogical-encoding-Gentner.pdf`](05_Transfer_of_Learning/Learning-and-transfer-A-general-role-for-analogical-encoding-Gentner.pdf)

### Learning with multiple external representations in physics: Concreteness fading versus simultaneous presentation

- **Authors:** Andreas Lichtenberger, Tommi Kokkonen, Lennart Schalk
- **Year:** 2024 · **Venue:** Journal of Research in Science Teaching
- **Category:** 05_Transfer_of_Learning (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1002/tea.21947>
- **Evidence:** Debated
- **About:** Concreteness fading did not clearly beat other orders of physics representations.
- **File:** [`Learning-with-multiple-external-representations-in-physics-Concreteness-fading-versus-simultaneous-presentation-Lichtenberger.pdf`](05_Transfer_of_Learning/Learning-with-multiple-external-representations-in-physics-Concreteness-fading-versus-simultaneous-presentation-Lichtenberger.pdf)

### Near and Far Transfer in Cognitive Training: A Second-Order Meta-Analysis

- **Authors:** Giovanni Sala, N. Deniz Aksaylı, K. Semir Tatlidil, Tomoko Tatsumi, Yasuyuki Gondo, Fernand R. Gobet
- **Year:** 2019 · **Venue:** Collabra: Psychology · **PDF version:** preprint
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1525/collabra.203>
- **Evidence:** Established
- **About:** Second-order meta-analysis: far transfer is near zero when bias and placebo effects are removed.
- **File:** [`Near-and-Far-Transfer-in-Cognitive-Training-A-Second-Order-Meta-Analysis-Sala.pdf`](05_Transfer_of_Learning/Near-and-Far-Transfer-in-Cognitive-Training-A-Second-Order-Meta-Analysis-Sala.pdf)

### No Evidence of Transfer of Learning Between Problem-Solving Tasks Using Different Transformation Rules

- **Authors:** George Gabriel, Faisal Mushtaq
- **Year:** 2026 · **Venue:** Open Mind
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1162/opmi.a.338>
- **Evidence:** Debated
- **About:** No transfer found between problem-solving tasks with different rules; informative null result.
- **File:** [`No-Evidence-of-Transfer-of-Learning-Between-Problem-Solving-Tasks-Using-Different-Transformation-Rules-Gabriel.pdf`](05_Transfer_of_Learning/No-Evidence-of-Transfer-of-Learning-Between-Problem-Solving-Tasks-Using-Different-Transformation-Rules-Gabriel.pdf)

### On the acquisition of abstract knowledge: Structural alignment and explication in learning causal system categories

- **Authors:** Micah B. Goldwater, Dedre Gentner
- **Year:** 2015 · **Venue:** Cognition
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1016/j.cognition.2014.12.001>
- **Evidence:** Preliminary
- **About:** Comparing cases plus explicit explanation helped learners recognise causal systems.
- **File:** [`On-the-acquisition-of-abstract-knowledge-Structural-alignment-and-explication-in-learning-causal-system-categories-Goldwater.pdf`](05_Transfer_of_Learning/On-the-acquisition-of-abstract-knowledge-Structural-alignment-and-explication-in-learning-causal-system-categories-Goldwater.pdf)

### Practicing versus inventing with contrasting cases: The effects of telling first on learning and transfer

- **Authors:** Daniel L. Schwartz, Catherine C. Chase, Marily Oppezzo, Doris B. Chin
- **Year:** 2011 · **Venue:** Journal of Educational Psychology
- **Category:** 05_Transfer_of_Learning (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1037/a0025140>
- **Evidence:** Preliminary
- **About:** Inventing with contrasting cases beat being told first for learning deep structure.
- **File:** [`Practicing-versus-inventing-with-contrasting-cases-The-effects-of-telling-first-on-learning-and-transfer-Schwartz.pdf`](05_Transfer_of_Learning/Practicing-versus-inventing-with-contrasting-cases-The-effects-of-telling-first-on-learning-and-transfer-Schwartz.pdf)

### Putting brain training to the test

- **Authors:** Adrian Mark Owen, Adam Hampshire, Jessica Adrienne Grahn, Robert Stenton, Said Dajani, Alistair S. Burns, Robert J. Howard, Clive G. Ballard
- **Year:** 2010 · **Venue:** Nature
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1038/nature09042>
- **Evidence:** Established
- **About:** Six-week online trial with 11,430 people: trained tasks improved, but nothing transferred.
- **File:** [`Putting-brain-training-to-the-test-Owen.pdf`](05_Transfer_of_Learning/Putting-brain-training-to-the-test-Owen.pdf)

### Repeated testing produces superior transfer of learning relative to repeated studying

- **Authors:** Andrew C. Butler
- **Year:** 2010 · **Venue:** Journal of Experimental Psychology: Learning, Memory, and Cognition
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1037/a0019902>
- **Evidence:** Established
- **About:** Repeated testing improved transfer to new inferences, including across knowledge domains.
- **File:** [`Repeated-testing-produces-superior-transfer-of-learning-relative-to-repeated-studying-Butler.pdf`](05_Transfer_of_Learning/Repeated-testing-produces-superior-transfer-of-learning-relative-to-repeated-studying-Butler.pdf)

### Resisting Overzealous Transfer: Coordinating Previously Successful Routines With Needs for New Learning

- **Authors:** Daniel L. Schwartz, Catherine C. Chase, John D. Bransford
- **Year:** 2012 · **Venue:** Educational Psychologist
- **Category:** 05_Transfer_of_Learning (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1080/00461520.2012.696317>
- **Evidence:** Debated
- **About:** Transfer can also mean over-applying old routines; learners need to know when not to transfer.
- **File:** [`Resisting-Overzealous-Transfer-Coordinating-Previously-Successful-Routines-With-Needs-for-New-Learning-Schwartz.pdf`](05_Transfer_of_Learning/Resisting-Overzealous-Transfer-Coordinating-Previously-Successful-Routines-With-Needs-for-New-Learning-Schwartz.pdf)

### Retrieval Practice in Classroom Settings: A Review of Applied Research

- **Authors:** Bruna Fernanda Tolentino Moreira, Tatiana Salazar Silva Pinto, Daniela Siqueira Veloso Starling, Antônio Jaeger
- **Year:** 2019 · **Venue:** Frontiers in Education
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.3389/feduc.2019.00005>
- **Evidence:** Established
- **About:** Review of classroom retrieval practice noting too few comparisons with strong alternatives.
- **File:** [`Retrieval-Practice-in-Classroom-Settings-A-Review-of-Applied-Research-Moreira.pdf`](05_Transfer_of_Learning/Retrieval-Practice-in-Classroom-Settings-A-Review-of-Applied-Research-Moreira.pdf)

### Retrieval Practice in Stepwise Worked Examples Improves Learning

- **Authors:** Gesa S. E. van den Broek, Margot van Wermeskerken, Tamara van Gog
- **Year:** 2025 · **Venue:** Learning and Instruction
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1016/j.learninstruc.2025.102196>
- **Evidence:** Preliminary
- **About:** Asking learners to recall each worked-example step improved problem solving a week later.
- **File:** [`Retrieval-Practice-in-Stepwise-Worked-Examples-Improves-Learning-van-den-Broek.pdf`](05_Transfer_of_Learning/Retrieval-Practice-in-Stepwise-Worked-Examples-Improves-Learning-van-den-Broek.pdf)

### Retrieval-based argument mapping promotes learning transfer

- **Authors:** Qing Liu
- **Year:** 2020 · **Venue:** Summit (Simon Fraser University)
- **Category:** 05_Transfer_of_Learning (also: 03_Learning_Sciences)
- **Source:** <https://openalex.org/W3030011603>
- **Evidence:** Preliminary
- **About:** Recalling arguments as maps improved transfer over restudy. The PDF is the author's PhD dissertation of the same title.
- **File:** [`Retrieval-based-argument-mapping-promotes-learning-transfer-Liu.pdf`](05_Transfer_of_Learning/Retrieval-based-argument-mapping-promotes-learning-transfer-Liu.pdf)

### Retrieving and applying knowledge to different examples promotes transfer of learning

- **Authors:** Andrew C. Butler, Allison Black-Maier, Nathaniel D. Raley, Elizabeth J. Marsh
- **Year:** 2017 · **Venue:** Journal of Experimental Psychology: Applied
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1037/xap0000142>
- **Evidence:** Established
- **About:** MANDATORY PAPER 1. Four experiments: retrieving a concept with different examples gave better transfer than repeating the same example.
- **File:** [`Retrieving-and-applying-knowledge-to-different-examples-promotes-transfer-of-learning-Butler.pdf`](05_Transfer_of_Learning/Retrieving-and-applying-knowledge-to-different-examples-promotes-transfer-of-learning-Butler.pdf)

### Striking the Balance: How Variability Shapes Retrieval Practice and Worked Examples for Transfer Learning

- **Authors:** Meng Cao, Paulo F. Carvalho
- **Year:** 2026 · **Venue:** Educational Psychology Review · **PDF version:** preprint
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1007/s10648-026-10169-w>
- **Evidence:** Preliminary
- **About:** Varied practice changed when retrieval or worked examples worked better for learning rules.
- **File:** [`Striking-the-Balance-How-Variability-Shapes-Retrieval-Practice-and-Worked-Examples-for-Transfer-Learning-Cao.pdf`](05_Transfer_of_Learning/Striking-the-Balance-How-Variability-Shapes-Retrieval-Practice-and-Worked-Examples-for-Transfer-Learning-Cao.pdf)

### Structure-mapping: A theoretical framework for analogy

- **Authors:** Dedre Gentner
- **Year:** 1983 · **Venue:** Cognitive Science
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1016/s0364-0213(83)80009-3>
- **Evidence:** Established
- **About:** Foundational theory: analogy maps relational structure, not surface features.
- **File:** [`Structure-mapping-A-theoretical-framework-for-analogy-Gentner.pdf`](05_Transfer_of_Learning/Structure-mapping-A-theoretical-framework-for-analogy-Gentner.pdf)

### The cognitive and academic benefits of Cogmed: A meta-analysis

- **Authors:** N. Deniz Aksaylı, Giovanni Sala, Fernand R. Gobet
- **Year:** 2019 · **Venue:** Educational Research Review · **PDF version:** accepted manuscript
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1016/j.edurev.2019.04.003>
- **Evidence:** Established
- **About:** Meta-analysis: Cogmed training yields near but little or no far transfer.
- **File:** [`The-cognitive-and-academic-benefits-of-Cogmed-A-meta-analysis-Aksayl.pdf`](05_Transfer_of_Learning/The-cognitive-and-academic-benefits-of-Cogmed-A-meta-analysis-Aksayl.pdf)

### The influence of improvement in one mental function upon the efficiency of other functions. (I)

- **Authors:** Robert Sessions Woodworth, Edward Lee Thorndike
- **Year:** 1901 · **Venue:** Psychological Review
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1037/h0074898>
- **Evidence:** Established
- **About:** Classic study founding the identical-elements view of transfer.
- **File:** [`The-influence-of-improvement-in-one-mental-function-upon-the-efficiency-of-other-functions-I-Woodworth.pdf`](05_Transfer_of_Learning/The-influence-of-improvement-in-one-mental-function-upon-the-efficiency-of-other-functions-I-Woodworth.pdf)

### The role of variable retrieval in effective learning

- **Authors:** Ewa Butowska, Paulina Kliś, Katarzyna Zawadzka, Maciej Hanczakowski
- **Year:** 2024 · **Venue:** Proceedings of the National Academy of Sciences
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1073/pnas.2413511121>
- **Evidence:** Preliminary
- **About:** Retrieval with varied cues improved memory, complementing Butler et al. (2017).
- **File:** [`The-role-of-variable-retrieval-in-effective-learning-Butowska.pdf`](05_Transfer_of_Learning/The-role-of-variable-retrieval-in-effective-learning-Butowska.pdf)

### The Testing Effect and Far Transfer: The Role of Exposure to Key Information

- **Authors:** Gerdien G. van Eersel, Peter P. J. L. Verkoeijen, Migle Povilenaite, Remy M. J. P. Rikers
- **Year:** 2016 · **Venue:** Frontiers in Psychology
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.3389/fpsyg.2016.01977>
- **Evidence:** Debated
- **About:** Tests how exposure to key information affects far transfer from testing; qualifies Butler (2010).
- **File:** [`The-Testing-Effect-and-Far-Transfer-The-Role-of-Exposure-to-Key-Information-van-Eersel.pdf`](05_Transfer_of_Learning/The-Testing-Effect-and-Far-Transfer-The-Role-of-Exposure-to-Key-Information-van-Eersel.pdf)

### The Underappreciated Benefits of Interleaving for Category Learning

- **Authors:** Lan Anh Do, Ayanna Kim Thomas
- **Year:** 2023 · **Venue:** Journal of Intelligence
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.3390/jintelligence11080153>
- **Evidence:** Preliminary
- **About:** Interleaving helped category learning, but learners did not notice.
- **File:** [`The-Underappreciated-Benefits-of-Interleaving-for-Category-Learning-Do.pdf`](05_Transfer_of_Learning/The-Underappreciated-Benefits-of-Interleaving-for-Category-Learning-Do.pdf)

### There is No Supporting Evidence for a Far Transfer of General Perceptual or Cognitive Training to Sports Performance

- **Authors:** Job Fransen
- **Year:** 2024 · **Venue:** Sports Medicine
- **Category:** 05_Transfer_of_Learning (also: 06_Educational_Methods)
- **Source:** <https://doi.org/10.1007/s40279-024-02060-x>
- **Evidence:** Established
- **About:** Finds no support for far transfer from perceptual-cognitive training to sport.
- **File:** [`There-is-No-Supporting-Evidence-for-a-Far-Transfer-of-General-Perceptual-or-Cognitive-Training-to-Sports-Performance-Fransen.pdf`](05_Transfer_of_Learning/There-is-No-Supporting-Evidence-for-a-Far-Transfer-of-General-Perceptual-or-Cognitive-Training-to-Sports-Performance-Fransen.pdf)

### Transfer of Learning and Teaching: A Review of Transfer Theories and Effective Instructional Practices

- **Authors:** Shiva Hajian
- **Year:** 2019 · **Venue:** IAFOR Journal of Education
- **Category:** 05_Transfer_of_Learning (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.22492/ije.7.1.06>
- **Evidence:** Debated
- **About:** Narrative review comparing major transfer theories and teaching approaches.
- **File:** [`Transfer-of-Learning-and-Teaching-A-Review-of-Transfer-Theories-and-Effective-Instructional-Practices-Hajian.pdf`](05_Transfer_of_Learning/Transfer-of-Learning-and-Teaching-A-Review-of-Transfer-Theories-and-Effective-Instructional-Practices-Hajian.pdf)

### Transfer of test-enhanced learning: Meta-analytic review and synthesis

- **Authors:** Steven C. Pan, Timothy Charles Rickard
- **Year:** 2018 · **Venue:** Psychological Bulletin · **PDF version:** preprint
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1037/bul0000151>
- **Evidence:** Established
- **About:** Meta-analysis of test-enhanced transfer (d = 0.40) and the conditions that enable it.
- **File:** [`Transfer-of-test-enhanced-learning-Meta-analytic-review-and-synthesis-Pan.pdf`](05_Transfer_of_Learning/Transfer-of-test-enhanced-learning-Meta-analytic-review-and-synthesis-Pan.pdf)

### Transfer: A Review for Biology and the Life Sciences

- **Authors:** Althea Need Kaminske, Carolina Ellen Kuepper-Tetzel, Cynthia L. Nebel, Megan A. Sumeracki, Sean P. Ryan
- **Year:** 2020 · **Venue:** CBE—Life Sciences Education
- **Category:** 05_Transfer_of_Learning (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1187/cbe.19-11-0227>
- **Evidence:** Established
- **About:** Accessible review of what helps and hinders transfer in biology teaching.
- **File:** [`Transfer-A-Review-for-Biology-and-the-Life-Sciences-Kaminske.pdf`](05_Transfer_of_Learning/Transfer-A-Review-for-Biology-and-the-Life-Sciences-Kaminske.pdf)

### Video game training does not enhance cognitive ability: A comprehensive meta-analytic investigation

- **Authors:** Giovanni Sala, K. Semir Tatlidil, Fernand R. Gobet
- **Year:** 2018 · **Venue:** Psychological Bulletin · **PDF version:** accepted manuscript
- **Category:** 05_Transfer_of_Learning (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1037/bul0000139>
- **Evidence:** Established
- **About:** Meta-analyses: video game training does not raise general cognitive ability.
- **File:** [`Video-game-training-does-not-enhance-cognitive-ability-A-comprehensive-meta-analytic-investigation-Sala.pdf`](05_Transfer_of_Learning/Video-game-training-does-not-enhance-cognitive-ability-A-comprehensive-meta-analytic-investigation-Sala.pdf)

### Why Do Learners (Under)Utilize Interleaving in Learning Confusable Categories? The Role of Metastrategic Knowledge and Utility Value of Distinguishing

- **Authors:** Roman Abel, Anique B. H. de Bruin, Erdem Onan, Julian Roelle
- **Year:** 2024 · **Venue:** Educational Psychology Review · **PDF version:** preprint
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1007/s10648-024-09902-0>
- **Evidence:** Preliminary
- **About:** Learners avoid interleaving because they look for similarities rather than differences.
- **File:** [`Why-Do-Learners-Under-Utilize-Interleaving-in-Learning-Confusable-Categories-The-Role-of-Metastrategic-Knowledge-and-Utility-Value-of-Distinguishing-Abel.pdf`](05_Transfer_of_Learning/Why-Do-Learners-Under-Utilize-Interleaving-in-Learning-Confusable-Categories-The-Role-of-Metastrategic-Knowledge-and-Utility-Value-of-Distinguishing-Abel.pdf)

### Why Does Cognitive Training Yield Inconsistent Benefits? A Meta-Analysis of Individual Differences in Baseline Cognitive Abilities and Training Outcomes

- **Authors:** Hilary J. Traut, Ryan Mori Guild, Yuko Munakata
- **Year:** 2021 · **Venue:** Frontiers in Psychology
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.3389/fpsyg.2021.662139>
- **Evidence:** Established
- **About:** Meta-analysis of whether low or high performers gain more from training.
- **File:** [`Why-Does-Cognitive-Training-Yield-Inconsistent-Benefits-A-Meta-Analysis-of-Individual-Differences-in-Baseline-Cognitive-Abilities-and-Training-Outcomes-Traut.pdf`](05_Transfer_of_Learning/Why-Does-Cognitive-Training-Yield-Inconsistent-Benefits-A-Meta-Analysis-of-Individual-Differences-in-Baseline-Cognitive-Abilities-and-Training-Outcomes-Traut.pdf)

### Working Memory Training Does Not Improve Performance on Measures of Intelligence or Other Measures of “Far Transfer”: Evidence From a Meta-Analytic Review

- **Authors:** Monica Melby-Lervåg, Thomas S. Redick, Charles Hulme
- **Year:** 2016 · **Venue:** Perspectives on Psychological Science
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1177/1745691616635612>
- **Evidence:** Established
- **About:** Meta-analysis of 87 publications: working-memory training does not improve intelligence or other far-transfer measures.
- **File:** [`Working-Memory-Training-Does-Not-Improve-Performance-on-Measures-of-Intelligence-or-Other-Measures-of-Far-Transfer-Evidence-From-a-Meta-Analytic-Review-Melby-Lervag.pdf`](05_Transfer_of_Learning/Working-Memory-Training-Does-Not-Improve-Performance-on-Measures-of-Intelligence-or-Other-Measures-of-Far-Transfer-Evidence-From-a-Meta-Analytic-Review-Melby-Lervag.pdf)

### Working memory training in typically developing children: A multilevel meta-analysis

- **Authors:** Giovanni Sala, Fernand R. Gobet
- **Year:** 2020 · **Venue:** Psychonomic Bulletin & Review · **PDF version:** accepted manuscript
- **Category:** 05_Transfer_of_Learning (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.3758/s13423-019-01681-y>
- **Evidence:** Established
- **About:** Multilevel meta-analysis finding no far transfer from working-memory training in typical children.
- **File:** [`Working-memory-training-in-typically-developing-children-A-multilevel-meta-analysis-Sala.pdf`](05_Transfer_of_Learning/Working-memory-training-in-typically-developing-children-A-multilevel-meta-analysis-Sala.pdf)


## 06 Educational Methods (27)

### Building Resilient Education Systems: Evidence from Large-Scale Randomized Trials in Five Countries

- **Authors:** Noam Angrist, Micheal Ainomugisha, Sai Pramod Bathena, Peter Bergman, Colin Crossley, Claire Cullen, Thato Letsomo, Moitshepi Matsheng et al.
- **Year:** 2023 · **Venue:** National Bureau of Economic Research
- **Category:** 06_Educational_Methods
- **Source:** <https://doi.org/10.2139/ssrn.4440703>
- **Evidence:** Established
- **About:** Phone-based tutoring trials in five countries: a low-cost route to foundational numeracy.
- **File:** [`Building-Resilient-Education-Systems-Evidence-from-Large-Scale-Randomized-Trials-in-Five-Countries-Angrist.pdf`](06_Educational_Methods/Building-Resilient-Education-Systems-Evidence-from-Large-Scale-Randomized-Trials-in-Five-Countries-Angrist.pdf)

### Closing the income-achievement gap? Experimental evidence from high-dosage tutoring in Dutch primary education

- **Authors:** Joppe de Ree, Mario Agostino Maggioni, Bowen Paulle, Domenico Rossignoli, Nienke M. Ruijs, Dawid Walentek
- **Year:** 2023 · **Venue:** Economics of Education Review · **PDF version:** preprint
- **Category:** 06_Educational_Methods
- **Source:** <https://doi.org/10.1016/j.econedurev.2023.102383>
- **Evidence:** Established
- **About:** RCT of high-dosage maths tutoring in Dutch primary schools with sizeable gains.
- **File:** [`Closing-the-income-achievement-gap-Experimental-evidence-from-high-dosage-tutoring-in-Dutch-primary-education-de-Ree.pdf`](06_Educational_Methods/Closing-the-income-achievement-gap-Experimental-evidence-from-high-dosage-tutoring-in-Dutch-primary-education-de-Ree.pdf)

### Designing Learning Environments for Critical Thinking: Examining Effective Instructional Approaches

- **Authors:** Dawit Tibebu Tiruneh, Mieke De Cock, Jan Elen
- **Year:** 2017 · **Venue:** International Journal of Science and Mathematics Education
- **Category:** 06_Educational_Methods (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1007/s10763-017-9829-z>
- **Evidence:** Established
- **About:** Which instructional designs develop critical thinking within subject teaching.
- **File:** [`Designing-Learning-Environments-for-Critical-Thinking-Examining-Effective-Instructional-Approaches-Tiruneh.pdf`](06_Educational_Methods/Designing-Learning-Environments-for-Critical-Thinking-Examining-Effective-Instructional-Approaches-Tiruneh.pdf)

### Digital Games, Design, and Learning: A Systematic Review and Meta-Analysis

- **Authors:** Douglas B. Clark, Emily E. Tanner-Smith, Stephen S. Killingsworth
- **Year:** 2016 · **Venue:** Review of Educational Research
- **Category:** 06_Educational_Methods (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.3102/0034654315582065>
- **Evidence:** Established
- **About:** Meta-analysis: digital games beat non-game instruction, with design mattering more than medium.
- **File:** [`Digital-Games-Design-and-Learning-A-Systematic-Review-and-Meta-Analysis-Clark.pdf`](06_Educational_Methods/Digital-Games-Design-and-Learning-A-Systematic-Review-and-Meta-Analysis-Clark.pdf)

### Disrupting Education? Experimental Evidence on Technology-Aided Instruction in India

- **Authors:** Karthik Muralidharan, Abhijeet Singh, Alejandro Ganimian
- **Year:** 2019 · **Venue:** American Economic Review
- **Category:** 06_Educational_Methods (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1257/aer.20171112>
- **Evidence:** Established
- **About:** Lottery RCT of adaptive software plus support in Delhi: 0.37 SD in maths over 4.5 months.
- **File:** [`Disrupting-Education-Experimental-Evidence-on-Technology-Aided-Instruction-in-India-Muralidharan.pdf`](06_Educational_Methods/Disrupting-Education-Experimental-Evidence-on-Technology-Aided-Instruction-in-India-Muralidharan.pdf)

### Does the Flipped Classroom Improve Student Learning and Satisfaction? A Systematic Review and Meta-Analysis

- **Authors:** Torstein Låg, Rannveig Grøm Sæle
- **Year:** 2019 · **Venue:** AERA Open
- **Category:** 06_Educational_Methods (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1177/2332858419870489>
- **Evidence:** Established
- **About:** Meta-analysis: flipped classrooms give small gains, probably inflated by publication bias.
- **File:** [`Does-the-Flipped-Classroom-Improve-Student-Learning-and-Satisfaction-A-Systematic-Review-and-Meta-Analysis-Lag.pdf`](06_Educational_Methods/Does-the-Flipped-Classroom-Improve-Student-Learning-and-Satisfaction-A-Systematic-Review-and-Meta-Analysis-Lag.pdf)

### Effects of problem-based learning instructional intervention on critical thinking in higher education: A meta-analysis

- **Authors:** Yong Liu, Attila Pásztor
- **Year:** 2022 · **Venue:** Thinking Skills and Creativity · **PDF version:** accepted manuscript
- **Category:** 06_Educational_Methods (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1016/j.tsc.2022.101069>
- **Evidence:** Established
- **About:** Meta-analysis of problem-based learning and critical thinking.
- **File:** [`Effects-of-problem-based-learning-instructional-intervention-on-critical-thinking-in-higher-education-A-meta-analysis-Liu.pdf`](06_Educational_Methods/Effects-of-problem-based-learning-instructional-intervention-on-critical-thinking-in-higher-education-A-meta-analysis-Liu.pdf)

### Effects of Self-Explaining on Learning and Transfer of Critical Thinking Skills

- **Authors:** Lara M. van Peppen, Peter P. J. L. Verkoeijen, Anita E. G. Heijltjes, Eva M. Janssen, Denise Koopmans, Tamara van Gog
- **Year:** 2018 · **Venue:** Frontiers in Education
- **Category:** 06_Educational_Methods (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.3389/feduc.2018.00100>
- **Evidence:** Preliminary
- **About:** Self-explaining did not improve transfer of unbiased reasoning.
- **File:** [`Effects-of-Self-Explaining-on-Learning-and-Transfer-of-Critical-Thinking-Skills-van-Peppen.pdf`](06_Educational_Methods/Effects-of-Self-Explaining-on-Learning-and-Transfer-of-Critical-Thinking-Skills-van-Peppen.pdf)

### Generalizable evidence that computer assisted learning improves student learning: A systematic review of education technology in China

- **Authors:** Cody Abbey, Yue Ma, Muizz Akhtar, Dorien Emmers, Robert W. Fairlie, Ning Fu, Hannah Faith Johnstone, Prashant Loyalka et al.
- **Year:** 2024 · **Venue:** Computers and Education Open
- **Category:** 06_Educational_Methods (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1016/j.caeo.2024.100161>
- **Evidence:** Established
- **About:** Review and meta-analysis of educational technology in China: computer-assisted learning helps.
- **File:** [`Generalizable-evidence-that-computer-assisted-learning-improves-student-learning-A-systematic-review-of-education-technology-in-China-Abbey.pdf`](06_Educational_Methods/Generalizable-evidence-that-computer-assisted-learning-improves-student-learning-A-systematic-review-of-education-technology-in-China-Abbey.pdf)

### How Methodological Features Affect Effect Sizes in Education

- **Authors:** Alan Chi Keung Cheung, Robert E. Slavin
- **Year:** 2016 · **Venue:** Educational Researcher
- **Category:** 06_Educational_Methods
- **Source:** <https://doi.org/10.3102/0013189x16656615>
- **Evidence:** Established
- **About:** Small samples and researcher-made tests inflate reported education effects.
- **File:** [`How-Methodological-Features-Affect-Effect-Sizes-in-Education-Cheung.pdf`](06_Educational_Methods/How-Methodological-Features-Affect-Effect-Sizes-in-Education-Cheung.pdf)

### How video production affects student engagement: an empirical study of MOOC videos

- **Authors:** Philip J. Guo, Juho Kim, Rob Rubin
- **Year:** 2014 · **Venue:** ACM Conference on Learning @ Scale (L@S)
- **Category:** 06_Educational_Methods (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1145/2556325.2566239>
- **Evidence:** Established
- **About:** 6.9 million MOOC video sessions: shorter, informal videos hold attention (correlational).
- **File:** [`How-video-production-affects-student-engagement-an-empirical-study-of-MOOC-videos-Guo.pdf`](06_Educational_Methods/How-video-production-affects-student-engagement-an-empirical-study-of-MOOC-videos-Guo.pdf)

### Identifying obstacles to transfer of critical thinking skills

- **Authors:** Lara M. van Peppen, Tamara van Gog, Peter P. J. L. Verkoeijen, Patricia A. Alexander
- **Year:** 2021 · **Venue:** Journal of Cognitive Psychology
- **Category:** 06_Educational_Methods (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1080/20445911.2021.1990302>
- **Evidence:** Preliminary
- **About:** Critical-thinking transfer fails mainly at applying knowledge to new tasks.
- **File:** [`Identifying-obstacles-to-transfer-of-critical-thinking-skills-van-Peppen.pdf`](06_Educational_Methods/Identifying-obstacles-to-transfer-of-critical-thinking-skills-van-Peppen.pdf)

### Interpreting Effect Sizes of Education Interventions

- **Authors:** Matthew A. Kraft
- **Year:** 2020 · **Venue:** Educational Researcher
- **Category:** 06_Educational_Methods
- **Source:** <https://doi.org/10.3102/0013189x20912798>
- **Evidence:** Established
- **About:** Benchmarks for judging whether an education effect size is meaningful.
- **File:** [`Interpreting-Effect-Sizes-of-Education-Interventions-Kraft.pdf`](06_Educational_Methods/Interpreting-Effect-Sizes-of-Education-Interventions-Kraft.pdf)

### Online tutoring, school performance, and school-to-work transitions: Evidence from a randomized controlled trial

- **Authors:** Silke Anger, Bernhard Christoph, Agata Galkiewicz, Shushanik Margaryan, Malte Sandner, Thomas Siedler
- **Year:** 2026 · **Venue:** European Economic Review
- **Category:** 06_Educational_Methods
- **Source:** <https://doi.org/10.1016/j.euroecorev.2026.105362>
- **Evidence:** Preliminary
- **About:** RCT of online tutoring for low-performing students with benefits lasting into training entry.
- **File:** [`Online-tutoring-school-performance-and-school-to-work-transitions-Evidence-from-a-randomized-controlled-trial-Anger.pdf`](06_Educational_Methods/Online-tutoring-school-performance-and-school-to-work-transitions-Evidence-from-a-randomized-controlled-trial-Anger.pdf)

### Pay attention! designing adaptive agents that monitor and improve user engagement

- **Authors:** Daniel J. Szafir, Bilge Mutlu
- **Year:** 2012 · **Venue:** CHI Conference on Human Factors in Computing Systems
- **Category:** 06_Educational_Methods (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1145/2207676.2207679>
- **Evidence:** Preliminary
- **About:** Robot tutor that detected falling attention by EEG and re-engaged learners improved recall.
- **File:** [`Pay-attention-designing-adaptive-agents-that-monitor-and-improve-user-engagement-Szafir.pdf`](06_Educational_Methods/Pay-attention-designing-adaptive-agents-that-monitor-and-improve-user-engagement-Szafir.pdf)

### Rigorous Large-Scale Educational RCTs Are Often Uninformative: Should We Be Concerned?

- **Authors:** Hugues Lortie-Forgues, Matthew Inglis
- **Year:** 2019 · **Venue:** Educational Researcher · **PDF version:** accepted manuscript
- **Category:** 06_Educational_Methods
- **Source:** <https://doi.org/10.3102/0013189x19832850>
- **Evidence:** Established
- **About:** Large rigorous education RCTs average only 0.06 SD, with wide uncertainty.
- **File:** [`Rigorous-Large-Scale-Educational-RCTs-Are-Often-Uninformative-Should-We-Be-Concerned-Lortie-Forgues.pdf`](06_Educational_Methods/Rigorous-Large-Scale-Educational-RCTs-Are-Often-Uninformative-Should-We-Be-Concerned-Lortie-Forgues.pdf)

### Scaling up behavioral science interventions in online education

- **Authors:** René F. Kizilcec, Justin Reich, Michael Yeomans, Christoph Dann, Emma Brunskill, Glenn Lopez, Selen Türkay, Joseph Jay Williams et al.
- **Year:** 2020 · **Venue:** Proceedings of the National Academy of Sciences
- **Category:** 06_Educational_Methods (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.1073/pnas.1921417117>
- **Evidence:** Established
- **About:** Trials with 269,169 learners: behavioural nudges gave small, context-dependent effects.
- **File:** [`Scaling-up-behavioral-science-interventions-in-online-education-Kizilcec.pdf`](06_Educational_Methods/Scaling-up-behavioral-science-interventions-in-online-education-Kizilcec.pdf)

### Simulation-Based Learning in Higher Education: A Meta-Analysis

- **Authors:** Olga Chernikova, Nicole Heitzmann, Matthias J. Stadler, Doris Holzberger, Tina Seidel, Frank Fischer
- **Year:** 2020 · **Venue:** Review of Educational Research
- **Category:** 06_Educational_Methods (also: 03_Learning_Sciences)
- **Source:** <https://doi.org/10.3102/0034654320933544>
- **Evidence:** Established
- **About:** Meta-analysis of simulation-based learning, showing large effects on complex skills.
- **File:** [`Simulation-Based-Learning-in-Higher-Education-A-Meta-Analysis-Chernikova.pdf`](06_Educational_Methods/Simulation-Based-Learning-in-Higher-Education-A-Meta-Analysis-Chernikova.pdf)

### Synthesizing Results From Empirical Research on Computer-Based Scaffolding in STEM Education: A Meta-Analysis

- **Authors:** Brian R. Belland, Andrew E. Walker, Nam Ju Kim, Mason Lefler
- **Year:** 2016 · **Venue:** Review of Educational Research
- **Category:** 06_Educational_Methods (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.3102/0034654316670999>
- **Evidence:** Established
- **About:** Meta-analysis of computer-based scaffolding in STEM (g = 0.46).
- **File:** [`Synthesizing-Results-From-Empirical-Research-on-Computer-Based-Scaffolding-in-STEM-Education-A-Meta-Analysis-Belland.pdf`](06_Educational_Methods/Synthesizing-Results-From-Empirical-Research-on-Computer-Based-Scaffolding-in-STEM-Education-A-Meta-Analysis-Belland.pdf)

### Systematic design of domain-specific instruction on near and far transfer of critical thinking skills

- **Authors:** Dawit Tibebu Tiruneh, Xiaoqing Gu, Mieke De Cock, Jan Elen
- **Year:** 2017 · **Venue:** International Journal of Educational Research
- **Category:** 06_Educational_Methods (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1016/j.ijer.2017.10.005>
- **Evidence:** Preliminary
- **About:** Tests domain-specific physics instruction for near and far critical-thinking transfer.
- **File:** [`Systematic-design-of-domain-specific-instruction-on-near-and-far-transfer-of-critical-thinking-skills-Tiruneh.pdf`](06_Educational_Methods/Systematic-design-of-domain-specific-instruction-on-near-and-far-transfer-of-critical-thinking-skills-Tiruneh.pdf)

### Teaching critical thinking

- **Authors:** Natasha G. Holmes, Carl Wieman, Doug A. Bonn
- **Year:** 2015 · **Venue:** Proceedings of the National Academy of Sciences · **PDF version:** preprint
- **Category:** 06_Educational_Methods (also: 05_Transfer_of_Learning)
- **Source:** <https://doi.org/10.1073/pnas.1505329112>
- **Evidence:** Established
- **About:** Repeated cycles of comparing data and improving experiments built lasting critical thinking in physics labs.
- **File:** [`Teaching-critical-thinking-Holmes.pdf`](06_Educational_Methods/Teaching-critical-thinking-Holmes.pdf)

### The benefits of computer-assisted learning for struggling readers in elementary schools in England

- **Authors:** Maria Cockerill, Louise Tracey, Louise Elliott, Caroline Marie Fairhurst, Laura Mandefield, Imogen Fountain, Sarah Ellison, Allen Thurston et al.
- **Year:** 2024 · **Venue:** Journal of Applied Developmental Psychology · **PDF version:** accepted manuscript
- **Category:** 06_Educational_Methods (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.1016/j.appdev.2024.101726>
- **Evidence:** Preliminary
- **About:** RCT of computer-assisted reading support with small positive effects.
- **File:** [`The-benefits-of-computer-assisted-learning-for-struggling-readers-in-elementary-schools-in-England-Cockerill.pdf`](06_Educational_Methods/The-benefits-of-computer-assisted-learning-for-struggling-readers-in-elementary-schools-in-England-Cockerill.pdf)

### The Effectiveness of Direct Instruction Curricula: A Meta-Analysis of a Half Century of Research

- **Authors:** Jean Stockard, Timothy W. Wood, Cristy Coughlin, Caitlin Rasplica
- **Year:** 2018 · **Venue:** Review of Educational Research
- **Category:** 06_Educational_Methods
- **Source:** <https://doi.org/10.3102/0034654317751919>
- **Evidence:** Debated
- **About:** Meta-analysis of half a century of Direct Instruction, with mostly positive effects.
- **File:** [`The-Effectiveness-of-Direct-Instruction-Curricula-A-Meta-Analysis-of-a-Half-Century-of-Research-Stockard.pdf`](06_Educational_Methods/The-Effectiveness-of-Direct-Instruction-Curricula-A-Meta-Analysis-of-a-Half-Century-of-Research-Stockard.pdf)

### The Effects of Virtual Tutoring on Young Readers: Results From a Randomized Controlled Trial

- **Authors:** Carly D. Robinson, Cynthia Pollard, Sarah Novicoff, Susannah L.K White, Susanna Loeb
- **Year:** 2024 · **Venue:** Educational Evaluation and Policy Analysis
- **Category:** 06_Educational_Methods (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.3102/01623737241288845>
- **Evidence:** Preliminary
- **About:** RCT of virtual early-reading tutoring with small positive effects.
- **File:** [`The-Effects-of-Virtual-Tutoring-on-Young-Readers-Results-From-a-Randomized-Controlled-Trial-Robinson.pdf`](06_Educational_Methods/The-Effects-of-Virtual-Tutoring-on-Young-Readers-Results-From-a-Randomized-Controlled-Trial-Robinson.pdf)

### The Gamification of Learning: a Meta-analysis

- **Authors:** Michael Sailer, Lisa Homner
- **Year:** 2019 · **Venue:** Educational Psychology Review
- **Category:** 06_Educational_Methods (also: 02_Cognitive_Science)
- **Source:** <https://doi.org/10.1007/s10648-019-09498-w>
- **Evidence:** Established
- **About:** Meta-analysis: gamification has small positive effects on cognitive, motivational and behavioural outcomes.
- **File:** [`The-Gamification-of-Learning-a-Meta-analysis-Sailer.pdf`](06_Educational_Methods/The-Gamification-of-Learning-a-Meta-analysis-Sailer.pdf)

### Using Technology to Personalize Middle School Math Instruction: Evidence From a Blended Learning Program in Five Public Schools

- **Authors:** David Nitkin, Douglas D. Ready, Alex J. Bowers
- **Year:** 2022 · **Venue:** Frontiers in Education
- **Category:** 06_Educational_Methods (also: 04_AI_in_Education)
- **Source:** <https://doi.org/10.3389/feduc.2022.646471>
- **Evidence:** Debated
- **About:** Evaluates a personalised middle-school maths programme with mixed results and equity concerns.
- **File:** [`Using-Technology-to-Personalize-Middle-School-Math-Instruction-Evidence-From-a-Blended-Learning-Program-in-Five-Public-Schools-Nitkin.pdf`](06_Educational_Methods/Using-Technology-to-Personalize-Middle-School-Math-Instruction-Evidence-From-a-Blended-Learning-Program-in-Five-Public-Schools-Nitkin.pdf)

### What Impacts Should We Expect From Tutoring at Scale? Exploring Meta-Analytic Generalizability

- **Authors:** Matthew A. Kraft, Beth E. Schueler, Grace T. Falken
- **Year:** 2026 · **Venue:** Review of Educational Research
- **Category:** 06_Educational_Methods
- **Source:** <https://doi.org/10.3102/00346543261446660>
- **Evidence:** Established
- **About:** Meta-analysis: tutoring effects shrink markedly as programmes grow.
- **File:** [`What-Impacts-Should-We-Expect-From-Tutoring-at-Scale-Exploring-Meta-Analytic-Generalizability-Kraft.pdf`](06_Educational_Methods/What-Impacts-Should-We-Expect-From-Tutoring-at-Scale-Exploring-Meta-Analytic-Generalizability-Kraft.pdf)
