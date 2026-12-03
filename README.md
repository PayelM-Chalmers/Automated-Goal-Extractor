# Automated-Goal-Extractor
A Codex multi-agent system that detects goal models from Agentic-AI systems and creates i-star goal model diagrams
<img width="1744" height="2344" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/0dad3fb5-808e-4faf-bc75-ffbd4639be98" />

# Evaluation Agent

The Evaluation Agent compares goal models created by humans or different agents using Excel workbooks. It checks actors, goals, tasks, qualities, resources, containment, links, and dependencies against a reference model, then calculates precision, recall, and F1 scores. It produces an Excel report showing matches, differences, and items to review. After review, it can recalculate the scores using updated models while preserving the original results.

<img width="2316" height="1734" alt="evaluation-agent-flowchart" src="https://github.com/user-attachments/assets/c76f378d-4386-4631-be1d-9c841ef1f30d" />
