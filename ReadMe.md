# Study Materials – UML vs. Textual Code Representation

This repository contains the paper-based material for a study on how UML-enhanced vs. textual-only representations of a small Java library affect novice developers’ mental models and comprehension performance.

## Files

- **programming_experience_questionnaire.pdf**  
  Pre-study questionnaire (demographics, programming background, Java/UML familiarity, self-confidence).

- **Textual_Only.pdf**  
  Textual-only condition: short overview + colour-printed Java code (DataPoint, DataCollection, SimpleStatistics, DataInput, DataReporter, DataDemo).

- **UML-Enhanced.pdf**  
  UML-enhanced condition: same overview and code as above, plus a simplified UML class diagram.

- **Concept_Map.pdf**  
  Blank concept-mapping template for participants (nodes = classes, edges = relations such as *contains*, *creates*, *uses*, *passes to as parameter*).

- **ExpertConceptMap.png**  
  Expert reference concept map used for scoring (coverage, structural coherence, errors).

- **comprehension_task_sheet_java_library.pdf**  
  Ten multiple-choice questions on behaviour, class responsibilities, and data/control flow.

- **comprehension_task_answer_key.pdf**  
  Answer key for the comprehension task (for experimenters only).

## Short Procedure

1. Participant completes **programming_experience_questionnaire.pdf**.  
2. Participant studies either **Textual_Only.pdf** or **UML-Enhanced.pdf** (~15 minutes).  
3. Participant draws a concept map on **Concept_Map.pdf** (~8 minutes).  
4. Participant answers **comprehension_task_sheet_java_library.pdf** (~12 minutes).

## Measures

- **Mental model quality (H1)**  
  Scored from participant concept maps against **ExpertConceptMap.png** (coverage, structural coherence, error types).

- **Comprehension performance (H2)**  
  Number of correct answers on **comprehension_task_sheet_java_library.pdf**, using **comprehension_task_answer_key.pdf**.
