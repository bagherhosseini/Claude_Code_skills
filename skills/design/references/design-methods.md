# Design Methods for Intentional Design

Methods and frameworks for anticipating consequences and designing with intentionality.

## Second-Order Thinking

### Overview

First-order thinking focuses on solving immediate problems without considering consequences. Second-order thinking enables thinking through problems in the second, third, or nth order by asking "and then what?" repeatedly.

### Process

1. **Define the feature or change** being considered
2. **Identify direct users** and their immediate outcomes
3. **Ask "and then what?"** for each outcome
4. **Identify indirect users** - people affected who don't directly use the product
5. **Map consequences** for both user groups
6. **Continue asking** "and then what?" for 3-5 levels

### Example: Navigation App Smart Routing

**Direct Users:**

- Feature: Smart routing based on traffic
- First-order: Users receive fastest route
- Second-order: Users avoid traffic
- Third-order: Users arrive faster

**Indirect Users (Neighborhood Residents):**

- First-order: More cars routed through residential streets
- Second-order: Drivers anxious about traffic drive faster
- Third-order: Streets become unsafe for children/pedestrians
- Fourth-order: Residents can't prevent algorithm-driven traffic

### Application

Use second-order thinking during:

- Feature specification
- Design reviews
- Sprint planning
- Post-launch monitoring

---

## Futures Wheel

### Overview

A structured brainstorming exercise to organize thinking about future developments. Created by Jerome C. Glenn, it maps direct and indirect consequences in a visual format.

### Process

1. **Place the change** at the center of the wheel
2. **Identify first-level consequences** - events directly following the change
3. **Position first-level items** in a ring around the center
4. **Identify second-level consequences** - indirect effects of first-level items
5. **Position second-level items** around their parent consequences
6. **Continue** for 3-4 levels as needed

### Template

```
                    [2nd Level]
                         |
                    [1st Level]
                         |
    [2nd]---[1st]---[CHANGE]---[1st]---[2nd]
                         |
                    [1st Level]
                         |
                    [2nd Level]
```

### Categories to Consider

For each level, consider consequences in:

- **Social**: Community, relationships, culture
- **Economic**: Money, jobs, markets
- **Psychological**: Mental health, behavior, habits
- **Environmental**: Resources, sustainability
- **Political**: Power, policy, governance
- **Technical**: Related systems, dependencies

---

## Pre-Mortems

### Overview

Opposite of a postmortem. Imagine the project has already failed, then work backward to understand how failure might be prevented. Based on prospective hindsight.

### Process

1. **Announce the scenario**: "It's 6 months from now. The project has failed spectacularly."
2. **Individual reflection**: Each team member writes how the failure happened
3. **Share failures**: Go around the room sharing scenarios
4. **Categorize risks**: Group similar failure modes
5. **Prioritize**: Rank by likelihood and severity
6. **Mitigate**: Develop prevention strategies
7. **Update plan**: Incorporate mitigations into project plan

### Failure Categories to Consider

**User Harm:**

- How could vulnerable users be hurt?
- What abuse scenarios are possible?
- Where might privacy be compromised?

**Technical Failure:**

- What dependencies could break?
- Where are performance bottlenecks?
- What security vulnerabilities exist?

**Business Failure:**

- Why might users not adopt this?
- What competitive pressures could emerge?
- Where are resource constraints?

**Ethical Failure:**

- How could this erode trust?
- What unintended behaviors could emerge?
- Where might values be compromised?

---

## Consequence Scanning

### Overview

A lightweight agile practice for considering potential consequences of product work. Designed to fit into existing sprint ceremonies.

### Process (30-60 minutes)

1. **List features** being developed this sprint
2. **For each feature, brainstorm:**
   - Intended effects
   - Unintended positive effects
   - Unintended negative effects
3. **Categorize unintended effects:**
   - Unlikely but severe
   - Likely but mild
   - Likely and severe (prioritize)
4. **Decide action:**
   - Continue as planned
   - Modify design
   - Add monitoring
   - Conduct more research
   - Stop/reconsider

### Question Prompts

- Who could be harmed by this feature?
- How could an adversary misuse this?
- What happens if this scales 100x?
- Who is excluded from benefits?
- What data is being collected/exposed?

---

## Ethical Risk Assessment

### Overview

A systematic evaluation of ethical risks associated with product decisions.

### Risk Dimensions

**Privacy Risk:**

- What data is collected?
- Who has access?
- How long is it retained?
- Can users control it?

**Autonomy Risk:**

- Are users making free choices?
- Is there manipulative design?
- Can users easily exit?
- Are defaults respectful?

**Fairness Risk:**

- Who benefits and who is harmed?
- Are outcomes equitable?
- Are there accessibility barriers?
- Is there algorithmic bias?

**Safety Risk:**

- Can this cause physical harm?
- Can this cause psychological harm?
- Are vulnerable users protected?
- Is abuse potential mitigated?

**Transparency Risk:**

- Is the system understandable?
- Are decisions explainable?
- Is data usage clear?
- Are terms honest?

### Risk Matrix

| Risk               | Likelihood   | Severity     | Priority |
| ------------------ | ------------ | ------------ | -------- |
| [Risk description] | Low/Med/High | Low/Med/High | Score    |

Priority = Likelihood × Severity

---

## Inclusive Design Sprint

### Overview

A modified design sprint format that centers marginalized users and edge cases.

### Day 1: Understand

- Map the problem from multiple perspectives
- Include voices often excluded
- Identify vulnerable user groups
- Research edge cases and abuse scenarios

### Day 2: Diverge

- Generate solutions with accessibility first
- Consider diverse user contexts
- Brainstorm both benefits and risks
- Include "how might this fail?" thinking

### Day 3: Converge

- Evaluate ideas against inclusive criteria
- Prioritize solutions that work for edge cases
- Conduct consequence scanning
- Select direction with risk awareness

### Day 4: Prototype

- Build with accessibility in mind
- Include friction where beneficial
- Design clear opt-outs
- Create for diverse contexts

### Day 5: Test

- Test with diverse users
- Include users with disabilities
- Observe unintended interactions
- Gather feedback on trust and comfort

---

## Quick Reference: Questions to Ask

### Before Building

- Who could be harmed?
- What's the worst-case misuse scenario?
- Who aren't we thinking about?
- What happens at scale?

### During Building

- Is this choice serving users or metrics?
- Are we adding appropriate friction?
- Is this transparent and honest?
- Would we be proud to explain this publicly?

### After Building

- Are outcomes matching intentions?
- What unintended effects are emerging?
- Who is being excluded or harmed?
- How should we adapt?
