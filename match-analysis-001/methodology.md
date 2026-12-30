# Analytical methodology

## Scope
Qualitative review of 11 deliberately selected attacking clips using Once Sport and structured Excel tagging. All selected actions occurred while Nigeria trailed 1–0. Key-action window 17:55–63:08, including four first-half and seven second-half clips. The analysis does not attempt to explain all three goals conceded or represent the full match.

## Workflow
1. Identify attacking sequences in Once Sport.
2. Observe the match phase, player positioning, supporting movement, available passing/shooting options, selected action and outcome.
3. Annotate tactical evidence and classify the primary limiting factor (or positive example).
4. Consolidate findings through Excel tagging and group clips under three priorities.
5. Translate the observed patterns into proposed coaching practices with success measures.

## Clip classification and calculation
Each row represents a selected clip, not a confirmed independent possession. Start/end are reported key-action times, not verified video boundaries. Single timestamps are repeated in the end field to represent a single reported key action. Clip 07 and Clip 09 each contain two observed actions but are one clip each. Clip 05 and Clip 11 are close in time; their possession continuity has not been verified. Do not use this register to count distinct team possessions.

Primary classification is mutually exclusive:
- Decision-making (02, 06, 07): 3
- Decision-making & technical execution (03, 09, 10): 3
- Technical execution (01, 08): 2
- Finishing (04, 05): 2
- Positive example (11): 1

Decision-making and technical execution flags overlap. Finishing counts as technical execution. Clip 07 includes an ineffective attempted direct pass, but the final report codes its primary issue as decision-making; the CSV follows that published tagging convention rather than retrospectively adding a second issue. Clip 08 follows the report's technical-execution-only classification.

## Reproduce the published clip counts in Excel
Import `data/clip_tags.csv` using Data → From Text/CSV. Preserve clip IDs as text. The report register has columns A:M and 11 records on rows 2:12.
- Selected clips: `=COUNTA(A2:A12)`
- Decision-making: `=SUM(H2:H12)` → 6
- Technical execution including finishing: `=SUM(I2:I12)` → 7
- Problem examples: `=COUNTIF(G2:G12,"<>Positive example")` → 10
- First half: `=COUNTIF(D2:D12,"First")` → 4
- Second half: `=COUNTIF(D2:D12,"Second")` → 7

Divide by the selected-clip count and format percentages to zero decimal places. A PivotTable of primary classification (count of clip ID) reproduces the category breakdown. The Excel instructions are a reproducibility guide for this published CSV, not a claim that these exact formulas were used in the original workbook.

## Limitations
Video observations are qualitative and position estimates are approximate, not tracking data. The sample is purposive; it cannot establish whole-match or population-level rates. Observed outcomes and suggested options do not establish what would have occurred had another option been chosen. Player identification and opponent dynamic shape should be verified from footage before making further claims.
