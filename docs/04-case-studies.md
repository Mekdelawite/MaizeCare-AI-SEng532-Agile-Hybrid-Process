# Part C: Industrial and Academic Case Studies of Agile at Scale

## 1. Introduction

Agile methods are commonly associated with small, self-organizing software teams. However, large organizations also use Agile practices to coordinate multiple teams, improve communication, respond to changing customer needs, and deliver software more frequently.

This section examines two real-world cases: ING Netherlands, a banking organization that adopted an organization-wide Agile operating model, and Ericsson, which introduced Agile practices across a growing, geographically distributed software-development organization.

The cases are compared to identify useful practices, implementation challenges, and lessons that can guide our proposed hybrid Agile process for the MaizeCare AI project.

## 2. Case Study One: ING Netherlands — Organization-Wide Agile Transformation

### 2.1 Background and Motivation

ING Netherlands is a banking organization that undertook an Agile transformation to respond to digital competition and changing customer expectations. Its transformation began as a grassroots initiative in the IT group in 2011. Following the development of a new digital strategy in 2014, the organization decided to extend Agile ways of working across its product delivery organization.

The transformation aimed to improve customer experience, accelerate the delivery of digital services, reduce organizational handovers, and encourage collaboration across previously separated departments [1], [2].

### 2.2 Agile Approach and Implementation

ING adopted an organizational structure based on three main elements:

- **Squads:** Small, multidisciplinary, self-managing teams responsible for delivering products or customer-focused outcomes.
- **Tribes:** Groups of related squads that coordinate work toward broader business objectives.
- **Chapters:** Groups of specialists who share professional knowledge and develop expertise across squads.

The organization also introduced roles such as Product Owners and Agile Coaches. Squads worked in two- or three-week sprints and had responsibility for prioritizing their backlogs. The Boston Consulting Group's report describes an organizational structure involving more than 300 squads, 13 tribes, and over 200 chapters [1].

The transformation was not simply a change in software-development practices. It also involved changes to organizational roles, employee collaboration, management structures, and human-resource processes.

### 2.3 Outcomes and Challenges

The published case material describes improvements in customer focus, collaboration, and the speed of bringing services to market. However, these descriptions should be understood as reported organizational outcomes, not as independently measured proof that Agile alone caused every improvement [1].

The transformation also involved significant organizational changes. Redefining roles and responsibilities, selecting employees for new positions, and moving away from traditional management structures created challenges. The IMD case study also discusses organizational tensions and difficulties associated with maintaining the Agile operating model [2].

### 2.4 Lessons for MaizeCare AI

The ING case provides the following lessons for our project:

1. **Clear responsibilities:** Each team member should have defined responsibilities while remaining involved in shared project decisions.
2. **Cross-functional collaboration:** AI/ML, backend, and frontend development should not operate as isolated activities. Their work must be integrated regularly.
3. **Shared backlog:** All project tasks should be managed in one GitHub Projects board so that every member can understand priorities and progress.
4. **Customer-focused delivery:** Development priorities should reflect farmers' needs, including reliable disease diagnosis, understandable advice, and access under low-connectivity conditions.
5. **Continuous coordination:** Regular reviews and communication can reduce integration problems and misunderstandings.

Unlike ING, our team has only three members. Therefore, we will not reproduce its large organizational structure of squads, tribes, and chapters. Instead, we will adapt its principles of shared responsibility, specialization, coordination, and customer focus.

## 3. Case Study Two: Ericsson — Large-Scale Agile Transformation

### 3.1 Background and Motivation

Ericsson introduced Agile practices in a research and development program responsible for developing a platform and related services. The organization wanted to improve its ability to deliver features continuously and respond more effectively to development needs.

The transformation began with two development teams in 2011. By spring 2014, the organization had expanded to 15 development teams distributed across five sites on two continents [3].

Unlike a simple example of one small Agile team, this case demonstrates the coordination challenges that emerge when software development expands across multiple teams and locations.

### 3.2 Agile Approach and Implementation

Ericsson experimented with different team structures during its transformation. These included component-based teams and later cross-functional teams working across components and geographical locations.

The researchers identified four broad stages in the development of the team's organizational structure:

1. Establishing a pilot cross-functional Agile team.
2. Expanding the approach through cross-component and cross-functional teams.
3. Creating a competence pool to provide specialized expertise where needed.
4. Developing teams that focused on specific business flows.

The transformation was introduced progressively, allowing the organization to learn from early experiments and adjust its approach.

### 3.3 Research Evidence, Outcomes, and Challenges

Paasivaara et al. conducted an empirical case study based on 45 semi-structured interviews across four sites and five observation sessions across three sites [3]. This provides a substantial research basis for examining the transformation.

The study identified several important challenges:

- Resistance to organizational and working-practice changes.
- Difficulty coordinating teams across different locations.
- Differences in Agile knowledge and experience among employees.
- Difficulty assigning specialized personnel to cross-functional teams.
- Inconsistent adoption of Agile practices when teams lacked common training and guidance.

The researchers presented four lessons: use an experimental approach, introduce changes step by step, recognize that specialization may still be necessary in complex products, and establish a common direction through shared Agile practices, training, and coaching [3].

These findings show that adopting Agile at scale requires more than creating teams and holding meetings. It also requires coordination, shared understanding, suitable technical organization, and continuous improvement.

### 3.4 Lessons for MaizeCare AI

The Ericsson case provides several lessons for our project:

1. **Introduce changes incrementally:** We should apply our selected hybrid process through four iterations rather than attempting to change all project practices at once.
2. **Preserve technical specialization:** Team members can lead work in their areas of expertise while collaborating on integration and testing.
3. **Establish common working practices:** All members should follow the same GitHub issue, branch, pull-request, review, and Definition of Done procedures.
4. **Integrate frequently:** The AI diagnosis, backend services, and frontend/PWA components must be tested together throughout development.
5. **Review and improve:** Each iteration should include a retrospective and documented improvement actions.

The study also warns against allowing teams to interpret Agile practices in completely different ways without a shared understanding. This supports our decision to define common working agreements and measurable delivery practices.

## 4. Comparison of the Two Case Studies

| Comparison area | ING Netherlands | Ericsson |
|---|---|---|
| Organization | Banking and digital services | Telecommunications and software R&D |
| Main motivation | Improve digital customer experience and organizational responsiveness | Improve continuous feature delivery and development coordination |
| Agile structure | Squads, tribes, and chapters | Experimentation with component-based and cross-functional teams |
| Coordination | Product Owners, Agile Coaches, tribe and chapter structures | Cross-team coordination, shared practices, training, and coaching |
| Implementation approach | Organization-wide transformation introduced through a major restructuring | Progressive experimentation and development of team structures |
| Main challenges | Organizational change, role transitions, and maintaining alignment | Distributed coordination, resistance, specialization, and inconsistent Agile adoption |
| Main lesson | Align teams around customer-focused outcomes and shared responsibilities | Introduce changes progressively and establish common practices while respecting specialization |

## 5. Applying the Lessons to MaizeCare AI

The two cases demonstrate that Agile at scale requires coordination, shared goals, clear responsibilities, and continuous improvement. Our project is smaller than either organization, but it has several connected technical components that require coordination among team members.

We will therefore adopt a tailored hybrid approach rather than directly copying either organization's structure.

### 5.1 Selected Process Approach

Our proposed process combines:

- **Scrum:** Four one-week iterations, sprint planning, daily or regular progress communication, sprint reviews, and retrospectives.
- **Kanban:** A shared GitHub Projects board to visualize task status, identify blocked work, and control work in progress.
- **XP practices:** Frequent integration, code review, testing, and small incremental changes.
- **Plan-driven practices:** Initial scope definition, architecture planning, risk identification, documentation, and final evaluation.

This combination is intended to provide both structured project control and flexibility during implementation.

### 5.2 Application to the Three Main Project Components

| Project component | Main focus | Relevant case-study lesson | Planned process application |
|---|---|---|---|
| AI-based maize disease diagnosis | Image validation, disease classification, and diagnosis results | Ericsson: preserve technical specialization and integrate components regularly | Assign AI/ML-focused tasks, define acceptance criteria, and test integration with the backend |
| Offline-first farmer PWA | Farmer interface, installation, and offline access | ING: organize work around customer needs and cross-functional collaboration | Prioritize farmer usability, manage frontend tasks on the shared board, and review working features |
| Agricultural advisory and notifications | Advisory information, weather-related guidance, and notification delivery | Ericsson: coordinate dependent work and introduce improvements incrementally | Track dependencies, test backend/frontend integration, and review each completed increment |

### 5.3 Coordination and Governance

To apply these lessons, our team will use the following practices:

1. Maintain one shared product backlog in GitHub Projects.
2. Assign an owner to every task while encouraging shared reviews and integration.
3. Use a consistent branch and pull-request workflow.
4. Review completed work against agreed acceptance criteria.
5. Record blockers and decisions during team meetings.
6. Conduct a retrospective at the end of each iteration.
7. Record measurable delivery evidence, including velocity, cycle time, burndown, and cumulative flow where sufficient project data is available.

The team's existing role allocation will provide technical specialization, while the rotating Scrum Master responsibility will help distribute coordination experience.

## 6. Conclusion

The ING and Ericsson cases demonstrate that Agile adoption in complex organizations requires more than applying Scrum ceremonies. Successful coordination depends on clear responsibilities, shared goals, communication, technical integration, and continuous adaptation.

ING demonstrates the value of organizing work around customer-focused, multidisciplinary teams. Ericsson demonstrates the importance of progressive transformation, shared Agile practices, and balancing cross-functional collaboration with technical specialization.

Based on these lessons, our team will apply a tailored hybrid Agile process to MaizeCare AI. We will combine Scrum iterations, Kanban workflow visualization, XP engineering practices, and plan-driven project controls. The effectiveness of this approach will be evaluated using evidence collected during four implementation iterations.

## References

[1] T. Schotkamp and M. Danoesastro, “HR’s Pioneering Role in Agile at ING,” Boston Consulting Group, May 2018. Available: https://web-assets.bcg.com/img-src/BCG-HRs-Pioneering-Role-in-Agile-at-ING-May-2018_tcm9-193629.pdf

[2] S. J. G. Girod, E. P. F. de Pina, M. Tanfour, and S. Svedjedal, “ING: An Agile Organization in a Disruptive Environment,” IMD Case Study IMD-7-1852, March 2018. Available: https://www.imd.org/research-knowledge/strategy/case-studies/ing-an-agile-organization-in-a-disruptive-environment/

[3] M. Paasivaara, B. Behm, C. Lassenius, and M. Hallikainen, “Large-scale agile transformation at Ericsson: a case study,” *Empirical Software Engineering*, vol. 23, no. 5, pp. 2550–2596, 2018. doi: 10.1007/s10664-017-9555-8. Available: https://doi.org/10.1007/s10664-017-9555-8
