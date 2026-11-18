# Source-linked document review worksheet

Original Fone review worksheet. Version 1.0, prepared 2026-10-27.

## Evidence boundary

This worksheet supports a proposed custom implementation. The associated product is an unimplemented blueprint. All deployment cases below are **Not run**. Expected outcomes are acceptance proposals, not observed results.

## Decisions to fill in

- Parser and returned location fields | To fill
- Document version identity | To fill
- Page units and rotation behavior | To fill
- Field list and keyboard navigation | To fill
- Correction history retention | To fill
- Approval and reprocessing policy | To fill

## Proposed review cases

| Case | Setup | Expected outcome | Result | Owner and evidence |
| --- | --- | --- | --- | --- |
| Rotated page | Source region is on a rotated page | Highlight remains aligned with the evidence | Not run | To fill |
| Missing location | Parser supplies text without a region | UI labels text-only evidence without inventing a box | Not run | To fill |
| Keyboard-only review | Use no pointer to select or edit fields | All required review actions remain reachable | Not run | To fill |
| Color unavailable | Review without relying on colored status | Text explains uncertainty and errors | Not run | To fill |
| Reprocess document | New extraction changes a previously reviewed value | New revision remains distinct from old approval | Not run | To fill |
| Source cannot load | Document version is inaccessible | Missing-evidence state is visible | Not run | To fill |

## Proposed text wireframe

```text
DOCUMENT VERSION 4             FIELD GROUP
Page 2  [previous] [next]       Invoice identifier
[zoom in] [zoom out]            Raw text   INV-007
                               Proposed   INV-007
[highlighted source region]    [edit value] [view source]
                               Status     Needs review
                               Revision   3

[previous field] [next field]   [save correction]
                               [approve saved revision]
```

This is a concept wireframe, not a product screenshot. Inspect the parser response before promising region highlighting. Record whether multi-page fields require several links.

| Field | Source version/page | Raw value | Corrected value | Reason | Reviewer | Approved revision |
| --- | --- | --- | --- | --- | --- | --- |
| To fill | To fill | To fill | To fill | To fill | To fill | Not run |

## Review record

- Reviewer and date | To fill
- Implementation or adapter version | To fill
- Evidence locations | To fill
- Open decisions and owner | To fill

You may copy and adapt this original worksheet for your own or client projects. It is a review aid and provides no product warranty, security certification or implementation guarantee.

Companion guide: [Designing Source-Linked Document Review](https://fone.cc/insights/source-linked-document-review/?utm_source=github&utm_medium=referral&utm_campaign=document_review_20261118).
