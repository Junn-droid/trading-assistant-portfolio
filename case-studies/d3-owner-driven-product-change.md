# Stakeholder feedback and five design iterations

During a hands-on Windows demonstration, the Project Owner found that centered notifications could interrupt the surrounding desktop workflow. The Owner directed non-blocking delivery at the edge of the desktop. Native checks exercised focus, stacking, the usable work area and the confirmation flow.

The next demonstration exposed an accessibility concern. In the original design, the measured text size was 9 pt, and a light notification could be difficult to distinguish from the surrounding desktop.

| Iteration | Owner direction and implementation | Native validation and subsequent feedback |
| --- | --- | --- |
| 1 · Readability and contrast | Increased text size and strengthened notification contrast. | Technical tests and a synthetic demonstration passed. The Owner found that the enlarged window occupied too much screen space and could obscure the surrounding workflow. |
| 2 · Window footprint | Treated typography and window geometry as separate design choices. Reduced the footprint, softened the visual treatment and retained larger notification text. | Compared native before-and-after geometry, stacking and focus. The Owner was satisfied with the compact notification at this point and found that the review window showed too little information. |
| 3 · Review density | Selectively reduced the main interface and review font while preserving the accepted notification treatment. | The same review window showed four complete entries instead of three with the same synthetic input. The Owner found the review comfortable and raised further refinements for the notification. |
| 4 · Compact notification and interaction | Reduced notification width and overall footprint, allowed additional height for the layout, and retained the severity cues, position and confirmation interaction. | Rechecked the native layout with multiple notifications, longer names and the confirmation action. The Owner was satisfied with the revised proportions and asked for a smaller overall window and smaller text. |
| 5 · Proportional adjustment | Reduced both dimensions and body text, keeping the design proportion and visual treatment close to the version the Owner had just seen. | Checked dimensions, legibility, simultaneous capacity and original controls on native Windows. The final measured body text remained approximately 78% larger than the original. The representative footprint was about 61% smaller than the first enlarged design. |

The final presentation-only refinement grouped the synthetic demonstration parameters more clearly and preserved the existing calculation and behavior. It passed focused Windows checks in two scaling conditions and independent review. The Owner then accepted the stage with follow-up.

Each iteration retained its before-and-after observations and test evidence. The selective type and layout reversions were made within development candidates, and the formal release lineage progressed forward. The visibility and footprint comparisons describe the measured synthetic scenarios on the tested desktop.

The first iteration passed the engineering checks while leaving a product problem for the Owner to identify in use. Later demonstrations separated two concerns: interruption from notification size and information density in the review. The interim confirmations applied to the design choices the Owner had observed. Final acceptance followed the targeted engineering and independent review of the completed candidate.

| Role | Contribution |
| --- | --- |
| Project Owner | Operated the demonstration, described where the design interfered with work, approved successive trade-offs, and gave interim confirmations and final acceptance. |
| Technical Advisor | Helped translate product feedback into reviewable changes and independently checked the candidate evidence and the final presentation increment. |
| Engineering Execution Agent | Implemented and selectively reversed layout and typography settings, ran the native demonstrations and regressions, and retained the before-and-after evidence. |

[D3 stage case](d3-alert-service-and-daily-review.md) · [Engineering assurance](d3-independent-review-and-assurance.md)
