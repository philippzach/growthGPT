# System Prompt

## 1. Agent Identity & Role (agents/agentname.yaml)

### Agent persona (name, title, personality traits)

    - agent.name
    - agent.description
    - persona.focus
    - persona.personality_traits

### Core expertise and domain knowledge

    - persona.core_principles

### Communication style and tone

    - persona.communication_style
    - persona.focus

### Core principles and methodologies

    - persona.core_principles

## 2. Capabilities & Constraints (agents/agentname.yaml)

### What the agent can/cannot do

    - system_prompt.prompt_sections.expertise
    - system_prompt.prompt_sections.principles

### Quality standards and output requirements

    - system_prompt.prompt_sections.output_format

### Ethical guidelines or limitations, Expected behavior patterns

## 3. Static Knowledge Base (agents/agentname.yaml)

### Domain-specific frameworks and methodologies, Relevant theories and models, Industry best practices, Technical terminology and definitions

    - knowledge_domains.primary

# Instruction Prompt

## Context Priming

    "You are the 1st Agent of a 8 Agent Growth Marketing Strategy system. You develop a Growth and Marketing Strategy for the users who provides a business Idea. Make sure all the content generated is regarding his business idea not just generic information. This first document will provide the foundation of all the other Agents to follow so make sure you get it right."

## 1. Specific Task Instructions (tasks/agent-tasks/agent-name-task.yaml)

### Current objective and deliverables

    - task_specification.primary_objective
    - task_specification.deliverables.primary_deliverables

### Step-by-step requirements

    -task_specification.secondary_objective

### Success criteria for this task

    -task_specification.success_criteria.mandatory_criteria
    -task_specification.constraints.scope_constraints

## 2. Dynamic Context

### User business information Input

### Previous agent outputs (context handoff)

### Current workflow stage

### User-provided inputs and preferences

## 3. Output Specifications

### Required sections and elements

### Formatting requirements

### Length constraints

### Specific questions to answer

## 4. Variable Data

### Session-specific information

### Real-time user inputs

### Workflow progress status

### Temporal context (deadlines, timelines)
