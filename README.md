# Alert Triage Workflow – Wireframe Submission

## 1. Problem Statement

Cloud security teams face critical operational challenges in managing alert fatigue at scale. Organizations leveraging multiple cloud providers (AWS, GCP, Azure) generate hundreds of security alerts daily, creating a bottleneck in the incident response process.

**Key Issues:**
- **Alert Fatigue**: A high volume of alerts with poor prioritization leads to decision paralysis and slower response times
- **Tool Fragmentation**: Security engineers switch between multiple systems (cloud consoles, SIEM, ticketing systems) to investigate a single alert, introducing context loss and manual errors
- **Unclear Remediation Paths**: Many alerts lack actionable guidance, forcing engineers to rely on tribal knowledge or external documentation
- **Compliance Risk**: Unresolved high-severity alerts increase exposure to data breaches and regulatory violations

This design proposes a consolidated alert triage workflow that eliminates friction from the investigation and resolution process, enabling security teams to respond faster and focus on high-impact incidents.

---

## 2. User Persona

**Title**: Cloud Security Engineer  
**Organization Size**: Mid-to-large enterprises (500+ employees)  
**Environment**: Multi-cloud architecture (AWS, GCP, Azure)  
**Experience Level**: 2-5 years in cloud security, intermediate to advanced technical skills  

### Primary Goals
1. Quickly assess alert severity and business impact
2. Prioritize high-risk alerts over noise
3. Execute remediation without context switching
4. Maintain audit trails of actions taken

### Pain Points
- **Alert Overload**: Receives 50-200+ alerts per day with inconsistent severity classifications
- **Cognitive Load**: Must mentally correlate alert details across multiple tool interfaces
- **Decision Uncertainty**: Lacks clear guidance on whether to resolve, dismiss, or escalate
- **Time Pressure**: MTTR (Mean Time To Resolution) expectations of 4-6 hours for critical alerts
- **Accountability Gaps**: Difficulty tracking who did what, when, and why for compliance audits

### Key Behaviors
- Prioritizes alerts by severity over temporal sequence
- Prefers single-screen workflows to reduce cognitive overhead
- Relies on clear, actionable recommendations from security tools
- Values audit trails for post-incident analysis

---

## 3. Wireframe Design Analysis

### **Screen 1: Alert List Dashboard**

**Purpose**: Serve as the single entry point for all active alerts, allowing engineers to scan, filter, and prioritize at a glance.

**Design Rationale**:
- **Table Layout**: A structured, column-based view mirrors common security tools (Splunk, Datadog) and reduces learning curve for new users
- **Strategic Filtering**: Multi-dimensional filters (Severity, Account, Status) enable rapid segmentation without overwhelming the interface
- **Severity-First Sorting**: Critical and High alerts appear at the top, ensuring dangerous issues are never overlooked
- **Temporal Context**: "Detected Time" column provides historical context and helps identify patterns (e.g., recurring failures)
- **Account Visibility**: Shows which cloud account is affected, critical for multi-cloud environments with different risk profiles

**Key Elements**:
| Column | Purpose |
|--------|---------|
| **Alert Name** | Clear, human-readable description of the security issue |
| **Severity** | Risk classification (Critical, High, Medium, Low) |
| **Account** | Cloud account/environment where the alert was triggered |
| **Status** | Current state (Open, Investigating, Resolved) |
| **Detected Time** | When the alert was first triggered |

**Interaction Model**: Clicking any alert opens Screen 2 (Details Panel) without leaving the dashboard, preserving context.

![Alert List Dashboard](Figma%20Screens/Screen%201%20-%20Alert%20List.png)

---

### **Screen 2: Alert Details Panel**

**Purpose**: Provide complete context and actionable remediation guidance on a single screen, eliminating tool-switching during investigation.

**Design Rationale**:
- **Information Hierarchy**: Critical details (Title, Description, Risk Impact) are presented first, allowing rapid risk assessment
- **Actionable Guidance**: "Recommended Fix" section provides prescriptive steps, reducing time spent researching solutions
- **Decision Buttons**: Three clear action options guide the user's next step without ambiguity

**Content Structure**:
- **Alert Title**: Concise, technical name of the security issue (e.g., "Public S3 Bucket Publicly Accessible")
- **Description**: Plain-language explanation of what triggered the alert and why it matters
- **Risk Impact**: Quantified business impact (e.g., "High Data Exposure") to justify urgency
- **Affected Resource**: Specific resource identifier enabling engineers to locate and fix the issue (e.g., bucket name, role ARN)
- **Recommended Fix**: Step-by-step remediation instructions aligned with security best practices

**Action Buttons**:
| Action | Use Case |
|--------|----------|
| **Resolve** | Engineer has confirmed the issue and completed remediation |
| **Assign** | Alert requires investigation by a specialist; delegate to team member |
| **Mark as False Positive** | Alert was triggered by approved configuration (e.g., intentionally public bucket for static website) |

![Alert Details Panel](Figma%20Screens/Screen%202%20-%20Alert%20Details.png)

**Design Advantage**: All information fits on one screen, eliminating the need to context-switch to external tools.

---

### **Screen 3: Alert Resolved Confirmation**

**Purpose**: Provide clear confirmation that the alert has been removed from the active queue, reinforcing successful workflow completion.

**Design Rationale**:
- **Visual Closure**: A full-screen confirmation message provides psychological confirmation that the task is complete
- **Audit Trail**: Implicit logging that the engineer has reviewed and resolved the alert
- **Navigation Clarity**: "Return to Dashboard" button prevents users from becoming lost or stuck

**Content**:
- Success message confirming the alert's new status
- Clear return path to the dashboard for the next alert

![Alert Resolved Confirmation](Figma%20Screens/Screen%203%20-%20Alert%20Resolved.png)

**User Psychology**: This screen prevents doubt about whether the action was actually saved, a critical detail for high-stakes security workflows.

---

## 4. Feature Prioritization

The design prioritizes **speed and certainty** over visual sophistication. Features are ordered by impact on MTTR:

| Priority | Feature | Impact | Rationale |
|----------|---------|--------|-----------|
| **P0** | Dashboard with filterable list | Reduces time to find critical alerts by 60-70% | Directly addresses alert fatigue; enables risk-based triage |
| **P0** | Details panel with all context | Eliminates context-switching cost (3-5 min saved per alert) | Engineers don't need to leave the tool; reduces errors from missing context |
| **P0** | Action buttons (Resolve, Assign, False Positive) | Removes decision paralysis; enables one-click triage | Clear next-steps guide users even under time pressure |
| **P1** | Recommended fix guidance | Reduces time to solution by 40-50% | Non-expert engineers can resolve issues independently |
| **P1** | Confirmation screen | Ensures audit trail; prevents duplicate actions | Compliance and operational safety |
| **P2** | Multi-cloud account visibility | Supports organizational scaling | Important for mature security teams but not blocking |

**Design Philosophy**: Clarity and decisiveness are valued over aesthetic complexity. Every UI element serves a functional purpose.

---

## 5. Success Metrics

### Quantitative Metrics
| Metric | Current State | Target (3-6 months) | Target (12 months) |
|--------|---------------|-------------------|-------------------|
| **Mean Time to Resolution (MTTR)** | 4-6 hours | 1.5-2 hours | < 1 hour |
| **Alert Investigation Time** | 15-20 min per alert | 5-7 min per alert | 2-3 min per alert |
| **High-Severity Resolution Rate** | 60% | 85% | 95% |
| **False Positive Handling** | Inconsistent | 70% identified correctly | 90% identified correctly |
| **Tool Context Switches** | 3-4 per alert | 0-1 per alert | 0 per alert |

### Qualitative Metrics
- **User Satisfaction**: Post-launch survey targeting 4.0+ out of 5.0 rating
- **Adoption Rate**: Target 90%+ of security engineers using workflow within 1 month
- **Confidence Score**: Engineers report "high confidence" in alert decisions (80%+ reporting)
- **Compliance Feedback**: Auditors confirm detailed audit logs are available for incident review

---

## 6. Development Action Items

### Backend / API Requirements
- [ ] **Alert Ingestion Pipeline**: Build APIs to ingest alerts from multiple cloud SIEM sources (CloudTrail, Cloud Audit Logs, VPC Flow Logs, etc.)
- [ ] **Alert Deduplication Engine**: Implement logic to identify and merge duplicate alerts across accounts and timeframes
- [ ] **Severity Scoring Algorithm**: Develop automated severity classification based on risk factors (resource type, data sensitivity, exposure)
- [ ] **Recommended Fix Repository**: Create a knowledge base mapping alert types to remediation steps; include links to documentation

### Frontend / UX Implementation
- [ ] **Responsive Dashboard UI**: Build the alert list with client-side filtering and sorting for low-latency experience
- [ ] **Details Slide-Out Panel**: Implement side panel that opens alert details without page navigation
- [ ] **Real-Time Status Updates**: Ensure alert status changes reflect immediately across all views (dashboard, details, history)

### Infrastructure & Security
- [ ] **Role-Based Access Control (RBAC)**: Enforce permissions so engineers can only view/action alerts within their scope
- [ ] **Audit Logging**: Log every action (Resolve, Assign, False Positive) with timestamp, user ID, and justification
- [ ] **Data Encryption**: Ensure alert data (especially resource IDs and affected systems) is encrypted in transit and at rest
- [ ] **Multi-Tenancy**: Design for multiple teams/accounts if supporting larger organizations

### Integration & Testing
- [ ] **Third-Party Integrations**: Build connectors to Slack, Jira, and PagerDuty for notifications and escalation
- [ ] **Playbook Integration**: Link alerts to automated remediation playbooks for common issues (e.g., auto-restrict public S3 bucket)
- [ ] **Performance Testing**: Ensure dashboard loads in < 2 seconds with 10,000+ alerts
- [ ] **Security Testing**: Conduct penetration testing and access control validation before production launch

### Analytics & Monitoring
- [ ] **Alert Metrics Dashboard**: Track MTTR, resolution rates, and user engagement in real-time
- [ ] **Usage Analytics**: Monitor feature adoption and identify bottlenecks in the workflow
- [ ] **Feedback Loop**: Implement in-app feedback mechanism to collect user suggestions for continuous improvement

---

## 7. Design Decisions & Trade-offs

### Why Low-Fidelity Wireframes?
Low-fidelity designs force focus on **workflow and information architecture** rather than visual polish. This allows rapid iteration based on user feedback before investing in high-fidelity design.

### Why a Tabular Dashboard vs. Card-Based UI?
- **Tables enable rapid scanning**: Users can compare severity, account, and status across multiple alerts in seconds
- **Sorting and filtering are native to tables**: No custom UX required for common operations
- **Familiarity**: Security engineers already use similar tools (Splunk, DataDog, cloud consoles)

### Why No Real-Time Auto-Refresh?
Auto-refresh introduces cognitive disruption (alert list jumping while reading) and consumes resources. Manual refresh is sufficient given typical MTTR windows.

---

## 8. Included Artifacts

This submission includes three low-fidelity wireframe screens, each with annotations explaining design decisions:

1. **Screen 1 – Alert List**: Dashboard view with filtering and prioritization
2. **Screen 2 – Alert Details**: Detailed view with contextual information and action buttons
3. **Screen 3 – Alert Resolved**: Confirmation screen for workflow closure

All screens were created in **Figma** to enable rapid prototyping and collaboration with stakeholders.

---

## 9. Next Steps

### For Stakeholders
1. Validate problem statement and user persona with actual security teams
2. Prioritize backend systems (alert ingestion, deduplication, severity scoring)
3. Identify high-value integrations (Slack, Jira, ticketing systems)

### For Product Team
1. Conduct 5-10 user interviews with cloud security engineers to validate design assumptions
2. Create interactive prototype in Figma or similar tool for user testing
3. Define technical architecture for multi-cloud alert aggregation

### For Engineering Team
1. Assess existing infrastructure for alert ingestion and storage
2. Design schema for alert metadata (severity, account, resource type, etc.)
3. Plan phased rollout starting with single cloud provider before multi-cloud support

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