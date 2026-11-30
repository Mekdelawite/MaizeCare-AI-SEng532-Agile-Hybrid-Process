# Part B: Literature Review
## Agile at Scale and Hybrid Software Processes

## 1. Introduction

Agile software development is an approach to developing software through iterative delivery, collaboration, continuous feedback, and adaptation to changing requirements. It helps software teams respond to uncertainty and deliver improvements incrementally.

However, applying Agile practices to complex projects introduces challenges involving coordination, documentation, integration, and quality management. Scaled Agile frameworks such as the Scaled Agile Framework (SAFe), Large-Scale Scrum (LeSS), and Nexus provide approaches for coordinating Agile activities across multiple teams. Hybrid software processes combine selected Agile practices with plan-driven activities to balance flexibility, structure, and project control.

This literature review examines scholarly research and authoritative publications concerning hybrid software development, scaled Agile frameworks, Scrum, and Kanban. It compares their approaches, findings, and limitations and identifies practical research gaps relevant to our AI-Based Maize Disease Detection System (MaizeCare AI).

## 2. Review of Selected Literature

### 2.1 Construction of Hybrid Development Methods

Tell et al. [1] investigated how hybrid software development methods can be constructed systematically. Their research used 1,467 data points from a large practitioner survey. The authors proposed an approach for combining software development practices according to their relevance and level of agreement among practitioners.

The study demonstrates that software teams do not always follow one development methodology exactly as prescribed. Instead, they often combine practices from different approaches to suit their project requirements.

**Relevance to MaizeCare AI:** We can combine Scrum for iteration management, Kanban for workflow visibility, XP practices for software quality, and plan-driven activities for initial planning and risk management.

### 2.2 Goals and Challenges in Hybrid Software Development

Prenner et al. [2] examined the goals and challenges associated with combining Agile and plan-based software development approaches.

Their research highlights potential conflicts between approaches. Plan-driven methods generally emphasize upfront planning and documentation, while Agile approaches emphasize iterative planning and adapting to changing requirements.

Successful hybrid implementation therefore requires understanding the purpose of each selected practice and managing potential conflicts.

**Relevance to MaizeCare AI:** We will establish the project scope, milestones, architecture, and risks early while allowing individual features to evolve through short development iterations.

### 2.3 Comparison of Large-Scale Agile Methods

Edison et al. [3] conducted a systematic literature review comparing large-scale Agile methods, including SAFe, LeSS, Scrum-at-Scale, Disciplined Agile, and the Spotify model.

Their research examined 191 primary studies involving 134 case organizations. The authors identified 31 challenges and 27 success factors associated with large-scale Agile adoption.

The study highlights the importance of understanding the principles and context behind different frameworks instead of selecting a framework only because of its popularity.

**Relevance to MaizeCare AI:** Although our team is small, our project has several interconnected components. We can apply coordination and integration practices inspired by scaled Agile without implementing an entire enterprise framework.

### 2.4 Hybrid Scaling of Agile

Almeida and Blaskovics [4] conducted a systematic literature review on hybrid approaches to scaling Agile in the IT industry. Their review assessed 1,509 studies and selected 38 relevant studies.

Their research discusses the combination of Agile practices with traditional project management and the importance of tailoring processes to organizational and project requirements.

**Relevance to MaizeCare AI:** Our hybrid approach should be tailored to our three-member team, technical responsibilities, and dependencies between the three project components.

### 2.5 Challenges of Agile Methodology Adoption

Meckenstock [5] conducted a systematic literature review examining problems associated with Agile software development. The review analyzed 70 papers and identified 90 issues grouped into 18 themes.

The findings demonstrate that Agile is not automatically successful. Problems such as insufficient stakeholder involvement and time pressure can negatively affect teams, processes, and deliverables.

**Relevance to MaizeCare AI:** We must avoid unrealistic sprint commitments, maintain communication, test completed features, and obtain feedback during sprint reviews.

### 2.6 Critical Success Factors in Large-Scale Agile

Salazar et al. [6] investigated critical success factors and implementation challenges associated with large-scale Agile software development.

Their research emphasizes the importance of organizational coordination, implementation strategies, and appropriate mitigation of challenges.

**Relevance to MaizeCare AI:** We will establish clear responsibilities, rotate the Scrum Master role, document decisions, and use GitHub Projects to improve coordination and accountability.

### 2.7 Scrum Framework

Schwaber and Sutherland [7] define Scrum as a lightweight framework for generating value through adaptive solutions to complex problems.

Scrum is based on empiricism and lean thinking, with transparency, inspection, and adaptation as its foundations.

The Scrum Guide describes accountabilities, events, and artifacts that help teams organize their work. These include the Product Backlog, Sprint Backlog, Increment, Sprint Planning, Daily Scrum, Sprint Review, and Sprint Retrospective.

**Relevance to MaizeCare AI:** We will use one-week sprints, progress check-ins, sprint reviews, and retrospectives to manage our work.

### 2.8 Kanban Method

The Kanban Guide [8] describes Kanban as an approach to managing work through visualization, workflow management, and continuous improvement.

Its practices include visualizing work, limiting work in progress, managing flow, making policies explicit, establishing feedback loops, and improving experimentally.

**Relevance to MaizeCare AI:** We will use GitHub Projects to visualize tasks and track progress through Todo, In Progress, Review, and Done.

## 3. Comparison Matrix

| Source | Problem Addressed | Approach | Evidence or Findings | Limitations |
|---|---|---|---|---|
| Tell et al. [1] | Constructing hybrid development methods | Practitioner survey | 1,467 data points and a systematic construction approach | Survey findings may not represent every project |
| Prenner et al. [2] | Goals and conflicts in hybrid approaches | Systematic mapping study | Identified goals and challenges of hybrid development | Depends on available published studies |
| Edison et al. [3] | Comparing large-scale Agile frameworks | Systematic literature review | 191 studies and 134 organizations | Organizational contexts vary |
| Almeida and Blaskovics [4] | Hybrid scaling of Agile | Systematic literature review | 1,509 studies assessed and 38 selected | Limited by review selection criteria |
| Meckenstock [5] | Problems in Agile adoption | Systematic literature review | 70 papers and 90 identified issues | Not every issue occurs in every project |
| Salazar et al. [6] | Success factors in large-scale Agile | Literature review and organizational comparison | Examined implementation challenges and success factors | Findings may not generalize to small teams |
| Schwaber and Sutherland [7] | Managing complex work through Scrum | Framework guide | Defines Scrum principles, events, and artifacts | Framework guidance rather than empirical proof |
| The Kanban Guide [8] | Managing and improving workflow | Framework guide | Defines visualization, WIP limits, and flow management | Requires adaptation to the team's workflow |

## 4. Synthesis and Discussion

The reviewed literature demonstrates that Agile and hybrid software processes should be selected according to project requirements, team structure, and technical complexity.

Tell et al. [1] and Prenner et al. [2] provide a foundation for combining Agile and plan-driven practices. Their findings support tailoring a process rather than blindly following one methodology.

Edison et al. [3] and Almeida and Blaskovics [4] show that scaling Agile introduces coordination and implementation challenges.

Meckenstock [5] and Salazar et al. [6] further demonstrate that successful Agile adoption requires attention to practical challenges and organizational success factors.

Schwaber and Sutherland [7] provide the framework principles for organizing iterative work through Scrum, while The Kanban Guide [8] explains how workflow visualization and flow management support continuous improvement.

Based on this literature, we select a hybrid process with the following combination:

- **Plan-driven governance:** Initial project scope, architecture, milestones, risk register, and documentation.
- **Scrum:** One-week iterations, sprint planning, progress check-ins, sprint reviews, and retrospectives.
- **Kanban:** Visual task management, workflow monitoring, and work-in-progress awareness.
- **XP:** Code reviews, automated testing, and continuous integration.

This combination will be applied to the diagnosis, PWA, and agricultural advisory components of MaizeCare AI.

## 5. Identified Research Gaps

### 5.1 Limited Context-Specific Evaluation of Hybrid Agile Practices in Small Agricultural Software Teams

Much of the reviewed literature focuses on large organizations, enterprise-level transformations, or general software development.

There is a need to examine how small multidisciplinary teams can coordinate interconnected AI, frontend, and backend components using a lightweight hybrid process.

Our assignment addresses this gap by applying and evaluating a tailored hybrid approach within our three-member MaizeCare AI development team.

### 5.2 Need for Measurable Evaluation of Hybrid Processes

Selecting Agile practices does not automatically demonstrate improved delivery. Teams need evidence showing how workflow management, iteration planning, testing, and continuous improvement affect project performance.

Our assignment addresses this gap by collecting actual sprint velocity, cycle time, burndown, cumulative flow, testing, and retrospective evidence across four iterations.

### 5.3 Balancing Iterative Delivery with Upfront Planning and Technical Quality

AI-based agricultural applications involve interconnected machine-learning models, APIs, user interfaces, offline functionality, and external services.

Changes in one component can affect other components. A purely task-focused Agile process may not provide sufficient attention to architecture, integration dependencies, and project risks.

Our assignment addresses this issue by combining initial architecture and risk planning with iterative implementation, integration testing, and documented quality checks.

## 6. Conclusion

The literature indicates that no single Agile or hybrid framework is universally suitable for every software project.

Successful process selection requires consideration of project size, team capabilities, technical complexity, coordination needs, and organizational constraints.

For MaizeCare AI, we will apply a tailored hybrid process combining plan-driven governance, Scrum, Kanban, and selected XP practices. We will evaluate its practical effectiveness using evidence collected during four iterations rather than relying only on theoretical expectations.

## 7. References

[1] P. Tell, J. Klünder, S. Küpper, D. Raffo, S. MacDonell, J. Münch, D. Pfahl, O. Linssen, and M. Kuhrmann, “Towards the statistical construction of hybrid development methods,” *Journal of Software: Evolution and Process*, vol. 33, no. 1, Art. no. e2315, 2021, doi: 10.1002/smr.2315.

[2] N. Prenner, C. Unger-Windeler, and K. Schneider, “Goals and challenges in hybrid software development approaches,” *Journal of Software: Evolution and Process*, vol. 33, no. 11, Art. no. e2382, 2021, doi: 10.1002/smr.2382.

[3] H. Edison, X. Wang, and K. Conboy, “Comparing methods for large-scale agile software development: A systematic literature review,” *IEEE Transactions on Software Engineering*, vol. 48, no. 8, pp. 2709–2731, 2022, doi: 10.1109/TSE.2021.3069039.

[4] F. Almeida and B. Blaskovics, “Approaches for hybrid scaling of agile in the IT industry: A systematic literature review and research agenda,” *Information*, vol. 15, no. 10, Art. no. 592, 2024, doi: 10.3390/info15100592.

[5] J.-N. Meckenstock, “Shedding light on the dark side: A systematic literature review of the issues in agile software development methodology use,” *Journal of Systems and Software*, vol. 211, Art. no. 111966, 2024, doi: 10.1016/j.jss.2024.111966.

[6] A. M. Salazar, M. Q. Rana, A. C. G. Leyba, M. Saini, O. T. Oladinrin, and A. Lee, “Critical success factors in large-scale agile software development,” *Journal of Architectural Engineering Technology*, vol. 13, no. 2, Art. no. 379, 2024, doi: 10.4172/2168-9717.1000379.

[7] K. Schwaber and J. Sutherland, *The Scrum Guide: The Definitive Guide to Scrum: The Rules of the Game*. Nov. 2020. [Online]. Available: https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf

[8] *The Kanban Guide*, Dec. 2020. [Online]. Available: https://kanbanguides.org/the-kanban-guide/2020.12/
