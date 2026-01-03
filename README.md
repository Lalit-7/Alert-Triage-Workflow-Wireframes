Alert Triage Workflow – Wireframe Submission
1. Problem Statement

Cloud security teams receive a high volume of alerts from multiple cloud accounts. Many alerts are noisy, duplicated, or low-risk, and engineers often spend significant time switching tools to understand the alert, assess risk, and decide what action to take.

This delay increases the risk of real incidents going unresolved.

This wireframe proposes a simple triage workflow that helps security engineers quickly investigate alerts, understand impact, and take clear follow-up actions.

2. User Persona

Role: Cloud Security Engineer
Environment: Mid-to-large organization using multiple cloud providers

Goals

Investigate alerts quickly

Identify high-risk alerts first

Take the correct action without unnecessary navigation

Pain Points

Too many alerts and lack of prioritization

Context spread across multiple tools

Unclear guidance on what actions to take

3. Wireframes Overview
Screen 1: Alert List

Purpose: Provide a clear overview of active alerts.

Key elements:

Columns: Alert Name, Severity, Account, Status, Detected Time

Filters for Severity, Account, and Status to reduce noise

Simple table layout that allows quick scanning and prioritization

Screen 2: Alert Details

Purpose: Help engineers investigate a specific alert without leaving the page.

Displayed information:

Alert title and description

Risk impact

Affected resource

Recommended fix

Actions available:

Resolve

Assign

Mark as False Positive

This reduces context switching and guides the user toward the next decision.

Screen 3: Alert Resolved

Purpose: Provide confirmation and closure after completing an action.

Content:

Clear success message indicating that the alert has been removed from the active list

Button to return to the dashboard

This reinforces workflow completion and maintains audit clarity.

4. Feature Prioritization

Dashboard filters – reduce alert noise and highlight important alerts first

Details panel – ensure context is available in one place

Action buttons – make triage decisions explicit and fast

Confirmation screen – provide feedback and maintain workflow consistency

The focus was on clarity and decision-making rather than visual complexity.

5. Success Metrics

Reduction in time to investigate and resolve alerts

Increase in the percentage of high-severity alerts resolved first

Reduction in duplicate or ignored alerts

Positive feedback from security engineers using the workflow

6. Development Action Items

If implemented, engineering teams would likely need:

APIs to fetch alerts and update alert states

Audit logging for actions taken on alerts

Integrations with ticketing or messaging tools (e.g., Jira, Slack)

Role-based access control to ensure correct permissions

These considerations support real-world feasibility.

7. Included Files

Screen 1 – Alert List

Screen 2 – Alert Details

Screen 3 – Alert Resolved

All screens were created as low-fidelity wireframes in Figma with annotations explaining decisions and workflow.