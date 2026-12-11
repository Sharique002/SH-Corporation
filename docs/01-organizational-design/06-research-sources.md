# Mission 01 — Research Source Register

**Research date:** 11 December 2026  
**Purpose:** Record primary references used for organizational design.  
**Caution:** Product documentation demonstrates documented product behavior, not proof that a product is best for SH Corporation.

## 1. Organizational design

### SHRM — Core Elements of Organizational Design and Steps of Change Management
https://www.shrm.org/in/topics-tools/workplace/key-steps-organizational-design-change-management

**Used for:** Organizational design considers how work is grouped, decision rights, information flow, coordination, accountability, people systems, culture and technology. It discusses functional, divisional, matrix and network-based structures.

**Assessment:** Professional HR guidance; useful framing, not a blueprint for AI companies.

## 2. Organizational records and hierarchy

### Frappe HR — Organizational Chart
https://docs.frappe.io/hr/organizational-chart

**Used for:** Organizational charts derived from an employee's `Reports To` relationship; people without a manager appear at the first level; chart nodes expose designation and employee details.

### Frappe HR — Department
https://docs.frappe.io/hr/department

**Used for:** Department records and hierarchy; department disablement rather than deletion to preserve links in historical records.

### Frappe HR — Employee
https://docs.frappe.io/hr/employee

**Used for:** Employee record concepts, including department, designation and reporting manager.

**Assessment:** These sources inform domain concepts. SH Corporation is not adopting Frappe HR or its database schema wholesale.

## 3. Multi-agent coordination and workflow patterns

### Microsoft Agent Framework — Workflow orchestrations
https://learn.microsoft.com/en-us/agent-framework/workflows/orchestrations/

**Used for:** Sequential, concurrent, handoff, group-chat and manager-led orchestration patterns.

### Microsoft Agent Framework — Workflow capabilities
https://learn.microsoft.com/en-us/agent-framework/user-guide/workflows/core-concepts/overview

**Used for:** Agents as workflow participants, checkpoints/resuming, observability and multi-agent coordination patterns.

### Microsoft Agent Framework — Human-in-the-loop
https://learn.microsoft.com/en-us/agent-framework/workflows/human-in-the-loop

**Used for:** Request/response interactions that pause for external human input and can resume using workflow checkpoint state.

**Assessment:** Useful coordination and approval patterns. These documents do not select the framework for SH Corporation; framework comparison belongs to Mission 02 and Mission 04.

## 4. AI governance and risk

### NIST — AI Risk Management Framework
https://www.nist.gov/itl/ai-risk-management-framework

**Used for:** Risk governance, mapping, measurement and management as a lifecycle concern.

### OWASP — Top 10 for Agentic Applications (2026)
https://genai.owasp.org/top-10-for-agentic-applications-2026/

**Used for:** Agent goal hijack, tool misuse, identity/privilege abuse, supply-chain risks, unexpected code execution, memory/context poisoning, insecure inter-agent communication, cascading failures, human-agent trust exploitation and rogue agents.

**Assessment:** Security engineering will be researched in depth in the security mission. This organizational document uses these references to motivate explicit authority, delegation and independent review.

## 5. Source handling rules

Before implementation decisions:
- recheck documentation and supported versions;
- inspect source repositories, licenses and release activity;
- distinguish vendor-documented features from independently validated behavior;
- capture access dates and versions where available;
- record rejected candidates and reasons;
- do not use marketing claims as performance evidence.

## 6. Research limitations

This is an architectural research synthesis. It did not empirically compare real-world organizations, benchmark an AI workforce, validate model organizational reasoning or measure productivity gains. The proposed organizational model is a reasoned starting point for SH Corporation and requires founder review.
