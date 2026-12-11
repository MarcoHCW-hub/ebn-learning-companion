# EBN Learning Companion

Building AI course project

## Summary

EBN Learning Companion is an AI-powered educational assistant designed to help nursing students develop evidence-based practice skills, critically evaluate scientific literature, and improve academic writing through guided reflection rather than automatically generated answers.

## Background

Evidence-based nursing (EBN) is an essential component of professional nursing education. Nursing students are expected to formulate research questions, search for scientific evidence, critically appraise research findings, and apply evidence to clinical practice.

However, developing these competencies can be challenging, particularly for students who have limited experience with scientific literature and research methodology.

Common challenges include:

- Formulating clear and answerable research questions.
- Developing effective literature search strategies.
- Understanding and critically evaluating scientific studies.
- Distinguishing between research evidence, personal experience, and assumptions.
- Developing coherent scientific arguments.
- Writing academically while maintaining independent critical thinking.

The increasing availability of generative AI introduces additional opportunities and challenges.

Although AI tools can support learning, students may become overly dependent on automatically generated answers without adequately questioning their accuracy or scientific validity.

As a Senior Lecturer in an undergraduate nursing programme in Austria, I regularly encounter these challenges when teaching evidence-based nursing and supporting students with academic assignments.

My motivation is to explore how artificial intelligence can strengthen students' scientific reasoning and reflective abilities without replacing the intellectual work required for meaningful learning.

**The central idea is simple: AI should help students think, not think for them.**

## How is it used?

The EBN Learning Companion would function as an interactive learning assistant integrated into the academic learning environment.

Students could use the assistant throughout different stages of the evidence-based nursing process.

### 1. Developing research questions

Students enter a preliminary research question.

Instead of immediately rewriting the question, the assistant asks guiding questions:

- What population are you interested in?
- Which nursing intervention or phenomenon would you like to investigate?
- What outcome is relevant?
- Is your question sufficiently specific?
- Could your wording introduce assumptions or bias?

The objective is to help students independently formulate scientifically appropriate research questions.

### 2. Supporting literature searches

The assistant helps students develop structured search strategies.

Possible functions include:

- Identifying relevant keywords and synonyms.
- Introducing Boolean operators.
- Supporting the use of frameworks such as PICO.
- Suggesting appropriate scientific databases.
- Encouraging transparent documentation of search strategies.

The assistant would not invent references or claim that publications exist without verification.

### 3. Critical appraisal of research

Students could provide scientific articles or excerpts from studies.

The assistant would guide them through questions such as:

- What was the research objective?
- Which study design was used?
- Was the methodology appropriate?
- What limitations should be considered?
- Are the conclusions supported by the results?
- How applicable are the findings to nursing practice?

The emphasis would remain on developing critical appraisal skills rather than producing ready-made evaluations.

### 4. Supporting academic writing

Students could receive formative feedback on:

- Scientific argumentation.
- Logical structure.
- Clarity and precision.
- Appropriate interpretation of evidence.
- Identification of unsupported claims.
- Distinguishing between findings and conclusions.

Rather than automatically rewriting entire assignments, the assistant would explain potential weaknesses and encourage students to revise their own work.

### 5. Encouraging critical reflection

A particularly important feature would be a **Socratic dialogue mode**.

Instead of providing immediate answers, the assistant would ask one reflective question at a time.

For example:

**Student:** "This study proves that the intervention is effective."

**AI:** "What aspects of the study design allow you to draw that conclusion?"

**Student:** "The intervention group showed better outcomes."

**AI:** "Could other factors have contributed to the observed differences?"

This approach encourages students to question assumptions, evaluate evidence, and develop independent conclusions.

### Intended users

The primary users would be:

- Undergraduate nursing students.
- Nursing educators.
- Academic supervisors.
- Students preparing bachelor's theses.

The assistant could potentially be integrated into learning management systems such as Moodle.

## Data sources and AI methods

The EBN Learning Companion would primarily use natural language processing and large language models.

### AI techniques

**1. Natural Language Processing (NLP)**

NLP would enable the assistant to understand students' questions and provide relevant educational feedback.

**2. Large Language Models (LLMs)**

Language models would support interactive dialogue, question generation, explanations, and feedback on scientific reasoning.

**3. Retrieval-Augmented Generation (RAG)**

A retrieval-based approach could connect the assistant to a curated collection of educational resources and scientific literature.

This would allow responses to be grounded in relevant documents rather than relying exclusively on information learned during model training.

**4. Prompt engineering**

Carefully designed instructions would guide the assistant to:

- Ask reflective questions.
- Avoid providing complete assignment solutions.
- Encourage independent reasoning.
- Identify uncertainty.
- Distinguish evidence from interpretation.
- Avoid fabricated scientific references.

### Potential data sources

The project could use:

- Open-access scientific publications.
- Publicly available nursing research guidelines.
- Educational materials developed specifically for the project.
- Research methodology textbooks and resources where reuse is permitted.
- Anonymised or synthetic examples of student assignments.

Scientific databases such as PubMed could support literature identification and retrieval.

Only appropriately licensed or authorised content would be incorporated.

### Data protection

Because the project concerns education and potentially student-generated content, data protection would be essential.

The initial prototype would use synthetic examples and publicly available educational resources.

Real student assignments, personal information, or confidential educational records would not be processed without an appropriate legal basis, institutional approval, and suitable technical safeguards.

## Challenges

Although the EBN Learning Companion could offer educational benefits, several limitations must be considered.

### 1. Accuracy and hallucinations

Generative AI systems can produce convincing but incorrect information.

This is particularly problematic in healthcare education, where scientific accuracy is essential.

The assistant must therefore encourage source verification and clearly communicate uncertainty.

### 2. Overreliance on AI

Students might become dependent on AI-generated suggestions rather than developing independent research skills.

To reduce this risk, the assistant would prioritise guided questioning and formative feedback over providing complete solutions.

### 3. Scientific and methodological limitations

AI cannot independently guarantee the methodological quality of scientific studies.

Its assessments may overlook important limitations or misinterpret research findings.

Human academic supervision would remain essential.

### 4. Educational effectiveness

The assumption that AI-supported reflection improves critical thinking must be empirically evaluated.

A well-designed assistant does not automatically lead to better learning outcomes.

Future research would need to examine whether students actually develop stronger evidence-based reasoning skills.

### 5. Ethical considerations

Important considerations include:

- Academic integrity.
- Transparency about AI use.
- Data privacy.
- Potential algorithmic bias.
- Accessibility.
- Equal opportunities for students.
- Appropriate human oversight.

The assistant would not replace educators or make autonomous academic assessment decisions.

## What next?

The project could be developed gradually.

### Phase 1: Concept development

Develop the educational framework and define the assistant's intended learning objectives.

Identify common difficulties students encounter during the evidence-based nursing process.

### Phase 2: Initial prototype

Create a simple conversational prototype using an existing language model.

The first version would focus on two functions:

1. Supporting the formulation of research questions.
2. Encouraging critical reflection through Socratic dialogue.

### Phase 3: Pilot testing

Invite a small group of nursing students and educators to test the prototype voluntarily.

Collect structured feedback on:

- Usability.
- Clarity of explanations.
- Perceived educational usefulness.
- Quality of reflective questions.
- Potential risks and limitations.

### Phase 4: Educational evaluation

Investigate whether using the assistant contributes to improvements in students' evidence-based reasoning.

Possible evaluation methods include:

- Pre- and post-intervention assessments.
- Structured analysis of research questions.
- Student interviews.
- Educator feedback.
- Comparison of independently completed learning tasks.

### Phase 5: Further development

Depending on the findings, the project could expand to include:

- Integration into Moodle.
- Structured support for critical appraisal.
- Literature search assistance.
- Multilingual functionality.
- Personalised learning pathways.
- Additional support for scientific writing.

Future development would require collaboration between nursing educators, educational researchers, AI specialists, and institutional IT and data protection professionals.

## Acknowledgments

This project idea was developed as part of the **Building AI course**, created by the University of Helsinki and Reaktor.

The concept is inspired by:

- The principles of evidence-based nursing and evidence-based practice.
- Educational approaches that promote critical thinking and reflective learning.
- Socratic questioning as a method of supporting independent reasoning.
- My professional experience in undergraduate nursing education.
- Discussions about the opportunities and limitations of generative artificial intelligence in higher education.

Microsoft Copilot was used to support the initial conceptualisation and drafting of this project description. The educational objectives and proposed application reflect my professional interests in nursing education and evidence-based practice.

No external datasets, copyrighted images, or third-party source code have been incorporated into this initial project description.
