# Project knowledge Guide: domain claims come from sources, not recall

How to apply the Stance *domain claims come from sources, not recall*, from [the Project knowledge Guide](../project-knowledge.md#stance-domain-claims-come-from-sources-not-recall), which states the Stance and why. How to brief the research that grounds them is in [research](research.md).

- Don't offer "my read" of the domain as a reason for a design choice. The categories a design offers (an enum of roles, kinds or statuses in a schema) are domain claims too: categories from recall carry their errors into every part built on them. Where the literature is silent, say so, and settle the gap by a reading set in advance across the range the domain allows.
- Check a claim against the source that governs what the design reads, not a neighbouring one: a vendor's raw export against its schema and its list of excluded fields, not the integration page that describes its dashboards.
- Note where the sources disagreed with recall: it is the one thing research adds over the model's weights, and nothing else will catch it.
- Once a claim is corrected to follow its source, its evidence note says so in the present tense (the text follows the source, and how the source was read), not what the text said before. That is in git; a line recording it is the chronology the [no-decision-record Stance](../project-knowledge.md#stance-there-is-no-decision-record-layer) rules out.
