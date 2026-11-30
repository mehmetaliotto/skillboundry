---
name: audit-accessible-interface
description: "Inspect an interface for observable visual, keyboard and assistive-technology barriers in a specific user flow."
---
<!-- coderabbit-ai-generated:v1 -->


# Audit Accessible Interface

Start with the user's primary task and target viewports. Inspect the actual rendered interface and semantic structure. Use keyboard-only navigation to test focus order, visible focus, labels, error association, dialogs and escape behavior. Verify that actions and status are not conveyed by color alone and that controls have accessible names.

Check contrast and responsive overflow with suitable tools when available; distinguish automated findings from direct observations. Treat live regions, screen-reader behavior and platform-specific interactions as unverified unless actually tested.

Report each reproducible barrier, affected user, severity and evidence with a concrete acceptance condition. A clean automated scan alone is not proof of accessibility.
