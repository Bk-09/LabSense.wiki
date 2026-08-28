Welcome to the LabSense wiki!

### The database should answer four different questions:

What is this test?
Is this particular result low/high/normal?
What combinations of results form useful patterns?
How should those patterns be explained to a normal person?

### 1. Start with 4 datasets

bloodlens/
│
├── data/
│   ├── tests.csv
│   ├── aliases.csv
│   ├── patterns.csv
│   └── explanations.csv
│
├── notebooks/
│   └── blood_report_analyzer.ipynb
│
└── src/
    ├── extractor.py
    ├── analyzer.py
    └── pattern_engine.py

### 2. tests.csv — your main database

This contains one row per blood test.
<html>
<body>
<!--StartFragment--><p data-start="914" data-end="926" class="PDq2pG_selectionAnchorContainer">For example:<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></p>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
test_id | test_name | category | description | common_unit
-- | -- | -- | -- | --
CBC001 | Hemoglobin | CBC | Protein in red blood cells involved in oxygen transport | g/dL
CBC002 | RBC Count | CBC | Measures red blood cell count | million/µL

</div></div><!--EndFragment-->
</body>
</html>

### 3. aliases.csv

This solves one of the biggest problems you'll encounter.

Different laboratories call the same test different things.

<html>
<body>
<!--StartFragment--><h1 data-section-id="12xg5pr" data-start="2753" data-end="2772" class="PDq2pG_selectionAnchorContainer"><span role="text">4. <code data-start="2758" data-end="2772">patterns.csv</code></span><span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<p data-start="2774" data-end="2831">This is where your project becomes much more interesting.</p>
<p data-start="2833" data-end="2852">Instead of storing:</p>
<pre class="overflow-visible! px-0!" data-start="2854" data-end="2881"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Hb low = anemia</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2883" data-end="2910">you store <strong data-start="2893" data-end="2909">combinations</strong>.</p>
<p data-start="2912" data-end="2924">For example:</p>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
pattern_id | pattern_name | category | description
-- | -- | -- | --
P001 | Microcytic pattern | CBC | Combination involving smaller-than-usual red blood cells

</div></div><!--EndFragment-->
</body>
</html>

### 4. 
<html>
<body>
<!--StartFragment--><h1 data-section-id="4jvwtb" data-start="3621" data-end="3645" class="PDq2pG_selectionAnchorContainer"><span role="text">5. <code data-start="3626" data-end="3645">pattern_rules.csv</code></span><span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<p data-start="3647" data-end="3672">This is the actual logic.</p>
<p data-start="3674" data-end="3686">For example:</p>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
pattern_id | test_id | required_status
-- | -- | --
P001 | CBC001 | LOW

</div></div><!--EndFragment-->
</body>
</html>

That means:

P001 triggers when:

Hemoglobin = LOW
AND
MCV = LOW
AND
MCH = LOW

<html>
<body>
<!--StartFragment--><h1 data-section-id="1qx5g53" data-start="4665" data-end="4688" class="PDq2pG_selectionAnchorContainer"><span role="text">7. <code data-start="4670" data-end="4688">explanations.csv</code></span><span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<p data-start="4690" data-end="4751">Now separate the <strong data-start="4707" data-end="4728">medical knowledge</strong> from the actual logic.</p>
<p data-start="4753" data-end="4765">For example:</p>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
pattern_id | title | simple_explanation | possible_associations | next_steps
-- | -- | -- | -- | --
P001 | Small red blood cell pattern | Several red-cell measurements are below their reported ranges. | Iron deficiency and other causes of microcytosis | Discuss results with a healthcare professional; additional tests may sometimes

</div></div><!--EndFragment-->
</body>
</html>


8. You also need a report_results structure

This one doesn't need to be part of your permanent knowledge database.

It's the data extracted from the user's uploaded report.


9. Your complete data flow

Eventually you'll have:

                  BLOOD REPORT
                       │
                       ▼
                    OCR/PDF
                   extraction
                       │
                       ▼
             ┌───────────────────┐
             │ Extracted values  │
             └─────────┬─────────┘
                       │
                       ▼
                aliases.csv
                       │
                       ▼
             Standardized test ID
                       │
                       ▼
                 tests.csv
                       │
                       ▼
             Compare with report
             reference ranges
                       │
                       ▼
             LOW / HIGH / NORMAL
                       │
                       ▼
               pattern_rules.csv
                       │
                       ▼
               patterns detected
                       │
                       ▼
              explanations.csv
                       │
                       ▼
             Human-readable output
