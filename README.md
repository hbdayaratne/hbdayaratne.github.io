# hbdayaratne.github.io
<!DOCTYPE html>
<html lang="si">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="artifact-type" content="dashboard">
  <meta name="design-style" content="charter">
  <title>ශ්‍රී ලංකා ජාතික අයවැය 2027 — මූල්‍ය උපකරණ පුවරුව සහ ක්ෂේත්‍රගත විශ්ලේෂණය</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+Sinhala:wght@400;600;700&family=Noto+Sans+Sinhala:wght@400;500;600;700&family=Libre+Caslon+Text:ital,wght@0,400;0,700;1,400&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.5.1/dist/chart.umd.min.js"></script>

  <style>
    :root {
      color-scheme: light;

      /* 1. Charter Style Tokens */
      --background: #f7f4ec;
      --surface-container-low: #fffdf8;
      --surface-container: #ece5d4;
      --surface-container-high: #e3dac4;

      --on-surface: #1c1f26;
      --on-surface-variant: #4f5360;

      --outline: #b08d57;
      --outline-variant: #d9cfb8;

      --primary: #14213d;
      --on-primary: #f7f4ec;
      --primary-container: #e3e6ee;
      --on-primary-container: #14213d;
      --secondary: #2d5a4a;
      --tertiary: #8a6a35;
      --error: #9b2c2c;
      --on-error: #f7f4ec;

      --data-1: #14213d;
      --data-2: #8a6a35;
      --data-3: #2d5a4a;
      --data-4: #5b7aa0;
      --data-context: #c2bba9;

      --font-headline: 'Noto Serif Sinhala', 'Libre Caslon Text', serif;
      --font-body: 'Noto Sans Sinhala', 'Inter', sans-serif;
      --font-label: 'Noto Sans Sinhala', 'Inter', sans-serif;

      --rounded: 0.125rem;
      --rounded-lg: 0.125rem;
      --rounded-full: 0.125rem;

      --brass-rule: 2px solid var(--outline);
      --hairline: 1px solid var(--outline-variant);
      --leaf-underline: 0 1px 0 var(--outline-variant);

      /* 3. Shared Foundation Tokens */
      --positive: #2d5a4a;
      --warning: #8a6a35;
      --focus: #14213d;

      --title-brass-text: color-mix(in srgb, var(--outline) 75%, var(--on-primary));
      --title-muted-text: color-mix(in srgb, var(--on-primary) 78%, var(--primary));
      --positive-bg: color-mix(in srgb, var(--secondary) 10%, var(--surface-container-low));
      --warning-bg: color-mix(in srgb, var(--tertiary) 10%, var(--surface-container-low));
      --error-bg: color-mix(in srgb, var(--error) 8%, var(--surface-container-low));

      /* Dashboard Type Scale */
      --display-size: clamp(1.65rem, 1.3rem + 1.3vw, 2.25rem);
      --headline-size: clamp(1.25rem, 1.1rem + 0.5vw, 1.55rem);
      --subhead-size: clamp(1.0625rem, 1rem + 0.25vw, 1.1875rem);
      --body-size: clamp(0.9375rem, 0.9rem + 0.15vw, 1rem);
      --label-size: 0.78rem;

      /* Spacing Scale (4pt base) */
      --space-xs: 0.25rem;
      --space-sm: 0.5rem;
      --space-md: 1rem;
      --space-lg: 1.5rem;
      --space-xl: 2.5rem;
      --space-2xl: 4rem;
      --space-3xl: 6rem;

      /* Motion */
      --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
      --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
      --dur-micro: 120ms;
      --dur-short: 220ms;
      --dur-long: 420ms;
    }

    *, *::before, *::after { box-sizing: border-box; }
    html, body {
      overflow-x: clip;
      margin: 0;
      padding: 0;
      background-color: var(--background);
      color: var(--on-surface);
      font-family: var(--font-body);
      font-size: var(--body-size);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
    }
    header { position: static !important; }

    button, input, select, textarea {
      font-family: inherit;
      font-size: inherit;
    }

    a {
      color: var(--primary);
      text-decoration: underline;
      text-decoration-color: var(--outline);
      text-underline-offset: 3px;
    }
    a:hover {
      text-decoration-thickness: 2px;
    }

    :focus-visible {
      outline: 3px solid var(--focus);
      outline-offset: 2px;
    }

    /* Full-bleed Navy Title Band */
    .title-band {
      background: var(--primary);
      color: var(--on-primary);
      padding: var(--space-xl) var(--space-lg) var(--space-lg);
      border-bottom: 3px solid var(--outline);
    }
    .title-band-inner {
      max-width: 1200px;
      margin: 0 auto;
    }
    .title-kicker {
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 600;
      color: var(--title-brass-text);
      margin-bottom: var(--space-xs);
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm) var(--space-md);
      align-items: center;
    }
    .title-band h1 {
      font-family: var(--font-headline);
      font-weight: 400;
      font-size: var(--display-size);
      line-height: 1.2;
      margin: 0 0 var(--space-sm) 0;
      color: var(--on-primary);
    }
    .title-band .lede {
      font-size: var(--body-size);
      color: var(--title-muted-text);
      max-width: 78ch;
      margin: 0 0 var(--space-md) 0;
    }
    .title-meta-row {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm) var(--space-lg);
      padding-top: var(--space-sm);
      border-top: 1px solid color-mix(in srgb, var(--outline) 45%, transparent);
      font-size: var(--label-size);
      color: var(--title-muted-text);
    }
    .title-meta-item strong {
      color: var(--on-primary);
      font-weight: 600;
    }

    /* Navigation Strip */
    .nav-strip {
      background: var(--surface-container-low);
      border-bottom: var(--hairline);
      padding: var(--space-sm) var(--space-lg);
    }
    .nav-strip-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      align-items: center;
      justify-content: space-between;
    }
    .nav-links {
      display: flex;
      flex-wrap: nowrap;
      overflow-x: auto;
      gap: var(--space-sm);
      scrollbar-width: thin;
      padding-bottom: 2px;
      width: 100%;
    }
    .nav-link-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-height: 44px;
      padding: var(--space-xs) var(--space-md);
      background: transparent;
      color: var(--primary);
      border: 1px solid var(--outline-variant);
      border-radius: var(--rounded);
      font-size: var(--label-size);
      font-weight: 600;
      text-decoration: none;
      white-space: nowrap;
      cursor: pointer;
      transition: background-color var(--dur-micro) var(--ease-out), border-color var(--dur-micro) var(--ease-out);
    }
    .nav-link-btn:hover {
      background: var(--primary-container);
      border-color: var(--primary);
    }
    .nav-link-btn.active {
      background: var(--primary);
      color: var(--on-primary);
      border-color: var(--primary);
    }

    /* Main Page Grid */
    .page-grid {
      display: grid;
      grid-template-columns: minmax(0, 1fr);
      gap: var(--space-xl);
      padding: var(--space-lg);
      max-width: 1200px;
      margin: 0 auto;
    }
    .page-grid * { min-width: 0; }

    /* Section Headings */
    .section-head {
      border-top: var(--brass-rule);
      padding-top: var(--space-md);
      border-bottom: var(--hairline);
      padding-bottom: var(--space-sm);
      margin-bottom: var(--space-lg);
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-md);
      align-items: flex-end;
      justify-content: space-between;
    }
    .section-head-text h2 {
      font-family: var(--font-headline);
      font-weight: 400;
      font-size: var(--headline-size);
      line-height: 1.25;
      margin: 0 0 var(--space-xs) 0;
      color: var(--on-surface);
    }
    .section-head-text p {
      margin: 0;
      color: var(--on-surface-variant);
      font-size: var(--body-size);
      max-width: 72ch;
    }

    /* Controls Bar */
    .controls-bar {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm) var(--space-lg);
      align-items: end;
      background: var(--surface-container-low);
      border-top: var(--brass-rule);
      box-shadow: var(--leaf-underline);
      padding: var(--space-md);
      margin-bottom: var(--space-lg);
    }
    .control-group {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .control-label {
      font-size: var(--label-size);
      font-weight: 600;
      color: var(--on-surface-variant);
    }
    .segmented-group {
      display: inline-flex;
      flex-wrap: wrap;
      gap: var(--space-xs);
    }
    .btn-seg {
      min-height: 44px;
      padding: var(--space-xs) var(--space-md);
      background: transparent;
      color: var(--primary);
      border: 1px solid var(--primary);
      border-radius: var(--rounded);
      font-size: var(--label-size);
      font-weight: 600;
      cursor: pointer;
      transition: background-color var(--dur-micro) var(--ease-out), color var(--dur-micro) var(--ease-out);
    }
    .btn-seg:hover {
      background: var(--primary-container);
    }
    .btn-seg.active {
      background: var(--primary);
      color: var(--on-primary);
    }
    .scenario-note {
      font-size: var(--label-size);
      color: var(--on-surface-variant);
      margin-left: auto;
      max-width: 44ch;
      line-height: 1.45;
    }

    /* KPI Card Grid */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(300px, 100%), 1fr));
      gap: var(--space-md);
      margin-bottom: var(--space-lg);
    }
    .figure-card {
      background: var(--surface-container-low);
      border-top: var(--brass-rule);
      box-shadow: var(--leaf-underline);
      border-radius: var(--rounded-lg);
      padding: var(--space-md) var(--space-lg);
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .figure-label {
      font-size: var(--label-size);
      font-weight: 600;
      color: var(--on-surface-variant);
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: var(--space-sm);
    }
    .figure-value {
      font-family: var(--font-headline);
      font-weight: 400;
      font-size: clamp(1.5rem, 1.3rem + 0.8vw, 2rem);
      line-height: 1.2;
      font-variant-numeric: tabular-nums lining-nums;
      color: var(--on-surface);
      margin-top: var(--space-xs);
    }
    .figure-sub {
      font-size: var(--label-size);
      font-weight: 600;
      font-variant-numeric: tabular-nums;
    }
    .figure-sub.positive { color: var(--secondary); }
    .figure-sub.warning { color: var(--tertiary); }
    .figure-sub.negative { color: var(--error); }
    .figure-note {
      font-size: 0.875rem;
      color: var(--on-surface-variant);
      line-height: 1.5;
      margin-top: var(--space-xs);
      padding-top: var(--space-xs);
      border-top: var(--hairline);
    }

    /* Charts Grid */
    .charts-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: var(--space-lg);
      margin-bottom: var(--space-lg);
    }
    .chart-panel {
      background: var(--surface-container-low);
      border-top: var(--brass-rule);
      box-shadow: var(--leaf-underline);
      border-radius: var(--rounded-lg);
      padding: var(--space-md) var(--space-lg);
      display: flex;
      flex-direction: column;
      gap: var(--space-sm);
    }
    .chart-panel-head h3 {
      font-family: var(--font-headline);
      font-weight: 600;
      font-size: var(--subhead-size);
      margin: 0 0 var(--space-xs) 0;
      color: var(--on-surface);
    }
    .chart-panel-head p {
      margin: 0;
      font-size: 0.85rem;
      color: var(--on-surface-variant);
    }
    .chart-wrap {
      position: relative;
      width: 100%;
      min-height: 290px;
      height: 290px;
    }
    .chart-footnote {
      font-size: var(--label-size);
      color: var(--on-surface-variant);
      border-top: var(--hairline);
      padding-top: var(--space-xs);
    }

    /* Macro Context & Shocks Strip */
    .context-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(250px, 100%), 1fr));
      gap: var(--space-md);
      margin-bottom: var(--space-lg);
    }
    .context-card {
      background: var(--surface-container-low);
      border-left: 3px solid var(--outline);
      box-shadow: var(--leaf-underline);
      padding: var(--space-md);
    }
    .context-card h4 {
      font-family: var(--font-headline);
      font-weight: 700;
      font-size: 1rem;
      margin: 0 0 var(--space-xs) 0;
      color: var(--primary);
    }
    .context-card p {
      margin: 0;
      font-size: 0.875rem;
      color: var(--on-surface-variant);
      line-height: 1.5;
    }

    /* Strategic Objectives 7-item Bar */
    .objectives-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(260px, 100%), 1fr));
      gap: var(--space-sm);
      background: var(--surface-container-low);
      border-top: var(--brass-rule);
      box-shadow: var(--leaf-underline);
      padding: var(--space-md);
      margin-bottom: var(--space-lg);
    }
    .obj-item {
      display: flex;
      gap: var(--space-sm);
      align-items: flex-start;
      padding: var(--space-xs) 0;
    }
    .obj-num {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 26px;
      height: 26px;
      background: var(--primary);
      color: var(--on-primary);
      font-size: var(--label-size);
      font-weight: 700;
      font-variant-numeric: tabular-nums;
      border-radius: var(--rounded);
      flex-shrink: 0;
    }
    .obj-text {
      font-size: 0.875rem;
      line-height: 1.45;
      color: var(--on-surface);
    }

    /* Sector Analysis Controls & Distinction Legend */
    .distinction-legend {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-md);
      background: var(--surface-container);
      border-left: 3px solid var(--primary);
      padding: var(--space-md);
      margin-bottom: var(--space-md);
      align-items: center;
    }
    .badge-official {
      display: inline-block;
      border: 1px solid var(--secondary);
      background: var(--positive-bg);
      color: var(--secondary);
      font-size: var(--label-size);
      font-weight: 700;
      padding: 2px var(--space-sm);
      border-radius: var(--rounded);
    }
    .badge-analysis {
      display: inline-block;
      border: 1px solid var(--tertiary);
      background: var(--warning-bg);
      color: var(--tertiary);
      font-size: var(--label-size);
      font-weight: 700;
      padding: 2px var(--space-sm);
      border-radius: var(--rounded);
    }
    .badge-brass {
      display: inline-block;
      border: 1px solid var(--outline);
      color: var(--tertiary);
      font-size: var(--label-size);
      font-weight: 600;
      padding: 2px var(--space-sm);
      border-radius: var(--rounded);
    }

    .sector-filter-bar {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      margin-bottom: var(--space-lg);
    }
    .sector-tab {
      min-height: 44px;
      padding: var(--space-xs) var(--space-md);
      background: var(--surface-container-low);
      color: var(--primary);
      border: 1px solid var(--outline-variant);
      border-radius: var(--rounded);
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      text-align: left;
      transition: background-color var(--dur-micro) var(--ease-out), border-color var(--dur-micro) var(--ease-out);
    }
    .sector-tab:hover {
      background: var(--primary-container);
      border-color: var(--primary);
    }
    .sector-tab.active {
      background: var(--primary);
      color: var(--on-primary);
      border-color: var(--primary);
    }

    /* Sector Cards */
    .sectors-stack {
      display: grid;
      grid-template-columns: minmax(0, 1fr);
      gap: var(--space-lg);
    }
    .sector-dossier {
      container-type: inline-size;
      background: var(--surface-container-low);
      border-top: var(--brass-rule);
      box-shadow: var(--leaf-underline);
      padding: var(--space-lg);
    }
    .sector-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-start;
      gap: var(--space-md);
      padding-bottom: var(--space-md);
      border-bottom: var(--hairline);
      margin-bottom: var(--space-md);
    }
    .sector-title-block h3 {
      font-family: var(--font-headline);
      font-weight: 700;
      font-size: clamp(1.15rem, 1.05rem + 0.4vw, 1.35rem);
      margin: var(--space-xs) 0 0 0;
      color: var(--primary);
    }
    .sector-headline-stat {
      text-align: right;
      background: var(--background);
      border: var(--hairline);
      padding: var(--space-sm) var(--space-md);
    }
    .sector-headline-stat .stat-label {
      font-size: var(--label-size);
      color: var(--on-surface-variant);
      display: block;
    }
    .sector-headline-stat .stat-val {
      font-family: var(--font-headline);
      font-size: 1.25rem;
      color: var(--on-surface);
      font-variant-numeric: tabular-nums;
    }

    .sector-body-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: var(--space-lg);
    }
    .sector-block {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .sector-block.full-span {
      grid-column: 1 / -1;
      border-top: var(--hairline);
      padding-top: var(--space-md);
    }
    .sector-block-title {
      font-size: var(--label-size);
      font-weight: 700;
      color: var(--primary);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: var(--space-sm);
      margin-bottom: var(--space-xs);
    }
    .sector-block ul {
      margin: 0;
      padding-left: 1.25rem;
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .sector-block li {
      font-size: 0.92rem;
      line-height: 1.55;
      color: var(--on-surface);
    }
    .sector-block p {
      margin: 0;
      font-size: 0.92rem;
      line-height: 1.6;
      color: var(--on-surface);
    }
    .analysis-callout {
      background: var(--warning-bg);
      border-left: 3px solid var(--tertiary);
      padding: var(--space-md);
    }

    /* Tables & Explorer */
    .table-controls {
      display: grid;
      grid-template-columns: minmax(220px, 2fr) minmax(160px, 1fr) minmax(150px, 1fr) auto;
      gap: var(--space-md);
      align-items: end;
      background: var(--surface-container-low);
      border-top: var(--brass-rule);
      padding: var(--space-md);
      margin-bottom: var(--space-md);
    }
    .input-wrap {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .input-wrap label {
      font-size: var(--label-size);
      font-weight: 600;
      color: var(--on-surface-variant);
    }
    .charter-input, .charter-select {
      min-height: 44px;
      padding: var(--space-xs) var(--space-sm);
      background: var(--surface-container-low);
      color: var(--on-surface);
      border: 1px solid var(--outline-variant);
      border-radius: var(--rounded);
      width: 100%;
    }
    .charter-select {
      padding-right: var(--space-lg);
    }
    .charter-input:focus, .charter-select:focus {
      border-color: var(--primary);
      outline: 2px solid var(--focus);
      outline-offset: 1px;
    }

    .explorer-summary-bar {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-md) var(--space-xl);
      background: var(--surface-container);
      padding: var(--space-sm) var(--space-md);
      border-bottom: var(--brass-rule);
      margin-bottom: var(--space-sm);
      font-size: 0.9rem;
      font-variant-numeric: tabular-nums;
    }

    .table-scroll {
      width: 100%;
      overflow-x: auto;
      background: var(--surface-container-low);
      border-top: var(--brass-rule);
      box-shadow: var(--leaf-underline);
    }
    table.charter-table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      font-size: 0.88rem;
    }
    table.charter-table thead th {
      background: var(--surface-container-high);
      color: var(--on-surface);
      font-weight: 700;
      font-size: var(--label-size);
      padding: var(--space-sm) var(--space-md);
      border-bottom: var(--brass-rule);
      white-space: nowrap;
    }
    table.charter-table tbody td {
      padding: var(--space-sm) var(--space-md);
      border-bottom: var(--hairline);
      vertical-align: top;
    }
    table.charter-table tbody tr:hover {
      background: var(--primary-container);
    }
    table.charter-table tr.row-total td {
      border-top: var(--brass-rule);
      border-bottom: var(--brass-rule);
      font-weight: 700;
      background: var(--surface-container);
    }
    table.charter-table .num {
      text-align: right;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }
    .sort-btn {
      background: transparent;
      border: none;
      color: inherit;
      font-weight: inherit;
      cursor: pointer;
      padding: 0;
      display: inline-flex;
      align-items: center;
      gap: 4px;
      min-height: 32px;
    }

    /* Footer */
    .site-footer {
      border-top: var(--brass-rule);
      background: var(--surface-container);
      padding: var(--space-lg);
      margin-top: var(--space-xl);
      font-size: 0.875rem;
      color: var(--on-surface-variant);
    }
    .site-footer-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }

    /* Responsive Breakpoints & Container Queries */
    @container (max-width: 620px) {
      .sector-body-grid { grid-template-columns: minmax(0, 1fr); }
      .sector-headline-stat { text-align: left; width: 100%; }
    }
    @media (max-width: 960px) {
      .charts-grid { grid-template-columns: minmax(0, 1fr); }
      .sector-body-grid { grid-template-columns: minmax(0, 1fr); }
      .table-controls { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }
    @media (max-width: 640px) {
      .title-band { padding: var(--space-lg) var(--space-md); }
      .nav-strip { padding: var(--space-xs) var(--space-md); }
      .page-grid { padding: var(--space-md); gap: var(--space-lg); }
      .kpi-grid { grid-template-columns: minmax(0, 1fr); }
      .table-controls { grid-template-columns: minmax(0, 1fr); }
      .sector-dossier { padding: var(--space-md); }
      .sector-headline-stat { text-align: left; width: 100%; }
      .chart-wrap { min-height: 250px; height: 250px; }
      .scenario-note { margin-left: 0; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
      }
    }
  </style>
</head>
<body>

  <!-- 1. Navy Title Band -->
  <header class="title-band">
    <div class="title-band-inner">
      <div class="title-kicker">
        <span>81 වන ජාතික අයවැය කථාව — 2027</span>
        <span>|</span>
        <span>2026 නොවැම්බර් 12</span>
        <span>|</span>
        <span>ශ්‍රී ලංකා පාර්ලිමේන්තුව</span>
      </div>
      <h1>ශ්‍රී ලංකා ජාතික අයවැය 2027 — මූල්‍ය උපකරණ පුවරුව සහ ක්ෂේත්‍රගත විශ්ලේෂණය</h1>
      <p class="lede">
        ආර්ථික ස්ථාවරත්වයේ සිට නිෂ්පාදන ආර්ථික පරිවර්තනය කරා (Economic Transformation): රාජ්‍ය ආදායම්, වියදම්, අයවැය හිඟය, රාජ්‍ය ණය සහ ප්‍රධාන ආර්ථික ක්ෂේත්‍ර 9 ක ප්‍රතිපාදන හා ප්‍රතිපත්ති පිළිබඳ දත්ත-මූලික විශ්ලේෂණය.
      </p>
      <div class="title-meta-row">
        <span class="title-meta-item"><strong>ඉදිරිපත් කිරීම:</strong> අනුර කුමාර දිසානායක (මුදල්, ක්‍රමසම්පාදන සහ ආර්ථික සංවර්ධන අමාත්‍ය)</span>
        <span class="title-meta-item"><strong>මධ්‍යකාලීන ඉලක්කය:</strong> ≥ 7% තිරසර වර්ධනය</span>
        <span class="title-meta-item"><strong>ප්‍රධාන ප්‍රතිපාදන පරිමාව:</strong> රු. බිලියන 7,933 (පරිපූරක ඇස්තමේන්තු සමඟ)</span>
      </div>
    </div>
  </header>

  <!-- Touch-Friendly Navigation Strip -->
  <nav class="nav-strip" aria-label="ප්‍රධාන කොටස්">
    <div class="nav-strip-inner">
      <div class="nav-links">
        <a href="#fiscal-dashboard" class="nav-link-btn active" onclick="setActiveNav(this)">1. මූල්‍ය උපකරණ පුවරුව</a>
        <a href="#macro-charts" class="nav-link-btn" onclick="setActiveNav(this)">2. ප්‍රස්ථාර සහ සංසන්දන</a>
        <a href="#sector-analysis" class="nav-link-btn" onclick="setActiveNav(this)">3. ක්ෂේත්‍ර 9 විශ්ලේෂණය</a>
        <a href="#annexure-explorer" class="nav-link-btn" onclick="setActiveNav(this)">4. බදු හා වියදම් යෝජනා (ඇමුණුම්)</a>
      </div>
    </div>
  </nav>

  <main class="page-grid">

    <!-- SECTION 1: FINANCIAL DASHBOARD -->
    <section id="fiscal-dashboard" aria-labelledby="heading-fiscal">
      <div class="section-head">
        <div class="section-head-text">
          <h2 id="heading-fiscal">සාර්ව රාජ්‍ය මූල්‍ය උපකරණ පුවරුව (2026 හා සංසන්දනාත්මකව)</h2>
          <p>
            2027 අයවැය ඇස්තමේන්තු (Budget Estimates) සහ දිට්වා (Cyclone Ditwah) ප්‍රතිසංස්කරණ සඳහා වූ රු. බිලියන 260 ක පරිපූරක ඇස්තමේන්තුව (Supplementary Estimate) සහිත මූල්‍ය දත්ත 2026 සංශෝධිත ඇස්තමේන්තු සමඟ සසඳා බලන්න.
          </p>
        </div>
      </div>

      <!-- Interactive Scenario & Unit Controls -->
      <div class="controls-bar" role="region" aria-label="දත්ත පෙරහන් පාලක">
        <div class="control-group">
          <span class="control-label">2027 අයවැය පදනම (Scenario):</span>
          <div class="segmented-group">
            <button type="button" id="btn-scen-supp" class="btn-seg active" onclick="setScenario('supp')">පරිපූරක ඇස්තමේන්තුව සමඟ (Rs. 7,933 Bn)</button>
            <button type="button" id="btn-scen-base" class="btn-seg" onclick="setScenario('base')">මූලික අයවැය පමණක් (Rs. 7,673 Bn)</button>
          </div>
        </div>
        <div class="control-group">
          <span class="control-label">මිනුම් ඒකකය (Display Unit):</span>
          <div class="segmented-group">
            <button type="button" id="btn-unit-bn" class="btn-seg active" onclick="setUnit('bn')">රු. බිලියන (Rs. Bn)</button>
            <button type="button" id="btn-unit-gdp" class="btn-seg" onclick="setUnit('gdp')">ද.දේ.නි. ප්‍රතිශතය (% GDP)</button>
          </div>
        </div>
        <div id="scenario-note" class="scenario-note">
          දිට්වා සුළි කුණාටු හානි පුනරුත්ථාපනය සඳහා 2027 දී වෙන් කළ රු. බිලියන 260 ක පරිපූරක ඇස්තමේන්තුව (ලබාගත හැකි මුදල් සංචිත / Cash Buffer මඟින් මූල්‍යනය කෙරේ) ඇතුළත් සම්පූර්ණ අගයන් පෙන්වයි.
        </div>
      </div>

      <!-- 6 Core Financial Cards -->
      <div class="kpi-grid" id="kpi-cards-container">
        <!-- Populated dynamically by JS for instant scenario/unit switching -->
      </div>

      <!-- Macro Context & External Shocks -->
      <div class="context-grid" aria-label="සාර්ව ආර්ථික පසුබිම සහ අවදානම්">
        <div class="context-card">
          <h4>දිට්වා සුළි කුණාටු බලපෑම (Cyclone Ditwah)</h4>
          <p>
            PDNA තක්සේරුව අනුව භෞතික හානිය ඩොලර් බිලියන 2.0 ක් සහ ආර්ථික අලාභය ඩොලර් බිලියන 1.4 ක් ලෙස මුළු හානිය <strong>ඩොලර් බිලියන 3.4 (රු. ට්‍රිලියන 1.022)</strong> කි. පුනරුත්ථාපනයට 2027 දී රු. බිලියන 260 ක පරිපූරක ප්‍රතිපාදන වෙන් කෙරේ.
          </p>
        </div>
        <div class="context-card">
          <h4>මැදපෙරදිග යුද පීඩනය සහ උද්ධමනය</h4>
          <p>
            හෝමුස් සමුද්‍ර සන්ධිය (Strait of Hormuz) වැසීමෙන් ගෝලීය තෙල් ප්‍රවාහනයෙන් 20% කට බලපෑම් එල්ල විය. බලපෑම අවම කිරීමට රජය රු. බිලියන 147 කට වැඩි මුදලක් වැය කළ අතර, උද්ධමනය 2025 දෙසැ. 2.1% සිට 2026 ඔක්. 8.3% දක්වා ඉහළ ගියේය.
          </p>
        </div>
        <div class="context-card">
          <h4>එල්නිනෝ අවදානම (El Niño — 2027 පෙබ.)</h4>
          <p>
            ලෝක කාලගුණ විද්‍යා සංවිධානයට අනුව 2027 පෙබරවාරි මාසයේදී එල්නිනෝ තත්ත්වය උච්චතම වීමේ සම්භාවිතාව <strong>100%</strong> කි. කෘෂිකර්මය, ජල විදුලිය සහ ආහාර මිල ආරක්ෂාවට රු. මිලියන 5,000 ක් වෙන් කර ඇත.
          </p>
        </div>
        <div class="context-card">
          <h4>ණය තිරසරභාවය සහ රාජ්‍ය ව්‍යවසාය</h4>
          <p>
            ප්‍රධාන රාජ්‍ය ව්‍යවසායන් (SOEs) 52 ක 2022 බදු පෙර අලාභය (රු. බිලියන 774.6) 2025 දී රු. බිලියන 444.4 ක ලාභයක් බවට පත් විය. ශ්‍රීලංකන් ගුවන් සමාගමේ සමුච්චිත අලාභය (2008–2025) රු. බිලියන 528 කි.
          </p>
        </div>
      </div>

      <!-- 7 Strategic Objectives -->
      <div class="objectives-list" aria-label="2027 අයවැයේ උපායමාර්ගික අරමුණු 7">
        <div class="obj-item"><span class="obj-num">1</span><span class="obj-text">සාර්ව ආර්ථික ස්ථාවරත්වය ආරක්ෂා කිරීම සහ ඔරොත්තු දීමේ හැකියාව (Resilience) ශක්තිමත් කිරීම.</span></div>
        <div class="obj-item"><span class="obj-num">2</span><span class="obj-text">ආයෝජන, නිෂ්පාදන සහ අපනයන මූලික කරගත් ආර්ථික වර්ධනය වේගවත් කිරීම.</span></div>
        <div class="obj-item"><span class="obj-num">3</span><span class="obj-text">තාක්ෂණය, නවෝත්පාදනය (Innovation) සහ මානව ප්‍රාග්ධනය තුළින් ඵලදායීතාව ඉහළ නැංවීම.</span></div>
        <div class="obj-item"><span class="obj-num">4</span><span class="obj-text">ග්‍රාමීය ආර්ථිකය සවිබල ගැන්වීම සහ සැමට ප්‍රතිලාභ ලැබෙන වර්ධනයක් (Inclusive Growth) තහවුරු කිරීම.</span></div>
        <div class="obj-item"><span class="obj-num">5</span><span class="obj-text">බලශක්ති වෙළඳපොළ ස්ථාවරත්වය, පුනර්ජනනීය ප්‍රභව පුළුල් කිරීම සහ සැපයුම් අඛණ්ඩතාව.</span></div>
        <div class="obj-item"><span class="obj-num">6</span><span class="obj-text">දේශගුණික විපත්වලට ඔරොත්තු දීමේ හැකියාව සහ පූර්ව අනතුරු ඇඟවීම් ශක්තිමත් කිරීම.</span></div>
        <div class="obj-item"><span class="obj-num">7</span><span class="obj-text">කාර්යක්ෂම, විනිවිදභාවයෙන් යුත් සහ නීතියට වගකියන රාජ්‍ය යාන්ත්‍රණය නවීකරණය කිරීම.</span></div>
      </div>
    </section>

    <!-- SECTION 2: INTERACTIVE CHARTS -->
    <section id="macro-charts" aria-labelledby="heading-charts">
      <div class="section-head">
        <div class="section-head-text">
          <h2 id="heading-charts">මූල්‍ය ප්‍රවණතා සහ සංයුති ප්‍රස්ථාර (2025–2027)</h2>
          <p>
            ඇමුණුම III (Annexure III) සහ අයවැය කථාවේ සාර්ව ආර්ථික දත්ත ඇසුරින් සැකසූ සංසන්දනාත්මක විශ්ලේෂණ.
          </p>
        </div>
      </div>

      <div class="charts-grid">
        <article class="chart-panel">
          <div class="chart-panel-head">
            <h3>1. ආදායම්, වර්තන වියදම්, ප්‍රාග්ධන වියදම් සහ අයවැය හිඟය</h3>
            <p>2025 (තාවකාලික), 2026 (සංශෝධිත) සහ 2027 (මූලික හා පරිපූරක සහිත) — රු. බිලියන</p>
          </div>
          <div class="chart-wrap">
            <canvas id="chart-fiscal-overview" aria-label="2025 සිට 2027 දක්වා රාජ්‍ය මූල්‍ය සංසන්දන ප්‍රස්ථාරය"></canvas>
          </div>
          <div class="chart-footnote">මූලාශ්‍රය: 2027 අයවැය කථාව — ඇමුණුම III (රු. බිලියන). 2027 ප්‍රාග්ධන ආයෝජන පරිපූරක සමඟ රු. බිලියන 2,000 දක්වා ඉහළ යයි.</div>
        </article>

        <article class="chart-panel">
          <div class="chart-panel-head">
            <h3>2. 2027 ආදායම් සහ වර්තන වියදම් සංයුතිය (රු. බිලියන)</h3>
            <p>බදු ආදායම් (රු. 5,687 Bn) හා වර්තන වියදම් අංශවල බරපතලකම — පොළී ගෙවීම් රු. 2,643 Bn කි</p>
          </div>
          <div class="chart-wrap">
            <canvas id="chart-composition" aria-label="2027 ආදායම් සහ වියදම් සංයුති ප්‍රස්ථාරය"></canvas>
          </div>
          <div class="chart-footnote">මූලාශ්‍රය: ඇමුණුම III. වර්තන වියදමෙන් 44.5% ක් පොළී ගෙවීම් සඳහා ද, 24.9% ක් සහනාධාර/පැවරුම් සඳහා ද, 23.7% ක් වැටුප් සඳහා ද වැය වේ.</div>
        </article>

        <article class="chart-panel">
          <div class="chart-panel-head">
            <h3>3. මධ්‍යම රජයේ ණය ප්‍රතිශතය සහ පොළී බර ගමන් මඟ</h3>
            <p>රාජ්‍ය ණය / ද.දේ.නි. (2022–2032 IMF පුරෝකථනය) සහ ආදායමෙන් පොළී ගෙවීමේ ප්‍රතිශතය</p>
          </div>
          <div class="chart-wrap">
            <canvas id="chart-debt-trajectory" aria-label="රාජ්‍ය ණය සහ පොළී බර අඩුවීමේ ප්‍රස්ථාරය"></canvas>
          </div>
          <div class="chart-footnote">මූලාශ්‍රය: අයවැය කථාව (PDMO සහ IMF 6 වන සමාලෝචන දත්ත). 2032 IMF EFF ඉලක්කය 95% වුවද, 87% දක්වා අඩු වනු ඇතැයි පුරෝකථනය කෙරේ.</div>
        </article>

        <article class="chart-panel">
          <div class="chart-panel-head">
            <h3>4. අයවැය හිඟය මූල්‍යනය (Deficit Financing Mix 2025–2027)</h3>
            <p>දේශීය බැංකු නොවන ණය, බැංකු/මුදල් සංචිත සහ ශුද්ධ විදේශීය මූල්‍යනය (රු. බිලියන)</p>
          </div>
          <div class="chart-wrap">
            <canvas id="chart-financing" aria-label="අයවැය හිඟය මූල්‍යන ව්‍යුහ ප්‍රස්ථාරය"></canvas>
          </div>
          <div class="chart-footnote">මූලාශ්‍රය: ඇමුණුම III සහ IV. 2027 පරිපූරක රු. බිලියන 260 පවතින මුදල් සංචිතයෙන් (Cash Buffer) මූල්‍යනය කෙරෙන අතර දළ ණය ගැනීම් සීමාව රු. බිලියන 3,800 කි.</div>
        </article>
      </div>
    </section>

    <!-- SECTION 3: SECTOR-BY-SECTOR ANALYSIS -->
    <section id="sector-analysis" aria-labelledby="heading-sectors">
      <div class="section-head">
        <div class="section-head-text">
          <h2 id="heading-sectors">ක්ෂේත්‍ර 9 ක් ඔස්සේ සවිස්තරාත්මක අයවැය විශ්ලේෂණය</h2>
          <p>
            සෑම ක්ෂේත්‍රයක්ම මූල්‍ය ප්‍රතිපාදන, ප්‍රතිපත්ති වෙනස්කම්, ප්‍රතිලාභීන්, ආයෝජන අවස්ථා සහ ආර්ථික ඇඟවුම් යටතේ විග්‍රහ කර ඇත.
          </p>
        </div>
      </div>

      <!-- Distinction Banner -->
      <div class="distinction-legend" role="note">
        <div>
          <span class="badge-official">නිල රාජ්‍ය ප්‍රතිඥාව / අයවැය යෝජනාව (Official Commitment)</span>
          <span style="margin: 0 var(--space-sm); color: var(--on-surface-variant);">— 2027 අයවැය කථාවේ හා ඇමුණුම්වල සෘජුවම සඳහන් ප්‍රතිපාදන, බදු වෙනස්කම් සහ නීතිමය ක්‍රියාමාර්ග.</span>
        </div>
        <div>
          <span class="badge-analysis">විශ්ලේෂණාත්මක අර්ථකථනය (Analytical Interpretation)</span>
          <span style="margin: 0 var(--space-sm); color: var(--on-surface-variant);">— අදාළ යෝජනාවල සාර්ව ආර්ථික බලපෑම්, ක්‍රියාත්මක කිරීමේ අවදානම් සහ වෙළඳපොළ ඇඟවුම් පිළිබඳ විශ්ලේෂණය.</span>
        </div>
      </div>

      <!-- Sector Filter Buttons -->
      <div class="sector-filter-bar" id="sector-filter-bar" role="tablist" aria-label="ක්ෂේත්‍ර තෝරාගැනීම">
        <!-- Populated by JS -->
      </div>

      <!-- Sector Cards Container -->
      <div class="sectors-stack" id="sectors-container">
        <!-- Populated by JS -->
      </div>
    </section>

    <!-- SECTION 4: ANNEXURES I, II & III EXPLORER -->
    <section id="annexure-explorer" aria-labelledby="heading-annexures">
      <div class="section-head">
        <div class="section-head-text">
          <h2 id="heading-annexures">බදු ප්‍රතිපත්ති සහ නව වියදම් යෝජනා ගවේෂකය (ඇමුණුම් I, II සහ III)</h2>
          <p>
            2027 අයවැය කථාවේ ඇමුණුම්වල ඇතුළත් සියලුම නව වියදම් යෝජනා 73, ආදායම් බදු සංශෝධන සහ සම්පූර්ණ රාජ්‍ය මූල්‍ය ඇස්තමේන්තු වගුව මෙහිදී සෙවීමට හා පෙරීමට (Filter) හැකිය.
          </p>
        </div>
      </div>

      <!-- Annexure I: Revenue Impact -->
      <h3 style="font-family: var(--font-headline); font-weight: 700; margin: 0 0 var(--space-sm) 0;">ඇමුණුම I: 2027 ආදායම් හා බදු බලපෑම් සාරාංශය (Summary of Revenue Impact)</h3>
      <p style="margin: 0 0 var(--space-md) 0; color: var(--on-surface-variant); font-size: 0.92rem;">
        පුද්ගලික ආදායම් බදු (Personal Income Tax) වාර්ෂික බදු-නිදහස් සීමාව <strong>රු. මිලියන 1.80 සිට රු. මිලියන 1.95 දක්වා</strong> ඉහළ නැංවීම, CESS බද්දේ දෙවන අදියරේදී HS කේත 800 ක් සඳහා 25% ක අඩු කිරීම, සූර්ය බැටරි සහ පුවත්පත් කඩදාසි මත PAL ඉවත් කිරීම සහ සංචාරක සංවර්ධන බද්ද අහෝසි කිරීම මෙයට ඇතුළත් වේ.
      </p>
      <div class="table-scroll" style="margin-bottom: var(--space-xl);">
        <table class="charter-table">
          <thead>
            <tr>
              <th>ආදායම් / බදු ක්‍රියාමාර්ගය (Revenue Measure)</th>
              <th class="num">වාර්ෂික ආදායම් බලපෑම (රු. මිලියන)</th>
              <th>ක්‍රියාත්මක වන දිනය (Effective Date)</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>විශේෂ වෙළඳ භාණ්ඩ බදු සංශෝධනය (Special Commodity Levy Revision)</td>
              <td class="num" style="color: var(--secondary); font-weight: 600;">+950</td>
              <td>2026 නොවැම්බර්</td>
            </tr>
            <tr>
              <td>වරාය හා ගුවන් තොටුපළ සංවර්ධන බද්ද (PAL) ඉවත් කිරීම — පුවත්පත් කඩදාසි හා සූර්ය බැටරි</td>
              <td class="num" style="color: var(--error);">(350)</td>
              <td>2027 ජනවාරි</td>
            </tr>
            <tr>
              <td>ආදායම් බදු සංශෝධන (Income Tax Revisions — බදු නිදහස් සීමාව රු. මි. 1.95 දක්වා)</td>
              <td class="num" style="color: var(--error);">(16,000)</td>
              <td>2027 අප්‍රේල්</td>
            </tr>
            <tr>
              <td>සෙස් (CESS) බද්ද ක්‍රමානුකූලව ඉවත් කිරීම — දෙවන අදියර (HS කේත 800 කින් 25%)</td>
              <td class="num" style="color: var(--error);">(10,000)</td>
              <td>2027 අප්‍රේල්</td>
            </tr>
            <tr>
              <td>එකතු කළ අගය මත බදු (VAT) සංශෝධනය</td>
              <td class="num" style="color: var(--error);">(2,975)</td>
              <td>2027 අප්‍රේල්</td>
            </tr>
            <tr>
              <td>සංචාරක සංවර්ධන බද්ද අහෝසි කිරීම (Embarkation Levy වෙතින් USD 2.50 ක් අරමුදලට)</td>
              <td class="num" style="color: var(--error);">(40)</td>
              <td>2027 අප්‍රේල්</td>
            </tr>
            <tr class="row-total">
              <td>සමස්ත වාර්ෂික ආදායම් වැඩිවීම / (අහිමිවීම)</td>
              <td class="num">(28,415)</td>
              <td>සම්පූර්ණ වර්ෂය</td>
            </tr>
            <tr class="row-total">
              <td>2027 මූල්‍ය වර්ෂය සඳහා ශුද්ධ ආදායම් බලපෑම</td>
              <td class="num">(21,150)</td>
              <td>2027 මූල්‍ය වර්ෂය</td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Annexure II: 73 New Expenditure Proposals Explorer -->
      <h3 style="font-family: var(--font-headline); font-weight: 700; margin: 0 0 var(--space-sm) 0;">ඇමුණුම II: 2027 නව වියදම් යෝජනා 73 ගවේෂකය (New Expenditure Proposals)</h3>
      <div class="table-controls">
        <div class="input-wrap">
          <label for="ann2-search">යෝජනාව සොයන්න (සිංහල / English):</label>
          <input type="search" id="ann2-search" class="charter-input" placeholder="උදා: දුම්රිය, සූර්ය, වතු, අස්වැසුම, Rail..." oninput="renderAnnex2()">
        </div>
        <div class="input-wrap">
          <label for="ann2-cat">ක්ෂේත්‍ර කාණ්ඩය (Category):</label>
          <select id="ann2-cat" class="charter-select" onchange="renderAnnex2()">
            <option value="all">සියලු කාණ්ඩ (All 9 Categories)</option>
            <option value="අධ්‍යාපන (Education)">අධ්‍යාපන (Education)</option>
            <option value="සෞඛ්‍ය (Health)">සෞඛ්‍ය (Health)</option>
            <option value="ප්‍රවාහන (Transport)">ප්‍රවාහන (Transport)</option>
            <option value="වඩා හොඳ ජීවන තත්ත්වයක් (Better Quality of Life)">වඩා හොඳ ජීවන තත්ත්වයක් (Quality of Life)</option>
            <option value="කෘෂිකර්ම හා ධීවර (Agriculture)">කෘෂිකර්ම හා ධීවර (Agriculture)</option>
            <option value="නිවාස (Housing)">නිවාස (Housing)</option>
            <option value="සාමකාමී හා සාධාරණ සමාජයක් (Peaceful & Fair Society)">සාමකාමී හා සාධාරණ සමාජයක් (Fair Society)</option>
            <option value="රාජ්‍ය සේවය (Public Service)">රාජ්‍ය සේවය (Public Service)</option>
            <option value="ආර්ථික සේවා (Economic Services)">ආර්ථික සේවා (Economic Services)</option>
          </select>
        </div>
        <div class="input-wrap">
          <label for="ann2-type">වියදම් වර්ගය (Type):</label>
          <select id="ann2-type" class="charter-select" onchange="renderAnnex2()">
            <option value="all">සියල්ල (Recurrent & Capital)</option>
            <option value="capital">ප්‍රාග්ධන වියදම් පමණක් (Capital)</option>
            <option value="recurrent">වර්තන වියදම් පමණක් (Recurrent)</option>
          </select>
        </div>
        <button type="button" class="btn-seg" onclick="resetAnnex2Filters()">පෙරහන් යළි සකසන්න</button>
      </div>

      <div class="explorer-summary-bar" id="ann2-summary">
        <!-- Populated by JS -->
      </div>

      <div class="table-scroll" style="margin-bottom: var(--space-xl); max-height: 520px; overflow-y: auto;">
        <table class="charter-table">
          <thead>
            <tr>
              <th>#</th>
              <th>කාණ්ඩය (Category)</th>
              <th>වියදම් යෝජනාව (Expenditure Proposal)</th>
              <th class="num">
                <button type="button" class="sort-btn" onclick="toggleAnnex2Sort('recurrent')">වර්තන (රු. මි.)</button>
              </th>
              <th class="num">
                <button type="button" class="sort-btn" onclick="toggleAnnex2Sort('capital')">ප්‍රාග්ධන (රු. මි.)</button>
              </th>
              <th class="num">
                <button type="button" class="sort-btn" onclick="toggleAnnex2Sort('total')">මුළු (රු. මි.)</button>
              </th>
            </tr>
          </thead>
          <tbody id="ann2-tbody">
            <!-- Populated by JS -->
          </tbody>
        </table>
      </div>

      <!-- Annexure III: Full Budget Summary Table -->
      <h3 style="font-family: var(--font-headline); font-weight: 700; margin: 0 0 var(--space-sm) 0;">ඇමුණුම III: 2025–2027 සම්පූර්ණ අයවැය ඇස්තමේන්තු සාරාංශය (රු. බිලියන සහ ද.දේ.නි. %)</h3>
      <div class="table-scroll">
        <table class="charter-table">
          <thead>
            <tr>
              <th>මූල්‍ය අයිතමය (Fiscal Item)</th>
              <th class="num">2025 (තාවකාලික)</th>
              <th class="num">2026 සංශෝධිත</th>
              <th class="num">2027 මූලික අයවැය</th>
              <th class="num">2027 (පරිපූරක සමඟ)</th>
              <th class="num">2027 % GDP (පරිපූරක සමඟ)</th>
            </tr>
          </thead>
          <tbody>
            <tr><td><strong>මුළු ආදායම සහ ප්‍රදාන (Total Revenue & Grants)</strong></td><td class="num">5,486</td><td class="num">5,981</td><td class="num">6,180</td><td class="num"><strong>6,180</strong></td><td class="num"><strong>15.8%</strong></td></tr>
            <tr><td>මුළු ආදායම (Total Revenue)</td><td class="num">5,449</td><td class="num">5,951</td><td class="num">6,150</td><td class="num">6,150</td><td class="num">15.8%</td></tr>
            <tr><td>&nbsp;&nbsp;බදු ආදායම (Tax Revenue)</td><td class="num">5,049</td><td class="num">5,478</td><td class="num">5,687</td><td class="num">5,687</td><td class="num">14.6%</td></tr>
            <tr><td>&nbsp;&nbsp;&nbsp;&nbsp;ආදායම් බදු (Income Tax)</td><td class="num">1,139</td><td class="num">1,311</td><td class="num">1,341</td><td class="num">1,341</td><td class="num">—</td></tr>
            <tr><td>&nbsp;&nbsp;&nbsp;&nbsp;භාණ්ඩ හා සේවා මත බදු (Taxes on Goods & Services)</td><td class="num">3,198</td><td class="num">3,454</td><td class="num">3,592</td><td class="num">3,592</td><td class="num">—</td></tr>
            <tr><td>&nbsp;&nbsp;&nbsp;&nbsp;විදේශ වෙළඳාම මත බදු (Taxes on External Trade)</td><td class="num">712</td><td class="num">713</td><td class="num">754</td><td class="num">754</td><td class="num">—</td></tr>
            <tr><td>&nbsp;&nbsp;බදු නොවන ආදායම (Non-Tax Revenue)</td><td class="num">400</td><td class="num">473</td><td class="num">463</td><td class="num">463</td><td class="num">1.2%</td></tr>
            <tr><td>ප්‍රදාන (Grants)</td><td class="num">36</td><td class="num">30</td><td class="num">30</td><td class="num">30</td><td class="num">0.1%</td></tr>
            <tr><td><strong>මුළු වියදම (Total Expenditure)</strong></td><td class="num">6,230</td><td class="num">7,309</td><td class="num">7,673</td><td class="num"><strong>7,933</strong></td><td class="num"><strong>20.3%</strong></td></tr>
            <tr><td><strong>වර්තන වියදම (Recurrent Expenditure)</strong></td><td class="num">5,232</td><td class="num">5,848</td><td class="num">5,934</td><td class="num"><strong>5,944</strong></td><td class="num"><strong>15.2%</strong></td></tr>
            <tr><td>&nbsp;&nbsp;වැටුප් හා වේතන (Salaries & Wages)</td><td class="num">1,164</td><td class="num">1,289</td><td class="num">1,410</td><td class="num">1,410</td><td class="num">—</td></tr>
            <tr><td>&nbsp;&nbsp;වෙනත් භාණ්ඩ හා සේවා (Other Goods & Services)</td><td class="num">335</td><td class="num">370</td><td class="num">409</td><td class="num">409</td><td class="num">—</td></tr>
            <tr><td>&nbsp;&nbsp;පොළී ගෙවීම් (Interest Payments)</td><td class="num">2,501</td><td class="num">2,617</td><td class="num">2,643</td><td class="num">2,643</td><td class="num">6.8%</td></tr>
            <tr><td>&nbsp;&nbsp;සහනාධාර හා පැවරුම් (Subsidies & Transfers)</td><td class="num">1,233</td><td class="num">1,572</td><td class="num">1,472</td><td class="num">1,482</td><td class="num">—</td></tr>
            <tr><td><strong>රාජ්‍ය ආයෝජන / ප්‍රාග්ධන වියදම (Public Investment)</strong></td><td class="num">1,016</td><td class="num">1,480</td><td class="num">1,750</td><td class="num"><strong>2,000</strong></td><td class="num"><strong>5.1%</strong></td></tr>
            <tr><td>අනෙකුත් (Other)</td><td class="num">(18)</td><td class="num">(19)</td><td class="num">(11)</td><td class="num">(11)</td><td class="num">—</td></tr>
            <tr><td>ආදායම් අතිරික්තය (+) / හිඟය (-)</td><td class="num">217</td><td class="num">103</td><td class="num">216</td><td class="num">206</td><td class="num">0.5%</td></tr>
            <tr><td>ප්‍රාථමික අතිරික්තය (+) / හිඟය (-) (Primary Balance)</td><td class="num">1,756</td><td class="num">1,289</td><td class="num">1,150</td><td class="num">890</td><td class="num">2.3%</td></tr>
            <tr class="row-total"><td>අයවැය අතිරික්තය (+) / හිඟය (-) (Budget Balance)</td><td class="num">(745)</td><td class="num">(1,328)</td><td class="num">(1,493)</td><td class="num">(1,753)</td><td class="num">(4.5%)</td></tr>
            <tr><td>මුළු විදේශ මූල්‍යනය (ශුද්ධ)</td><td class="num">142</td><td class="num">200</td><td class="num">110</td><td class="num">110</td><td class="num">—</td></tr>
            <tr><td>මුළු දේශීය මූල්‍යනය (ශුද්ධ)</td><td class="num">602</td><td class="num">1,128</td><td class="num">1,383</td><td class="num">1,643</td><td class="num">—</td></tr>
          </tbody>
        </table>
      </div>
    </section>

  </main>

  <footer class="site-footer">
    <div class="site-footer-inner">
      <div><strong>මූලාශ්‍ර සටහන (Sources):</strong> මෙම උපකරණ පුවරුවේ සියලුම සංඛ්‍යාත්මක දත්ත, බදු අනුපාත, දිනයන් සහ ප්‍රතිපත්ති ප්‍රතිඥා 2026 නොවැම්බර් 12 දින ශ්‍රී ලංකා පාර්ලිමේන්තුවට ඉදිරිපත් කරන ලද <strong>81 වන අයවැය කථාව – 2027 (Budget Speech – 2027)</strong> සහ එහි ඇමුණුම් I, II, III, IV, V (මුදල්, ක්‍රමසම්පාදන සහ ආර්ථික සංවර්ධන අමාත්‍යාංශය) මත පදනම් වේ.</div>
      <div><strong>සටහන:</strong> නිල රාජ්‍ය ප්‍රතිඥා සහ සාර්ව ආර්ථික විශ්ලේෂණාත්මක අර්ථකථන ක්ෂේත්‍ර වාර්තා තුළ පැහැදිලිව වෙන් කර දක්වා ඇත.</div>
    </div>
  </footer>

  <script>
    // Defensive state and verified dataset
    const APP_STATE = {
      scenario: 'supp', // 'supp' (with Rs. 260 Bn Ditwah supplementary) or 'base'
      unit: 'bn',       // 'bn' (Rs. Billion) or 'gdp' (% of GDP)
      activeSector: 'all',
      annex2SortCol: 'none',
      annex2SortDir: 'desc'
    };

    const FISCAL_CARDS_DATA = [
      {
        id: 'revenue',
        label: `රජයේ මුළු ආදායම සහ ප්‍රදාන (Total Revenue & Grants)`,
        valBnBase: `රු. බිලියන 6,180`,
        valBnSupp: `රු. බිලියන 6,180`,
        valGdpBase: `ද.දේ.නි. යෙන් 15.8%`,
        valGdpSupp: `ද.දේ.නි. යෙන් 15.8%`,
        compBase: `2026 සංශෝධිත: රු. බිලියන 5,981 (16.6% GDP) | +3.3% වර්ධනය`,
        compSupp: `2026 සංශෝධිත: රු. බිලියන 5,981 (16.6% GDP) | +3.3% වර්ධනය`,
        deltaClass: `positive`,
        note: `බදු ආදායම රු. බිලියන 5,687 (14.6% GDP), බදු නොවන ආදායම රු. බිලියන 463 සහ ප්‍රදාන රු. බිලියන 30 කි. ආදායම් බදු (1,341 Bn), භාණ්ඩ/සේවා බදු (3,592 Bn) සහ විදේශ වෙළඳ බදු (754 Bn) මීට ඇතුළත්ය. මධ්‍යකාලීන ඉලක්කය ≥16% හා දිගුකාලීනව 20% කි.`
      },
      {
        id: 'totalExp',
        label: `මුළු රාජ්‍ය වියදම (Total Expenditure)`,
        valBnBase: `රු. බිලියන 7,673`,
        valBnSupp: `රු. බිලියන 7,933`,
        valGdpBase: `ද.දේ.නි. යෙන් 19.7%`,
        valGdpSupp: `ද.දේ.නි. යෙන් 20.3%`,
        compBase: `2026 සංශෝධිත: රු. බිලියන 7,309 (20.3% GDP) | +5.0%`,
        compSupp: `2026 සංශෝධිත: රු. බිලියන 7,309 (20.3% GDP) | +8.5%`,
        deltaClass: `warning`,
        note: `දිට්වා ප්‍රතිසංස්කරණ පරිපූරක ඇස්තමේන්තුව (රු. බිලියන 260) හේතුවෙන් 2027 ප්‍රාථමික වියදම තාවකාලිකව GDP යෙන් 13.6% දක්වා ඉහළ යන අතර 2028 සිට 13% මට්ටමට ගෙන ඒමට අපේක්ෂිතය.`
      },
      {
        id: 'capExp',
        label: `ප්‍රාග්ධන වියදම / රාජ්‍ය ආයෝජන (Capital Expenditure)`,
        valBnBase: `රු. බිලියන 1,750`,
        valBnSupp: `රු. බිලියන 2,000`,
        valGdpBase: `ද.දේ.නි. යෙන් 4.5% (4.48%)`,
        valGdpSupp: `ද.දේ.නි. යෙන් 5.1% (5.12%)`,
        compBase: `2026 සංශෝධිත: රු. බිලියන 1,480 (4.1% GDP) | +18.2%`,
        compSupp: `2026 සංශෝධිත: රු. බිලියන 1,480 (4.1% GDP) | +35.1%`,
        deltaClass: `positive`,
        note: `2027 සිට රාජ්‍ය ආයෝජන GDP යෙන් 4% ඉක්මවා පවත්වා ගැනීම රජයේ ඉලක්කයයි. මූලික අයවැයෙන් 4.48% (රු. 1,750 Bn) හා දිට්වා පරිපූරකයෙන් 0.64% (රු. 250 Bn ප්‍රාග්ධන + රු. 10 Bn වර්තන) වෙන් කෙරේ.`
      },
      {
        id: 'recExp',
        label: `වර්තන වියදම (Recurrent Expenditure)`,
        valBnBase: `රු. බිලියන 5,934`,
        valBnSupp: `රු. බිලියන 5,944`,
        valGdpBase: `ද.දේ.නි. යෙන් 15.2%`,
        valGdpSupp: `ද.දේ.නි. යෙන් 15.2%`,
        compBase: `2026 සංශෝධිත: රු. බිලියන 5,848 (16.2% GDP) | GDP පංගුව -1.0%`,
        compSupp: `2026 සංශෝධිත: රු. බිලියන 5,848 (16.2% GDP) | GDP පංගුව -1.0%`,
        deltaClass: `positive`,
        note: `පොළී ගෙවීම් රු. බිලියන 2,643 (6.8% GDP), සහනාධාර හා පැවරුම් රු. බිලියන 1,482 (මූලික 1,472), වැටුප් හා වේතන රු. බිලියන 1,410 සහ අනෙකුත් භාණ්ඩ හා සේවා රු. බිලියන 409 කින් සමන්විත වේ.`
      },
      {
        id: 'deficit',
        label: `අයවැය හිඟය (Budget Deficit)`,
        valBnBase: `(රු. බිලියන 1,493)`,
        valBnSupp: `(රු. බිලියන 1,753)`,
        valGdpBase: `ද.දේ.නි. යෙන් (3.8%)`,
        valGdpSupp: `ද.දේ.නි. යෙන් (4.5%)`,
        compBase: `2026 සංශෝධිත: (රු. බිලියන 1,328) (-3.7% GDP) | 2025: -2.3%`,
        compSupp: `2026 සංශෝධිත: (රු. බිලියන 1,328) (-3.7% GDP) | මධ්‍යකාලීන සීමාව < 5%`,
        deltaClass: `negative`,
        note: `ප්‍රාථමික අතිරික්තය (Primary Surplus) රු. බිලියන 890 ක් (2.3% GDP; මූලික අයවැයේදී 1,150 Bn / 2.9% GDP) ලෙස පවතී. 2026 සැප්තැම්බර් අවසන් වන විට ප්‍රාථමික අතිරික්තය රු. බිලියන 1,844 ක් විය.`
      },
      {
        id: 'debt',
        label: `මධ්‍යම රජයේ ණය සහ ණය සේවාකරණය (Public Debt)`,
        valBnBase: `GDP යෙන් 95% (2025 අග)`,
        valBnSupp: `GDP යෙන් 95% (2025 අග)`,
        valGdpBase: `2032 IMF පුරෝකථනය: 87%`,
        valGdpSupp: `2032 IMF පුරෝකථනය: 87%`,
        compBase: `2022 අර්බුද සමය: 114% GDP | 2027 විදේශ ණය සේවා: USD 2,986 Mn`,
        compSupp: `2022 අර්බුද සමය: 114% GDP | 2027 දළ ණය සීමාව: රු. බිලියන 3,800`,
        deltaClass: `positive`,
        note: `PDMO වාර්තා අනුව මධ්‍යම රජයේ ණය 2022 (114%) සිට 2025 අවසානයේ 95% දක්වා අඩු විය. ආදායමෙන් පොළී ගෙවීමේ ප්‍රතිශතය 2022 දී 79.1% සිට 2026 සැප්තැම්බර් වන විට 39.6% දක්වා පහත වැටුණි.`
      }
    ];

    const SECTORS_DATA = [
      {
        id: 'transport',
        name: `1. ප්‍රවාහන, මහාමාර්ග, දුම්රිය සහ ගුවන් සේවා`,
        enName: `Transport, Highways, Railways & Aviation`,
        headlineStatLabel: `මහාමාර්ග, අධිවේගී හා දුම්රිය සමස්ත ආයෝජනය`,
        headlineStatValue: `රු. බිලියන 487 + රු. බිලියන 95 (පොදු ප්‍රවාහන)`,
        allocations: [
          `මහාමාර්ග, අධිවේගී මාර්ග හා දුම්රිය සංවර්ධනය: මූලික අයවැයෙන් රු. බිලියන 251 + නව යෝජනා රු. බිලියන 146 + දිට්වා පරිපූරකයෙන් රු. බිලියන 90 = මුළු රු. බිලියන 487.`,
          `කොළඹ උපනගර දුම්රිය විදුලි කරණය (Suburban Rail Electrification — සමස්ත මාර්ග 3 කට රු. බිලියන 1,200+ සැලසුමේ පළමු අදියර): 2027 සඳහා රු. මිලියන 80,000 (මරදාන–හෝමාගම රු. මි. 45,000, මරදාන–රාගම රු. මි. 16,400, මරදාන–පානදුර රු. මි. 17,700, ඉඩම්/මෙහෙයුම් රු. මි. 900).`,
          `මධ්‍යම අධිවේගී මාර්ගය (Central Expressway): කඩවත–මීරිගම රු. මි. 53,450 (2028 සැප්. නිම කිරීමට), රඹුක්කන–ගලගෙදර රු. මි. 23,050 (2029 ජූලි), පොතුහැර–රඹුක්කන රු. මි. 4,500 (2027 මැයි), කුරුණෑගල–ගලේවෙල රු. මි. 30,000, සම්බන්ධක මාර්ග රු. මි. 8,500.`,
          `රුවන්පුර අධිවේගී මාර්ගය (කහතුඩුව–ඉංගිරිය): 2027 සඳහා රු. මිලියන 27,000; මාර්ග පුළුල් කිරීම රු. මි. 22,000; ග්‍රාමීය මාර්ග හා පාලම් සඳහා ආසන්න වශයෙන් රු. බිලියන 100.`,
          `පොදු ප්‍රවාහන නවීකරණය: වාර්තාගත රු. මිලියන 95,000 — මෙට්‍රෝ බස් (50 ක් අලුතින් + චීන ප්‍රදාන විදුලි බස් 100 හා ඩිපෝ/ආරෝපණ පහසුකම් රු. මි. 4,500), ග්‍රාමීය කුඩා බස් 250 (රු. මි. 5,000), නව දුම්රිය 5 (රු. මි. 5,000), දුම්රිය ස්ථාන අලුත්වැඩියා (රු. මි. 2,000), මෝටර් රථ ප්‍රවාහන ඩිජිටල්කරණය හා Demerit Points පද්ධතිය (රු. මි. 2,800).`,
          `ගුවන් සේවා (Aviation): කටුනායක (BIA) පර්යන්ත 1 පුළුල් කිරීම රු. මි. 15,000 (AASL), දේශීය පර්යන්තය රු. මි. 800, රත්මලාන ධාවන පථය දිගු කිරීම (1,400m → 1,771m) රු. මි. 6,000 (AASL), සීගිරිය රු. මි. 100.`
        ],
        commitments: [
          `ඉන්දීය ණය ආධාර යටතේ උඩරට දුම්රිය මාර්ගය 2027 පළමු කාර්තුවේ මහනුවර දක්වා ද, 2027 මැද භාගයේ බදුල්ල දක්වා ද සම්පූර්ණයෙන් පුනරුත්ථාපනය කිරීම.`,
          `මෙට්‍රෝ බස් සේවාව කොළඹින් ඔබ්බට මහනුවර, ගාල්ල සහ යාපනය නාගරික කලාප දක්වා ව්‍යාප්ත කිරීම සහ දුර ගමන් සඳහා වායුසමීකරණය කළ බස් 600 ක් ආනයනය කිරීම.`,
          `මෝටර් රථ ප්‍රවාහන දෙපාර්තමේන්තුව හා ශ්‍රී ලංකා පොලිසිය ඒකාබද්ධ ඩිජිටල් රියදුරු ලකුණු කපාහැරීමේ පද්ධතියක් (Driver Demerit Points System) ස්ථාපිත කිරීම.`
        ],
        beneficiaries: [
          `බස්නාහිර පළාතේ සහ කොළඹ උපනගරික දුම්රිය/මෙට්‍රෝ බස් මඟීන් (කැලණිවැලි, ප්‍රධාන සහ මුහුදුබඩ මාර්ග).`,
          `පටු කඳුකර හා ග්‍රාමීය මාර්ගවල ගමන් ගන්නා ජනතාව (ආසන 22 සහ 33 කුඩා බස් රථ 250 මඟින්) සහ උඩරට දුම්රිය සේවා මඟීන්.`,
          `වයඹ, සබරගමුව, මධ්‍යම සහ උතුරු-නැගෙනහිර පාලම් හා අධිවේගී මාර්ග කලාපවල ජනතාව හා ප්‍රවාහන සැපයුම්කරුවන්.`
        ],
        investments: [
          `කටුනායක ගුවන් තොටුපළේ ගුවන් භාණ්ඩ ප්‍රති-අපනයන මධ්‍යස්ථානය (Re-export Cargo Hub) Build-Operate-Transfer (BOT) ක්‍රමය යටතේ පෞද්ගලික අංශයේ සහභාගීත්වයෙන් සංවර්ධනය කිරීම.`,
          `මත්තල ජාත්‍යන්තර ගුවන් තොටුපළේ (සමුච්චිත අලාභය රු. මි. 70,000+) මෙහෙයුම්, දත්ත මධ්‍යස්ථාන (Data Centres), ආහාර සැපයුම් සහ ගුවන් යානා නඩත්තු (MRO) සඳහා ජාත්‍යන්තර ආයෝජකයින්ගෙන් 2027 දී RFP කැඳවීම.`,
          `පෞද්ගලික මාර්ග බලපත්‍ර හිමියන්ට නවීන Low-Floor මෙට්‍රෝ බස් රථ යෙදවීමට දිරිගැන්වීම.`
        ],
        implications: `දුම්රිය විදුලි කරණය සහ අධිවේගී මාර්ග සඳහා වන රු. බිලියන 487 ක ප්‍රාග්ධන තල්ලුව මධ්‍යකාලීනව නාගරික ප්‍රවාහන තදබදය, ඉන්ධන ආනයන බිල්පත සහ ප්‍රවාහන සැපයුම් පිරිවැය (Logistics Cost) අඩු කිරීමට ඉවහල් වේ. කෙසේ වෙතත්, රු. බිලියන 1,200 ක් ඉක්මවන දුම්රිය විදුලි කරණ ව්‍යාපෘතියේ මූල්‍ය ප්‍රතිපාදන සුරක්ෂිත කිරීම සහ ඉඩම් අත්පත් කරගැනීමේ ප්‍රමාදයන් වළක්වා ගැනීම කාලරාමු සපුරාලීමේදී තීරණාත්මක වනු ඇත.`
      },
      {
        id: 'energy',
        name: `2. බලශක්ති හා විදුලිබල ක්ෂේත්‍රය`,
        enName: `Energy & Power Sector`,
        headlineStatLabel: `ජාල ස්ථායිතා ආයෝජනය සහ සූර්ය බැටරි සහනාධාරය`,
        headlineStatValue: `රු. බිලියන 26.5 + රු. මිලියන 3,500`,
        allocations: [
          `ජාතික විදුලිබල ජාලය තාක්ෂණිකව ශක්තිමත් කිරීම: රු. බිලියන 26.5 (නව හබරණ හා මන්නාරම 75MVA Synchronous Condensers, පාදුක්ක 300MVAr STATCOM — ලෝක බැංකු සහාය 2027–2029).`,
          `ගෘහස්ථ වහල මත සූර්ය බැටරි සහනාධාරය (Net Plus): kWh 1 කට රු. 25,000 බැගින් (උපරිම kWh 10 / රු. 250,000 දක්වා) මුළු ප්‍රතිපාදනය රු. මිලියන 3,500 + බැටරි ආනයන PAL බද්ද 2027 ජන. 1 සිට ඉවත් කිරීම.`,
          `බැටරි ගබඩා පද්ධති (BESS): 2026 (160 MW) → 2027 (560 MW) → 2029 (1,245 MW). නොරොච්චෝලේ හදිසි 30 MW BESS ස්ථාපනය.`,
          `උතුරු ප්‍රධාන සම්ප්‍රේෂණ ජාලය (කිලිනොච්චිය–නව හබරණ 400 kV): මූලික කටයුතු රු. මි. 500 (AIIB USD 150 Mn අපේක්ෂිත).`,
          `සුහුරු මීටර් (Smart Meters): ADB USD 12 Mn ප්‍රදානයෙන් ඒකක 180+ පාරිභෝගිකයන් 300,000 කට නොමිලේ + LECO කලාපයේ 120+ සැමට.`,
          `ඛනිජ තෙල් යටිතල පහසුකම්: කොළොන්නාව–වරාය නල මාර්ගය රු. මි. 16,332 (මාස 18 කින්); මුතුරාජවෙල–BIA Jet A1 නල මාර්ගය හා 92,000m³ ටැංකි රු. මි. 22,340; ගබඩා ධාරිතාව 126,000m³ කින් (දින 45 දක්වා) ඉහළ නැංවීම.`
        ],
        commitments: [
          `ස්ථාපිත ධාරිතාවෙන් පුනර්ජනනීය බලශක්ති පංගුව වත්මන් 62% සිට 2029 වන විට 69% දක්වා ඉහළ නැංවීම.`,
          `2027 දී සුළං බලය 50 MW ක් (2029 වන විට නව 370 MW සමඟ මුළු 674 MW) එකතු කිරීම සහ කුලියාපිටිය, පේරාදෙණිය, බත්තරමුල්ල, දෙහිවල බෙදාහැරීම් පාලන මධ්‍යස්ථාන (DCC) 4 ක් පිහිටුවීම.`,
          `මන්නාරම් ද්‍රෝණියේ කොටස් 4 ක තෙල් හා ස්වාභාවික වායු ගවේෂණ ලංසු 2027 පෙබරවාරි 2 විවෘත කිරීම.`
        ],
        beneficiaries: [
          `වහල මත සූර්ය පැනල සහ බැටරි සවිකරන ගෘහස්ථ විදුලි පාරිභෝගිකයන් (රු. 250,000 දක්වා සහනාධාර සහ PAL බදු සහන හරහා).`,
          `නොමිලේ සුහුරු මීටර් හිමිවන ඉහළ ඒකක භාවිත කරන ගෘහස්ථ හා වාණිජ පාරිභෝගිකයන් 300,000+ පිරිස.`,
          `කර්මාන්තශාලා සහ සමුද්‍රීය/ගුවන් සේවා අංශ (විදුලි බිඳවැටීම් අවම වීමෙන් සහ Offshore Bunkering / Jet A1 සැපයුම් වැඩිදියුණු වීමෙන්).`
        ],
        investments: [
          `රන්දෙණිගල, දැඳුරු ඔය, රිදියගම, කාසල්රී ඇතුළු ජලාශ 10 ක 10% හෝ ඊට අඩු ජල පෘෂ්ඨයකින් 500 MW පාවෙන සූර්ය විදුලි (Floating Solar) ව්‍යාපෘති — 2027 ජනවාරි පෞද්ගලික ආයෝජන යෝජනා කැඳවීම.`,
          `නොරොච්චෝලේ–වාරියපොල, මොනරාගල–හම්බන්තොට (220 kV) සහ නව හබරණ–කිරිඳිවැල (400 kV) සම්ප්‍රේෂණ මාර්ග සඳහා පෞද්ගලික ආයෝජන කැඳවීම.`,
          `සපුගස්කන්ද තෙල් පිරිපහදුව දිනකට බැරල් 50,000 සිට 100,000 දක්වා PPP ක්‍රමයෙන් පුළුල් කිරීමට 2027 දී RFP කැඳවීම.`
        ],
        implications: `2025 පෙබරවාරි සහ 2026 ඔක්තෝබර් ජාතික විදුලි බිඳවැටීම්වලින් පසු BESS ධාරිතාව 560 MW දක්වා වැඩි කිරීම සහ තරගකාරී ලංසුවලින් මිල 11% කින් අඩු කරගැනීම බලශක්ති පද්ධති ස්ථාවරත්වයට තීරණාත්මක පියවරකි. PAL බද්ද ඉවත් කිරීම සහ ගෘහස්ථ බැටරි සහනාධාරය දහවල් අතිරික්ත සූර්ය බලය රාත්‍රී උච්ච ඉල්ලුමට (Peak Demand) ගබඩා කර ඩීසල්/තාප විදුලි පිරිවැය අඩු කිරීමට උපකාරී වනු ඇත.`
      },
      {
        id: 'digital_gov',
        name: `3. ඩිජිටල් ආර්ථිකය, රාජ්‍ය පාලනය සහ නීති ප්‍රතිසංස්කරණ`,
        enName: `Digital Economy, Public Governance & Legal Reforms`,
        headlineStatLabel: `ඩිජිටල් පරිවර්තනය + දිස්ත්‍රික් සංවර්ධන + ආරක්ෂක/රාජ්‍ය සේවා දීමනා`,
        headlineStatValue: `රු. මිලියන 12,200 (ඩිජිටල්) + රු. මිලියන 50,000 (දිස්ත්‍රික්)`,
        allocations: [
          `ඩිජිටල් ආර්ථික පරිවර්තනය: රු. මිලියන 10,000; රාජ්‍ය සේවා ඩිජිටල් නවීකරණය: රු. මිලියන 2,200 (+ රාජ්‍ය ආයතනවලට නව පරිගණක තොග සඳහා රු. මිලියන 4,500).`,
          `ජාතික තනි වෙළඳ කවුළුව (National Single Window for Trade): රු. මි. 1,990; ජාතික තනි ආයෝජන කවුළුව: රු. මි. 100; ශ්‍රී ලංකා රේගු ස්කෑනර් පද්ධති (Body/Container Scanners): රු. මි. 1,000.`,
          `දිස්ත්‍රික් සංවර්ධන හා විමධ්‍යගත අයවැය: රු. මිලියන 50,000 (දිස්ත්‍රික්කයකට රු. මි. 2,000; මන්ත්‍රීවරයෙකුට රු. මි. 10 බැගින් රු. මි. 2,250).`,
          `පළාත් පාලන ආයතන: මූල්‍යමය වශයෙන් දුර්වල පළාත් පාලන ආයතන 46 ක වැටුප් 100% ක් ආවරණය + ප්‍රාග්ධන වැඩසටහන් රු. මි. 1,750 + ආදායම් ඉපැයීමේ 4-වසර ව්‍යාපෘතිය රු. මි. 1,000; දිස්ත්‍රික්/ප්‍රාදේශීය ලේකම් කාර්යාල රු. මි. 2,465.`,
          `රාජ්‍ය සේවා වැටුප් හා දීමනා සංශෝධන: ත්‍රිවිධ හමුදා/පොලිස්/බන්ධනාගාර දීමනා රු. මි. 34,800; ග්‍රාම නිලධාරී/ක්ෂේත්‍ර නිලධාරීන් රු. මි. 3,000; 2020–2024 විශ්‍රාමික අන්තර්කාලීන දීමනා රු. මි. 4,000; අධිකරණ කාර්ය මණ්ඩල රු. මි. 1,500; විධායක නිලධාරී ප්‍රවාහන දීමනාව රු. 50,000 → 100,000 (රු. මි. 7,000) හා EV දීමනාව 150% කින් ඉහළට.`
        ],
        commitments: [
          `වසර 100 කට වඩා පැරණි නීති යාවත්කාලීන කිරීම: බේරා ගැනීම, පුනරුත්ථාපන හා වස්තු භංගත්ව පනත (2026 අංක 12), AML/CFT පනත් (2026 අංක 16, 17, 18), ක්ෂුද්‍ර මූල්‍ය හා ණය නියාමන අධිකාරිය පිහිටුවීම (2026 අංක 9), රේගු ආඥා පනත (සංශෝධන) 2027 මුලදී සම්මත කිරීම.`,
          `රජයට කොටස් හිමි සමාගම් 34 ක් කළමනාකරණයට පරිපාලක සමාගම් (Holding Company) පනත් කෙටුම්පත, PPP පනත (2027 මුල පාර්ලිමේන්තුවට), ආයෝජන ආරක්ෂණ පනත, රාජ්‍ය දේපළ කළමනාකරණ පනත සහ ජාතික සංඛ්‍යාලේඛන පනත ගෙන ඒම.`,
          `රේගු දිගු කාමරය (Custom Long Room) කඩදාසි රහිත (Paperless) කිරීම හා සියලුම ඩිජිටල් රාජ්‍ය සේවා W3C ප්‍රවේශ්‍යතා ප්‍රමිතීන්ට අනුකූල කිරීම අනිවාර්ය කිරීම.`
        ],
        beneficiaries: [
          `ආනයන-අපනයන ව්‍යාපාරිකයන් සහ ආයෝජකයන් (National Single Window හා Paperless රේගු සේවා හරහා).`,
          `ත්‍රිවිධ හමුදා, පොලිස්, බන්ධනාගාර, අධිකරණ සහායක, ග්‍රාම නිලධාරී, විධායක නිලධාරීන් සහ 2020–2024 විශ්‍රාමික ප්‍රජාව.`,
          `ක්ෂුද්‍ර මූල්‍ය ණය උගුලේ සිරවී සිටි ගනුදෙනුකරුවන් (නව නියාමන අධිකාරිය මඟින්).`
        ],
        investments: [
          `පෞද්ගලික අංශයේ සහ ජාත්‍යන්තර අත්දැකීම් ඇති වෘත්තිකයන්ගෙන් සමන්විත, 100% ක් භාණ්ඩාගාරය හිමි ආයෝජන ප්‍රවර්ධන සමාගමක් (Gov Tech වැටුප් පරිමාණ සහිතව) පිහිටුවීම.`,
          `PPP පනත යටතේ පෞද්ගලික අංශයේ යටිතල පහසුකම් හවුල්කාරිත්වයන් සඳහා නෛතික සුරක්ෂිතභාවය ලබාදීම.`
        ],
        implications: `ආදායම් බදු පනතේ 73 වන වගන්තිය සංශෝධනය කර මාර්ගගත ප්‍රචාරණය හා Cloud සේවා වැනි දුරස්ථ ඩිජිටල් සේවා බදු පදනමට නිශ්චිතව ඇතුළත් කිරීම සහ Single Window පද්ධති ක්‍රියාත්මක කිරීම රාජ්‍ය ආදායම් කාන්දුවීම් වැළැක්වීමටත්, ව්‍යාපාර කිරීමේ පහසුව (Ease of Doing Business) ඉහළ නැංවීමටත් ඉවහල් වේ. එහෙත් රාජ්‍ය සේවා දීමනා වැඩිවීම් සමඟ වැටුප් බිල රු. බිලියන 1,410 දක්වා ඉහළ යන බැවින් රාජ්‍ය ඵලදායීතාව ඉහළ නැංවීම අත්‍යවශ්‍ය වේ.`
      },
      {
        id: 'agriculture',
        name: `4. කෘෂිකර්ම, පශු සම්පත්, වාරිමාර්ග සහ ඉඩම්`,
        enName: `Agriculture, Livestock, Irrigation & Lands`,
        headlineStatLabel: `එල්නිනෝ අවදානම් කළමනාකරණය සහ මුන්දෙනි ආරු ජලාශය`,
        headlineStatValue: `රු. මිලියන 5,000 + රු. මිලියන 1,000`,
        allocations: [
          `එල්නිනෝ අවදානම් අවම කිරීම සහ හදිසි ප්‍රතිචාර (El Niño Risk Mitigation & Emergency Response): රු. මිලියන 5,000.`,
          `මුන්දෙනි ආරු ජලාශය ඉදිකිරීම (Construction of Mundeni Aru Reservoir): රු. මිලියන 1,000.`,
          `යාන්ත්‍රික වී වේළීමේ පහසුකම් සැලසීම (Mechanical Paddy Drying): රු. මිලියන 300.`,
          `එළු පාලනය සඳහා විභවයක් ඇති දිස්ත්‍රික්කවල ගොවිපළ පුළුල් කිරීම: රු. මිලියන 300.`,
          `වාරිමාර්ග ක්ෂේත්‍රයේ ශක්‍යතා අධ්‍යයන කඩිනම් කිරීම: රු. මිලියන 200.`
        ],
        commitments: [
          `ඵලදායීතාවට දායක නොවන අනිසි සහනාධාර මත යැපීම වෙනුවට, ඵලදායී නොවන ඉඩම් ඵලදායී වගාවන් සඳහා යොමු කිරීම, දේශගුණයට ගැළපෙන තාක්ෂණය, ජල කළමනාකරණය, ගබඩා/ශීතාගාර පහසුකම් සහ ඩිජිටල් පද්ධති සඳහා ප්‍රමුඛතාව දීම.`,
          `ආයෝජකයින් වෙත රජයේ ඉඩම් ලබාදීමේ ප්‍රමාදයන් අවම කිරීමට සහ ව්‍යාපෘතියේ ජාතික වැදගත්කම හා රැකියා උත්පාදනය අනුව සහන නිර්දේශ කිරීමට කැබිනට් නිලධාරී කමිටුවක් පත් කිරීම.`
        ],
        beneficiaries: [
          `2027 පෙබරවාරි එල්නිනෝ නියං/කාලගුණික බලපෑම්වලට මුහුණ දිය හැකි ගොවි ප්‍රජාව සහ ආහාර පාරිභෝගිකයන්.`,
          `නැගෙනහිර කලාපයේ (මුන්දෙනි ආරු) වාරි ගොවීන් සහ පශු සම්පත් (එළු පාලන) ගොවීන්.`,
          `අස්වනු නෙළන කාලයේ වී වේළීමේ ගැටලුවලට මුහුණ දෙන සුළු හා මධ්‍ය පරිමාණ වී ගොවීන් හා මෝල් හිමියන්.`
        ],
        investments: [
          `රජයේ ඉඩම් ලබාදීමේ විධිමත් ක්‍රමවේදය හරහා කෘෂි-ආහාර සැකසුම් (Agri-food processing), ශීතාගාර දාම (Cold Chain) සහ වාණිජ වගා ආයෝජන සඳහා පෞද්ගලික අංශයට ප්‍රවේශය විවර වීම.`
        ],
        implications: `2027 පෙබරවාරි මාසයේදී 100% සම්භාවිතාවකින් පුරෝකථනය කර ඇති එල්නිනෝ කාලගුණික තත්ත්වය හේතුවෙන් කෘෂිකාර්මික නිෂ්පාදනය අඩාල වීමේ හා ආහාර උද්ධමනය ඉහළ යාමේ අවදානම පවතී. රු. බිලියන 5 ක හදිසි ප්‍රතිචාර අරමුදල සහ යාන්ත්‍රික වී වේළීමේ පහසුකම් පසු-අස්වනු හානි අවම කර ආහාර සුරක්ෂිතතාව ආරක්ෂා කිරීමට උපකාරී වේ (සටහන: ප්‍රධාන කෘෂිකර්ම අමාත්‍යාංශ පරිච්ඡේදයේ සෙසු විස්තර ලබා දුන් මූලාශ්‍ර උපුටා ගැනීම්වල ඇතුළත් නොවූ බැවින්, සත්‍යාපිත කථා කොටස් හා ඇමුණුම II දත්ත පමණක් මෙහි ඇතුළත් කර ඇත).`
      },
      {
        id: 'plantation_fisheries',
        name: `5. වැවිලි සහ ධීවර ක්ෂේත්‍රය`,
        enName: `Plantations & Fisheries Sector`,
        headlineStatLabel: `තේ/රබර් පොහොර සහනාධාර + පේසාලේ හා ධීවර නැංගුරම්පොළවල්`,
        headlineStatValue: `රු. මිලියන 10,670 (වැවිලි) + රු. මිලියන 8,250 (ධීවර)`,
        allocations: [
          `කුඩා තේ වතු හිමියන්ට පොහොර මිටියකට රු. 4,000 ක සහනාධාරය: රු. මිලියන 5,000; තේ නැවත වගාව හා පාළු සිටුවීම: රු. මිලියන 820.`,
          `රබර් වගාව සඳහා රු. 4,000 පොහොර සහනාධාරය: රු. මිලියන 1,000; රබර් නව වගාව හා නැවත වගාව (සාම්ප්‍රදායික නොවන කලාප ඇතුළුව): රු. මිලියන 650.`,
          `වතු කම්කරු ඵලදායීතාව හා යටිතල පහසුකම් (විවේකාගාර, වැසිකිළි, ප්‍රජා ශක්ති මධ්‍යස්ථාන): රු. මිලියන 3,000 + දිනකට රු. 200 දිරි දීමනාව 2027 දීත් අඛණ්ඩව පවත්වාගෙන යාම.`,
          `ධීවර නැංගුරම්පොළවල් ඉදිකිරීම හා පේසාලේ ධීවර වරාය වැඩිදියුණු කිරීම: රු. මිලියන 5,000; පෑලියගොඩ මත්ස්‍ය වෙළඳපොළ වැඩිදියුණු කිරීම: රු. මිලියන 1,000.`,
          `නෝර්ත් සී (North Sea) ධීවර දැල් කම්හල නවීකරණය: රු. මි. 500; පොළොන්තලාව ජලජීවී වගා මධ්‍යස්ථානය රු. මි. 300; කූඩු මත්ස්‍ය වගාව (Caged Aquaculture) රු. මි. 250; ධීවර අලෙවි ජාලය රු. මි. 200; ධීවර ව්‍යවසායක පොළී සහන ණය රු. මි. 1,000.`
        ],
        commitments: [
          `2045 වසරේදී කල් ඉකුත් වන ප්‍රාදේශීය වැවිලි සමාගම් (RPCs) බදු ගිවිසුම් සමාලෝචනය කිරීම සඳහා වතු හිමියන්ගේ හා සේවකයින්ගේ අයිතිවාසිකම් හා ඵලදායීතාව විශ්ලේෂණය කිරීමට නිලධාරී කමිටුවක් පත් කිරීම.`
        ],
        beneficiaries: [
          `කුඩා පරිමාණ තේ සහ රබර් වතු හිමියන් (රු. 4,000 ක පොහොර සහනාධාරය සහ නැවත වගා ආධාර මඟින්).`,
          `වතු කම්කරු ප්‍රජාව (දෛනික රු. 200 දිරි දීමනාව සහ රු. මි. 3,000 ක සනීපාරක්ෂක/විවේක පහසුකම් හරහා).`,
          `උතුරු-බටහිර (පේසාලේ), බස්නාහිර (පෑලියගොඩ) ධීවර ප්‍රජාව සහ ජලජීවී වගා ව්‍යවසායකයින්.`
        ],
        investments: [
          `සාම්ප්‍රදායික නොවන කලාපවල (උදා: ඌව/උතුරු-මැද) රබර් වගා ව්‍යාප්තිය, කූඩු මත්ස්‍ය වගාව (Caged Aquaculture) සහ රු. මිලියන 1,000 ක පොළී සහනාධාර ණය යෝජනා ක්‍රමය හරහා අපනයන-අභිමුඛ ධීවර ව්‍යවසාය ආයෝජන.`
        ],
        implications: `තේ හා රබර් අපනයන ආදායම ඉහළ නැංවීමට අඛණ්ඩ පොහොර යෙදවීම සහ නැවත වගාව අත්‍යවශ්‍ය වන අතර, පොළොන්තලාව ජලජීවී වගාව හා කූඩු මත්ස්‍ය වගාව සාගර මත්ස්‍ය සම්පත මත යැපීම අඩු කරමින් විදේශ විනිමය ඉපැයීමට නව මාවතක් විවර කරයි. කෙසේ වෙතත් RPC බදු ගිවිසුම් සමාලෝචනයේදී දිගුකාලීන ප්‍රාග්ධන ආයෝජන විශ්වාසය රැකෙන පරිදි ප්‍රතිපත්ති පැහැදිලි බව පවත්වා ගැනීම වැදගත්ය.`
      },
      {
        id: 'msme_industry',
        name: `6. සුළු හා මධ්‍ය පරිමාණ ව්‍යවසාය, කර්මාන්ත, වෙළඳාම සහ ආයෝජන`,
        enName: `MSMEs, Industry, Trade & Investment`,
        headlineStatLabel: `කර්මාන්තපුර + නිදහස් වෙළඳ ගිවිසුම් + EU ප්‍රදානය`,
        headlineStatValue: `රු. මිලියන 4,000 (කර්මාන්තපුර) + රු. මිලියන 3,430 (EU)`,
        allocations: [
          `කර්මාන්ත ජනපද සංවර්ධනය (වාලච්චේන, පුලියන්කුලම් ශක්‍යතා, ඉංගිරිය, දඹුල්ල, රයිගම–මිල්ලනිය, කටුනායක): රු. මිලියන 4,000.`,
          `Sri Lanka Expo 2027 (ජනවාරි) සහ ජාතික අපනයන සංවර්ධන සැලැස්ම (NEDP): රු. මිලියන 750.`,
          `කර්මාන්ත අමාත්‍යාංශය හා අනුබද්ධ ආයතන නාරාහේන්පිට එක් ස්ථානයකට ගෙන ඒමේ ගොඩනැගිල්ල: රු. මිලියන 1,860.`,
          `සුළු හා මධ්‍ය පරිමාණ පොළී සහනාධාර ණය: Re-MSME Plus රු. මි. 200; ග්‍රාමීය ව්‍යවසාය සංවර්ධන රු. මි. 200; කාන්තා මූලික ගෘහ ආර්ථික සවිබල ගැන්වීම රු. මි. 200.`,
          `ප්‍රාග්ධන වෙළඳපොළ ප්‍රවර්ධනය: රු. මි. 500; කුරුන්චන්තිව් ලුණු ලේවාය යළි ඇරඹීම (ප්‍රවේශ මාර්ග 2026 රු. මි. 236); ශ්‍රී ලංකා–යුරෝපා සංගම් තිරසර වෙළඳ ප්‍රදානය (2027–2030): රු. මි. 3,430.`
        ],
        commitments: [
          `නිදහස් වෙළඳ ගිවිසුම් ජාලය පුළුල් කිරීම: ඉන්දියාව සමඟ FTA පුළුල් කිරීම, චීනය සමඟ නව FTA, RCEP සඳහා අයදුම් කිරීම සහ UAE හා ඕමානය සමඟ CEPA ගිවිසුම්වලට එළඹීම.`,
          `අපනයන සඳහා ආනයන බදු සහන නිශ්කාෂණ ක්‍රමය (TIEP) නවීකරණය කිරීම, "වරායන් අතර වෙළඳ ගනුදෙනු" හඳුන්වා දීම සහ CESS බද්දේ 2 වන අදියරේදී HS කේත 800 ක බදු 25% කින් අඩු කිරීම (-රු. බිලියන 10).`,
          `මැණික් හා ස්වර්ණාභරණ පනත (1993 අංක 50) සංශෝධනය කර බලපත්‍ර ක්‍රමය විධිමත් කිරීම සහ ජාත්‍යන්තර මැණික් හා ස්වර්ණාභරණ වෙළඳ මධ්‍යස්ථානයක් ස්ථාපිත කිරීම (මොරටුව විශ්වවිද්‍යාල ශක්‍යතා අධ්‍යයනය).`
        ],
        beneficiaries: [
          `සුළු හා මධ්‍ය පරිමාණ කර්මාන්තකරුවන් (Re-MSME Plus, TIEP නවීකරණය සහ CESS අමුද්‍රව්‍ය බදු අඩු කිරීම හරහා).`,
          `කාන්තා මූලික පවුල් ව්‍යවසායකයින්, ග්‍රාමීය ව්‍යවසායකයින් සහ උතුරු පළාතේ රැකියා අපේක්ෂිතයන් (කුරුන්චන්තිව් ලුණු ලේවාය හා පුලියන්කුලම් කර්මාන්තපුරය).`,
          `මැණික් හා ස්වර්ණාභරණ අපනයනකරුවන් සහ විශ්වවිද්‍යාල-කර්මාන්ත පර්යේෂණ හවුල්කරුවන්.`
        ],
        investments: [
          `ඉංගිරිය, දඹුල්ල, රයිගම–මිල්ලනිය, කටුනායක හා වාලච්චේන කර්මාන්තපුරවල දේශීය හා විදේශීය නිෂ්පාදන ආයෝජන.`,
          `විදේශීය අංශය ශක්තිමත් කිරීම සඳහා අපනයන භාණ්ඩ විවිධාංගීකරණය හා ගෝලීය අගය දාම (Global Value Chains) සමඟ සම්බන්ධ වීම.`
        ],
        implications: `2025 පළමු මාස 9 තුළ ඩොලර් මිලියන 1,853 ක ජංගම ගිණුම් අතිරික්තයක් පැවතියද 2026 එම කාලයේදී ඩොලර් මිලියන 420 ක හිඟයක් වාර්තා වීමෙන් පෙනී යන්නේ විදේශීය අංශයේ ව්‍යුහාත්මක ශක්තිමත්භාවය තවමත් ප්‍රමාණවත් නොවන බවයි. CESS අඩු කිරීම සහ FTA ජාලය පුළුල් කිරීම අපනයන තරගකාරීත්වය වැඩි කරන අතර, කෙටි කාලීනව ආනයන ඉහළ යාම කළමනාකරණය කිරීමට වෙළඳ පරිමාවන් සමබරව නිරීක්ෂණය කිරීම වැදගත් වේ.`
      },
      {
        id: 'tourism',
        name: `7. සංචාරක ක්ෂේත්‍රය`,
        enName: `Tourism Sector`,
        headlineStatLabel: `හෝටල් පාසල් + අනුරාධපුර පූජා නගරය + Home-Stay ණය`,
        headlineStatValue: `රු. මිලියන 1,200+ සහ සංචාරක බද්ද අහෝසි කිරීම`,
        allocations: [
          `පොළොන්නරුව සහ පින්නවල හෝටල් පාසල් වැඩිදියුණු කිරීම: රු. මිලියන 500.`,
          `අනුරාධපුර පූජා නගර සංවර්ධනය: රු. මිලියන 500.`,
          `සීගිරිය දේශීය ගුවන් තොටුපළ පර්යන්තය ඇතුළු පහසුකම් වැඩිදියුණු කිරීම: රු. මිලියන 100 (සහ චීන වරාය ගුවන් තොටුපළ සඳහා AASL ආයෝජන).`,
          `නිවාස සංචාරක නවාතැන් (Home-Stay) සංවර්ධන පොළී සහනාධාර ණය යෝජනා ක්‍රමය: රු. මිලියන 100.`
        ],
        commitments: [
          `2027 අප්‍රේල් සිට සංචාරක සංවර්ධන බද්ද (Tourism Development Levy) සම්පූර්ණයෙන් අහෝසි කිරීම සහ ඒ වෙනුවට ගුවන් තොටුපළ පිටත්වීමේ බද්දෙන් (Embarkation Levy) ඩොලර් 2.50 ක් සංචාරක සංවර්ධන අරමුදලට මාරු කිරීම (ශුද්ධ ආදායම් බලපෑම -රු. මි. 40).`,
          `සීගිරිය හා ත්‍රිකුණාමලය (චීන වරාය) කේන්ද්‍ර කරගත් දේශීය ගුවන් ගමන් සංචාරක ප්‍රවර්ධනය සහ කටුනායක දේශීය ගුවන් පර්යන්තය (රු. මි. 800) ඉදිකිරීම.`
        ],
        beneficiaries: [
          `සංචාරක හෝටල් කර්මාන්තකරුවන් (බදු අනුකූලතා බර හා TDL අහෝසි වීමෙන්).`,
          `Home-Stay සංචාරක ව්‍යවසායකයින් සහ ග්‍රාමීය සංචාරක සේවා සපයන්නන්.`,
          `පොළොන්නරුව හා පින්නවල කලාපවල ආගන්තුක සත්කාර වෘත්තීය පුහුණු සිසුන්.`
        ],
        investments: [
          `ගෝලීය ඇගයීම් (GlobeTrotter #1 Solo Destination, WEF Top 10, Conde' Nast Best Family Destination) පදනම් කරගෙන දේශීය ගුවන් සේවා සම්බන්ධතා (Sigiriya–BIA–China Bay) සහ කලාපීය Eco/Cultural Home-Stay ආයෝජන.`
        ],
        implications: `සංචාරක සංවර්ධන බද්ද ඉවත් කර ගුවන් ගමන් බද්දෙන් ඩොලර් 2.50 ක් අරමුදලට යොමු කිරීම කර්මාන්තයේ පරිපාලන බර ලිහිල් කරන අතරම ප්‍රවර්ධන අරමුදල සුරක්ෂිත කරයි. දේශීය ගුවන් තොටුපළ ජාලය වැඩිදියුණු කිරීම ඉහළ වියදම් හැකියාවක් ඇති (High-yield) සංචාරකයන් අගනුවරින් පිටත සංස්කෘතික ත්‍රිකෝණයට හා නැගෙනහිර වෙරළට ආකර්ෂණය කරගැනීමට ඉවහල් වේ.`
      },
      {
        id: 'health_edu_rd',
        name: `8. සෞඛ්‍ය, අධ්‍යාපන සහ පර්යේෂණ හා සංවර්ධන`,
        enName: `Health, Education & Research and Development`,
        headlineStatLabel: `R&D ආයෝජනය + සෞඛ්‍ය දීමනා/උපකරණ + ඩිජිටල් පාසල්/TVET`,
        headlineStatValue: `රු. මිලියන 31,400 (R&D) + රු. මිලියන 26,805+ (සෞඛ්‍ය නව)`,
        allocations: [
          `සෞඛ්‍ය (Health): රෝහල් වෛද්‍ය උපකරණ (MRI, CT, Cath Lab) නව රු. මි. 5,000 (+ මූලික රු. මි. 15,500); නව ගිලන් රථ රු. මි. 3,000 (+ ADB 25, ජපන් 20, ඉන්දීය 1990 සුවසැරිය 100 — රු. මි. 1,725); සෞඛ්‍ය ක්ෂේත්‍ර දීමනා රු. මි. 16,200.`,
          `සෞඛ්‍ය විශේෂ ව්‍යාපෘති: ද්විතීයික/තෘතීයික රෝහල් ව්‍යාපෘති (බදුල්ල, මඩකලපුව, මාතලේ, නාවලපිටිය, පුත්තලම) රු. මි. 1,245; රෝහල් ශක්‍යතා (මාතර–කොටවිල ආදිය) රු. මි. 510; තඹුත්තේගම රෝහල රු. මි. 300; රොබෝ සැත්කම් (Robotic Surgery) රු. මි. 250; කොළඹ අක්මා ඇතුළු අවයව බද්ධ මධ්‍යස්ථානය (මුළු රු. මි. 3,155න් 2027ට රු. මි. 50); Wolbachia ඩෙංගු මර්දනය රු. මි. 400; පාසල් දරුවන්ට නොමිලේ ඇස් කණ්ණාඩි රු. මි. 100.`,
          `අධ්‍යාපන හා වෘත්තීය පුහුණු (Education & TVET): පළාත් සභා පාසල් ඩිජිටල් පරිවර්තනය රු. මි. 3,000; අභ්‍යාසලාභී ගුරු දීමනාව රු. 20,000 දක්වා (රු. මි. 1,800); විශ්වවිද්‍යාල ආචාර්ය/බාහිර කථිකාචාර්ය දීමනා රු. මි. 2,000; පිරිවෙන් සිසු රු. මි. 600; දහම් පාසල් ගුරු රු. මි. 600; දිස්ත්‍රික් 25 කාර්මික විද්‍යාල 25 නවීකරණය රු. මි. 1,500 (මුළු රු. මි. 6,000න්); UNIVOTEC රත්මලාන රු. මි. 800; ජර්මානු කාර්මික/මෝටර් රථ ආයතන රු. මි. 200.`,
          `පර්යේෂණ හා සංවර්ධන (R&D): රාජ්‍ය R&D ආයෝජන රු. මිලියන 23,800 + විද්‍යා හා තාක්ෂණ අමාත්‍යාංශය යටතේ සම්බන්ධීකරණ හා මෙහෙයුම් රු. මිලියන 7,600 (මුළු රු. මිලියන 31,400).`
        ],
        commitments: [
          `NIA, SLIC, NSF, NRC, NASTEC සහ CARP යන ආයතන ජාතික පර්යේෂණ හා සංවර්ධන කවුන්සිලය (National Council for R&D) යටතට ඒකාබද්ධ කර ජාතික R&D පනත් කෙටුම්පත 2027 මුල් භාගයේ පාර්ලිමේන්තුවට ඉදිරිපත් කිරීම.`,
          `වසර 20–25 ඉක්මවූ පැරණි ගිලන් රථ 400 වෙනුවට නව ගිලන් රථ පද්ධතියට එක් කිරීම.`
        ],
        beneficiaries: [
          `රජයේ රෝහල් රෝගීන්, පාසල් සිසුන් (ඩිජිටල් පාසල් හා ඇස් කණ්ණාඩි), වෛද්‍ය/හෙද/සෞඛ්‍ය කාර්ය මණ්ඩලය.`,
          `අභ්‍යාසලාභී ගුරුවරුන්, විශ්වවිද්‍යාල ආචාර්යවරුන්, පිරිවෙන් සිසුන්, දහම් පාසල් ගුරුවරුන් සහ කාර්මික විද්‍යාල තරුණ ප්‍රජාව.`
        ],
        investments: [
          `කර්මාන්ත හා විශ්වවිද්‍යාල සම්බන්ධ කරන දැනුම් හා අත්දැකීම් මධ්‍යස්ථානය (Knowledge & Experience Centre) හරහා නව නිපැයුම් වාණිජකරණය (Commercialization), වෛද්‍ය රොබෝ තාක්ෂණ හා ඩිජිටල් අධ්‍යාපන පද්ධති සැපයුම් අවස්ථා.`
        ],
        implications: `විසිරී පැවති පර්යේෂණ ආයතන එක් ජාතික R&D කවුන්සිලයක් යටතට ගෙන ඒම සහ රු. බිලියන 23.8 ක ආයෝජනයක් වෙන් කිරීම, ආර්ථිකය ශ්‍රම-මූලික සිට දැනුම-මූලික නිෂ්පාදන ආර්ථිකයක් කරා ගෙන යාමේ ප්‍රධාන පදනමයි. රෝහල් දීමනා හා විශ්වවිද්‍යාල ආචාර්ය දීමනා වැඩි කිරීම වෘත්තිකයන් රට හැර යාම (Brain Drain) පාලනය කිරීමට උපකාරී වේ.`
      },
      {
        id: 'social_housing_urban',
        name: `9. සමාජ ආරක්ෂණ, නිවාස සහ නාගරික සංවර්ධන`,
        enName: `Social Protection, Housing & Urban Development`,
        headlineStatLabel: `අස්වැසුම + ප්‍රජා ශක්ති + නිවාස හා ජල සම්පාදන`,
        headlineStatValue: `රු. බිලියන 230 (අස්වැසුම) + රු. මිලියන 25,000 (ප්‍රජා ශක්ති)`,
        allocations: [
          `සමාජ ආරක්ෂණ දීමනා (අස්වැසුම ඇතුළුව): රු. බිලියන 230; වකුගඩු රෝගී හා ආබාධිත මාසික දීමනාව රු. 10,000 → රු. 12,500 (+රු. 2,500; රු. මි. 7,100).`,
          `ප්‍රජා ශක්ති (Praja Shakthi) ඒකාබද්ධ ග්‍රාමීය සංවර්ධන වැඩසටහන: රු. මි. 25,000; සුදුසුකම් ලත් පවුල් සවිබල ගැන්වීම (ADB/WB): රු. මි. 4,500.`,
          `ආබාධිත හා වැඩිහිටි රැකවරණය: Clean Sri Lanka රජයේ ආයතන භෞතික ප්‍රවේශ්‍යතා රු. මි. 1,000; ළමා නිවාස වැඩිදියුණු කිරීම රු. මි. 500; ආබාධිත දරුවන්ගේ ප්‍රවාහන රු. මි. 200; වෛද්‍ය/තාක්ෂණික උපකරණ රු. මි. 150; NGO සත්කාර නිවාස රු. මි. 100; පන්නල වැඩිහිටි ගම්මානය රු. මි. 100; දරුවන්ගේ පෞරුෂ/විකල්ප රැකවරණ රු. මි. 284.`,
          `නිවාස (Housing — රු. මිලියන 13,000): අර්ධ වශයෙන් නිමකළ නිවාස සම්පූර්ණ කිරීම රු. මි. 5,000; උතුරු-නැගෙනහිර අවතැන් පවුල් නිවාස රු. මි. 4,000; අඩු ආදායම් නිවාස රු. මි. 2,000; ප්‍රතිසංස්කරණ වැඩසටහනට ඇතුළත් නොවූ ආපදා හානි නිවාස රු. මි. 1,000; විදේශගත ශ්‍රමික සහන නිවාස ණය රු. මි. 1,000.`,
          `නාගරික හා ජල සම්පාදන: නගර සංවර්ධනය රු. මි. 5,000; ඝන අපද්‍රව්‍ය කළමනාකරණය (පිවිතුරු පුරවර) රු. මි. 5,000; ජල සම්පාදන ව්‍යාපෘති (මහා කිලිනොච්චි රු. මි. 1,800, කුණ්ඩසාලේ–හාරගම රු. මි. 1,800, ඇහැළියගොඩ රු. මි. 1,000, යාපනය හා වන්නි රු. මි. 1,000); ගංවතුර පාලන උපකරණ රු. මි. 625; තරුණ හා ක්‍රීඩා සංවර්ධනය රු. මි. 8,500 (අනුරාධපුර ක්‍රීඩා සංකීර්ණය රු. මි. 950 ඇතුළුව).`
        ],
        commitments: [
          `ශ්‍රේෂ්ඨාධිකරණ නියෝගය ක්‍රියාත්මක කරමින් රජයේ ආයතන තුළ වැඩිහිටි හා ආබාධිත පුද්ගලයින් සඳහා භෞතික ප්‍රවේශ්‍යතාව තහවුරු කිරීම සහ සෑම අමාත්‍යාංශයකම Disability Inclusion Focal Point ස්ථාපිත කිරීම.`,
          `ඩෙල්ෆ්ට්, නයිනතිව් සහ අනලතිව් දූපත් ඒකාබද්ධ ආදර්ශ දූපත් ලෙස සංවර්ධනය කිරීමේ 'Clean Island' ව්‍යාපෘතිය.`
        ],
        beneficiaries: [
          `අස්වැසුම ලබන දිළිඳු හා අන්ත දිළිඳු කුටුම්භ, වකුගඩු රෝගීන් සහ ආබාධිත පුද්ගලයින්.`,
          `උතුරු-නැගෙනහිර අවතැන් වූ පවුල්, නිවාස අහිමි අඩු ආදායම් පවුල් සහ විදේශගත ශ්‍රී ලාංකික ශ්‍රමිකයන්.`,
          `කිලිනොච්චිය, යාපනය, වන්නි, කුණ්ඩසාලේ සහ ඇහැළියගොඩ පානීය ජල පාරිභෝගිකයන්.`
        ],
        investments: [
          `පළාත් පාලන ආයතන 100 ක 'පිවිතුරු පුරවර' ඝන අපද්‍රව්‍ය කළමනාකරණ ව්‍යාපෘති, නාගරික ජල සැපයුම් ඉදිකිරීම් සහ අඩු ආදායම් නිවාස ඉදිකිරීම් කොන්ත්‍රාත් අවස්ථා.`
        ],
        implications: `ආර්ථික ස්ථායීකරණයේ බර වැඩිපුරම දැරූ අඩු ආදායම් කණ්ඩායම් වෙනුවෙන් රු. බිලියන 230 ක සමාජ ආරක්ෂණ ජාලයක් පවත්වා ගැනීම සමාජ ස්ථාවරත්වය ආරක්ෂා කරයි. ඒ අතරම, ප්‍රජා ශක්ති (රු. බිලියන 25) සහ ADB/WB පවුල් සවිබල ගැන්වීමේ වැඩසටහන් (රු. බිලියන 4.5) මඟින් ප්‍රතිලාභීන් අඛණ්ඩ සහනාධාර මත යැපීමෙන් මුදවා ආදායම් උත්පාදනයට යොමු කිරීමේ ප්‍රතිපත්තිමය උත්සාහය පෙන්නුම් කරයි.`
      }
    ];

    const ANNEX2_PROPOSALS = [
      { id: 1, cat: `අධ්‍යාපන (Education)`, title: `පළාත් සභා පාසල්වල ඩිජිටල් පරිවර්තන ව්‍යාපෘතිය ක්‍රියාත්මක කිරීම (Digital Transformation Project in Provincial Council Schools)`, rec: 0, cap: 3000 },
      { id: 2, cat: `අධ්‍යාපන (Education)`, title: `පොළොන්නරුව සහ පින්නවල හෝටල් පාසල් වැඩිදියුණු කිරීම (Improvement of Hotel Schools in Polonnaruwa and Pinnawala)`, rec: 0, cap: 500 },
      { id: 3, cat: `අධ්‍යාපන (Education)`, title: `පාසල් සිසුන් සඳහා ඇස් කණ්ණාඩි ලබාදීම (Providing Spectacles to School Students)`, rec: 0, cap: 100 },
      { id: 4, cat: `අධ්‍යාපන (Education)`, title: `අභ්‍යාසලාභී ගුරුවරුන්ගේ මාසික දීමනාව රු. 20,000 දක්වා ඉහළ නැංවීම (Increasing Trainee Teachers Allowance)`, rec: 1800, cap: 0 },
      { id: 5, cat: `අධ්‍යාපන (Education)`, title: `විශ්වවිද්‍යාල ආචාර්යවරුන්ගේ අධ්‍යයන දීමනාව සහ බාහිර කථිකාචාර්ය ගෙවීම් ඉහළ නැංවීම`, rec: 2000, cap: 0 },
      { id: 6, cat: `අධ්‍යාපන (Education)`, title: `පිරිවෙන් සිසුන්ගේ දීමනාව ඉහළ නැංවීම (Increasing allowance of Piriven Student)`, rec: 600, cap: 0 },
      { id: 7, cat: `අධ්‍යාපන (Education)`, title: `දහම් පාසල් ගුරුවරුන්ගේ දීමනාව ඉහළ නැංවීම (Increasing allowance of Dhamma School Teachers)`, rec: 600, cap: 0 },

      { id: 8, cat: `සෞඛ්‍ය (Health)`, title: `රෝහල් සඳහා වෛද්‍ය උපකරණ මිලදී ගැනීම (Purchasing Medical Equipment for Hospitals)`, rec: 0, cap: 5000 },
      { id: 9, cat: `සෞඛ්‍ය (Health)`, title: `රෝහල් සඳහා ගිලන් රථ මිලදී ගැනීම (Purchasing Ambulances for Hospitals)`, rec: 0, cap: 3000 },
      { id: 10, cat: `සෞඛ්‍ය (Health)`, title: `තඹුත්තේගම පළාත් රෝහල වැඩිදියුණු කිරීම (Improvement of Provincial Hospital, Thambuttegama)`, rec: 0, cap: 300 },
      { id: 11, cat: `සෞඛ්‍ය (Health)`, title: `ශල්‍යකර්ම සඳහා රොබෝ තාක්ෂණය යෙදවීම (Deployment of Robotic Technology for Surgeries)`, rec: 0, cap: 250 },
      { id: 12, cat: `සෞඛ්‍ය (Health)`, title: `සෞඛ්‍ය ක්ෂේත්‍රයේ යෝජිත දීමනා ඉහළ නැංවීම (Increasing proposed allowances in Health Sector)`, rec: 16200, cap: 0 },

      { id: 13, cat: `ප්‍රවාහන (Transport)`, title: `කොළඹ උපනගර දුම්රිය මාර්ග විදුලි කරණය (Colombo Suburban Rail Electrification)`, rec: 0, cap: 80000 },
      { id: 14, cat: `ප්‍රවාහන (Transport)`, title: `මධ්‍යම අධිවේගී මාර්ගයේ කුරුණෑගල – ගලේවෙල කොටස (Kurunegala – Galewela Section)`, rec: 0, cap: 30000 },
      { id: 15, cat: `ප්‍රවාහන (Transport)`, title: `රුවන්පුර අධිවේගී මාර්ගය (Ruwanpura Expressway)`, rec: 0, cap: 27000 },
      { id: 16, cat: `ප්‍රවාහන (Transport)`, title: `මධ්‍යම අධිවේගී මාර්ගයේ සම්බන්ධක මාර්ග (Link Roads to Central Expressway)`, rec: 0, cap: 8500 },
      { id: 17, cat: `ප්‍රවාහන (Transport)`, title: `ග්‍රාමීය හා කඳුකර ප්‍රදේශ සඳහා කුඩා බස් රථ 250 ක් මිලදී ගැනීම (250 Mini Buses)`, rec: 0, cap: 5000 },
      { id: 18, cat: `ප්‍රවාහන (Transport)`, title: `මෝටර් රථ ප්‍රවාහන දෙපාර්තමේන්තු ප්‍රධාන කාර්යාලය වේරහැරට ගෙන යාම`, rec: 0, cap: 600 },
      { id: 19, cat: `ප්‍රවාහන (Transport)`, title: `වයඹ පළාත් සභාව සඳහා ප්‍රාග්ධන ප්‍රදාන (Capital Grants to North-Western Provincial Council)`, rec: 0, cap: 575 },
      { id: 20, cat: `ප්‍රවාහන (Transport)`, title: `කටුනායක ගුවන් තොටුපළ ප්‍රවේශ මාර්ග ජාලය වැඩිදියුණු කිරීම හා මගී පහසුකම් ශක්‍යතා අධ්‍යයනය`, rec: 0, cap: 200 },
      { id: 21, cat: `ප්‍රවාහන (Transport)`, title: `සීගිරිය දේශීය ගුවන් තොටුපළ සංවර්ධනය (Development of Sigiriya Domestic Airport)`, rec: 0, cap: 100 },

      { id: 22, cat: `වඩා හොඳ ජීවන තත්ත්වයක් (Better Quality of Life)`, title: `දිස්ත්‍රික් සංවර්ධන වැඩසටහන (District Development Programme)`, rec: 0, cap: 47750 },
      { id: 23, cat: `වඩා හොඳ ජීවන තත්ත්වයක් (Better Quality of Life)`, title: `නගර සංවර්ධනය (City Development)`, rec: 0, cap: 5000 },
      { id: 24, cat: `වඩා හොඳ ජීවන තත්ත්වයක් (Better Quality of Life)`, title: `ඝන අපද්‍රව්‍ය කළමනාකරණය — පිවිතුරු පුරවර (Solid Waste Management)`, rec: 0, cap: 5000 },
      { id: 25, cat: `වඩා හොඳ ජීවන තත්ත්වයක් (Better Quality of Life)`, title: `මහා කිලිනොච්චි ජල සම්පාදන යෝජනා ක්‍රමය (Greater Kilinochchi Water Supply Scheme)`, rec: 0, cap: 1800 },
      { id: 26, cat: `වඩා හොඳ ජීවන තත්ත්වයක් (Better Quality of Life)`, title: `කුණ්ඩසාලේ–හාරගම ජල සම්පාදන යෝජනා ක්‍රමය (Kundasale-Haragama Water Supply Scheme)`, rec: 0, cap: 1800 },
      { id: 27, cat: `වඩා හොඳ ජීවන තත්ත්වයක් (Better Quality of Life)`, title: `ඇහැළියගොඩ ජල සම්පාදන ව්‍යාපෘතිය (Eheliyagoda Water Supply Project)`, rec: 0, cap: 1000 },
      { id: 28, cat: `වඩා හොඳ ජීවන තත්ත්වයක් (Better Quality of Life)`, title: `යාපනය සහ වන්නි දිස්ත්‍රික් ජල සම්පාදන ව්‍යාපෘතිය (Jaffna and Vanni District Water Supply)`, rec: 0, cap: 1000 },
      { id: 29, cat: `වඩා හොඳ ජීවන තත්ත්වයක් (Better Quality of Life)`, title: `අනුරාධපුර ක්‍රීඩා සංකීර්ණය සංවර්ධනය (Development of Anuradhapura Sports Complex)`, rec: 0, cap: 950 },
      { id: 30, cat: `වඩා හොඳ ජීවන තත්ත්වයක් (Better Quality of Life)`, title: `ගංවතුර පාලන උපකරණ මිලදී ගැනීම (Purchasing of Equipment for Flood Control)`, rec: 0, cap: 625 },
      { id: 31, cat: `වඩා හොඳ ජීවන තත්ත්වයක් (Better Quality of Life)`, title: `අනුරාධපුර පූජා නගරය සංවර්ධනය (Development of Anuradhapura Sacred City)`, rec: 0, cap: 500 },

      { id: 32, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `ධීවර නැංගුරම්පොළවල් ඉදිකිරීම සහ පේසාලේ ධීවර වරාය වැඩිදියුණු කිරීම`, rec: 0, cap: 5000 },
      { id: 33, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `එල්නිනෝ අවදානම් අවම කිරීම සහ හදිසි ප්‍රතිචාර (El Niño Risk Mitigation)`, rec: 0, cap: 5000 },
      { id: 34, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `මුන්දෙනි ආරු ජලාශය ඉදිකිරීම (Construction of Mundeni Aru Reservoir)`, rec: 0, cap: 1000 },
      { id: 35, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `පෑලියගොඩ මත්ස්‍ය වෙළඳපොළ වැඩිදියුණු කිරීම (Improvement of Peliyagoda Fish Market)`, rec: 0, cap: 1000 },
      { id: 36, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `නෝර්ත් සී ධීවර දැල් කම්හල නවීකරණය (Renovation of North Sea Fishing Net Factory)`, rec: 0, cap: 500 },
      { id: 37, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `එළු පාලනය සඳහා විභවයක් ඇති දිස්ත්‍රික්කවල ගොවිපළ පුළුල් කිරීම (Goat Farming)`, rec: 0, cap: 300 },
      { id: 38, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `පොළොන්තලාව ජලජීවී වගා මධ්‍යස්ථානය ඉදිකිරීම (Polonthalawa Aquaculture Centre)`, rec: 0, cap: 300 },
      { id: 39, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `කූඩු ජලජීවී වගාව (Caged aquaculture)`, rec: 0, cap: 250 },
      { id: 40, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `වාරිමාර්ග ක්ෂේත්‍රයේ ශක්‍යතා අධ්‍යයන කඩිනම් කිරීම (Irrigation Feasibility Studies)`, rec: 0, cap: 200 },
      { id: 41, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `ධීවර නිෂ්පාදන අලෙවි ජාලය නවීකරණය (Modernization of Fisheries Marketing Network)`, rec: 0, cap: 200 },
      { id: 42, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `තේ වගාව සඳහා පොහොර සහනාධාරය (Fertilizer for Tea Cultivation)`, rec: 0, cap: 5000 },
      { id: 43, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `රබර් වගාව සඳහා පොහොර සහනාධාරය (Fertilizer for Rubber Cultivation)`, rec: 0, cap: 1000 },
      { id: 44, cat: `කෘෂිකර්ම හා ධීවර (Agriculture)`, title: `ධීවර කර්මාන්ත ආශ්‍රිත ව්‍යවසායකයින් සඳහා පොළී සහනාධාර ණය යෝජනා ක්‍රමය`, rec: 1000, cap: 0 },

      { id: 45, cat: `නිවාස (Housing)`, title: `පෙර නිවාස වැඩසටහන් යටතේ අර්ධ වශයෙන් ඉදිකළ නිවාස සම්පූර්ණ කිරීම`, rec: 0, cap: 5000 },
      { id: 46, cat: `නිවාස (Housing)`, title: `උතුර හා නැගෙනහිර අවතැන් වූ පුද්ගලයින් සඳහා නිවාස ඉදිකිරීම`, rec: 0, cap: 4000 },
      { id: 47, cat: `නිවාස (Housing)`, title: `අඩු ආදායම් පවුල් සඳහා වන නිවාස ව්‍යාපෘතිය කඩිනම් කිරීම`, rec: 0, cap: 2000 },
      { id: 48, cat: `නිවාස (Housing)`, title: `ප්‍රතිසංස්කරණ වැඩසටහනට ඇතුළත් නොවූ ආපදා හානි නිවාස ඉදිකිරීම`, rec: 0, cap: 1000 },
      { id: 49, cat: `නිවාස (Housing)`, title: `විදේශ සේවා නියුක්තිකයන් සඳහා සහන නිවාස ණය යෝජනා ක්‍රමය`, rec: 1000, cap: 0 },

      { id: 50, cat: `සාමකාමී හා සාධාරණ සමාජයක් (Peaceful & Fair Society)`, title: `ආබාධිත හා වැඩිහිටි පුද්ගලයින් සඳහා ප්‍රවේශ්‍යතාව (Accessibility — Clean Sri Lanka)`, rec: 0, cap: 1000 },
      { id: 51, cat: `සාමකාමී හා සාධාරණ සමාජයක් (Peaceful & Fair Society)`, title: `තදබදය අධික රජයේ ළමා නිවාස වැඩිදියුණු කිරීම`, rec: 0, cap: 500 },
      { id: 52, cat: `සාමකාමී හා සාධාරණ සමාජයක් (Peaceful & Fair Society)`, title: `ගාල්ල බන්ධනාගාරය වෙනත් ස්ථානයක ස්ථාපිත කිරීම (Relocation of Galle Prison)`, rec: 0, cap: 500 },
      { id: 53, cat: `සාමකාමී හා සාධාරණ සමාජයක් (Peaceful & Fair Society)`, title: `මිල්ලෑව නව බන්ධනාගාරය සහ මූලස්ථාන ගොඩනැගිල්ල`, rec: 0, cap: 300 },
      { id: 54, cat: `සාමකාමී හා සාධාරණ සමාජයක් (Peaceful & Fair Society)`, title: `පොලිස් මූලස්ථානය ඉදිකිරීමට අදාළ මූලික කටයුතු`, rec: 0, cap: 200 },
      { id: 55, cat: `සාමකාමී හා සාධාරණ සමාජයක් (Peaceful & Fair Society)`, title: `රාජ්‍ය නොවන පුණ්‍යායතන විසින් පවත්වාගෙන යන ආබාධිත/ළමා සත්කාර නිවාස ප්‍රාග්ධන ප්‍රදාන`, rec: 0, cap: 100 },
      { id: 56, cat: `සාමකාමී හා සාධාරණ සමාජයක් (Peaceful & Fair Society)`, title: `ත්‍රිවිධ හමුදා, පොලිස් සහ බන්ධනාගාර නිලධාරීන්ගේ දීමනා ඉහළ නැංවීම`, rec: 34800, cap: 0 },
      { id: 57, cat: `සාමකාමී හා සාධාරණ සමාජයක් (Peaceful & Fair Society)`, title: `ආබාධිත සහ වකුගඩු රෝගීන්ගේ දීමනාව ඉහළ නැංවීම`, rec: 7100, cap: 0 },
      { id: 58, cat: `සාමකාමී හා සාධාරණ සමාජයක් (Peaceful & Fair Society)`, title: `විනිසුරුවරුන් සහ අධිකරණ කාර්ය මණ්ඩල දීමනා ඉහළ නැංවීම`, rec: 1500, cap: 0 },

      { id: 59, cat: `රාජ්‍ය සේවය (Public Service)`, title: `ඩිජිටල් ආර්ථික පරිවර්තනය (Digital Economic Transformation)`, rec: 0, cap: 10000 },
      { id: 60, cat: `රාජ්‍ය සේවය (Public Service)`, title: `රාජ්‍ය සේවාවන් ඩිජිටල් නවීකරණය (Digital Modernization of Public Services)`, rec: 0, cap: 2200 },
      { id: 61, cat: `රාජ්‍ය සේවය (Public Service)`, title: `ශ්‍රී ලංකා රේගු නිරීක්ෂණ උපකරණ (Sri Lanka Customs Surveillance Equipment)`, rec: 0, cap: 1000 },
      { id: 62, cat: `රාජ්‍ය සේවය (Public Service)`, title: `මාධ්‍යවේදීන් සඳහා අධ්‍යයන හා තාක්ෂණික සහාය`, rec: 0, cap: 100 },
      { id: 63, cat: `රාජ්‍ය සේවය (Public Service)`, title: `නිල වාහන වෙනුවට ප්‍රවාහන දීමනාවක් ලබාදීම (Transport allowance in lieu of vehicles)`, rec: 7000, cap: 0 },
      { id: 64, cat: `රාජ්‍ය සේවය (Public Service)`, title: `ග්‍රාම නිලධාරීන් සහ ක්ෂේත්‍ර නිලධාරීන්ගේ දීමනා ඉහළ නැංවීම`, rec: 3000, cap: 0 },
      { id: 65, cat: `රාජ්‍ය සේවය (Public Service)`, title: `2020–2024 විශ්‍රාමිකයන් සඳහා අන්තර්කාලීන දීමනාව (Interim allowance)`, rec: 4000, cap: 0 },
      { id: 66, cat: `රාජ්‍ය සේවය (Public Service)`, title: `රාජ්‍ය ව්‍යවසාය අධ්‍යක්ෂ මණ්ඩල සාමාජිකයින් / කොමිෂන් සභා සාමාජික වැටුප් හා දීමනා සංශෝධනය`, rec: 300, cap: 0 },

      { id: 67, cat: `ආර්ථික සේවා (Economic Services)`, title: `යාන්ත්‍රික වී වේළීමේ පහසුකම් සැලසීම (Facilitating Mechanical Paddy Drying)`, rec: 0, cap: 300 },
      { id: 68, cat: `ආර්ථික සේවා (Economic Services)`, title: `ප්‍රාග්ධන වෙළඳපොළ ප්‍රවර්ධන වැඩසටහන් (Capital Market Promotion Programmes)`, rec: 0, cap: 500 },
      { id: 69, cat: `ආර්ථික සේවා (Economic Services)`, title: `සූර්ය බලශක්තිය ගබඩා කළ හැකි බැටරි සඳහා සහනාධාර (Subsidies for Solar Batteries)`, rec: 3500, cap: 0 },
      { id: 70, cat: `ආර්ථික සේවා (Economic Services)`, title: `කාන්තා මූලික පවුල් සවිබල ගැන්වීමේ පොළී සහනාධාර ණය යෝජනා ක්‍රමය`, rec: 200, cap: 0 },
      { id: 71, cat: `ආර්ථික සේවා (Economic Services)`, title: `Home-Stay සංවර්ධන පොළී සහනාධාර ණය යෝජනා ක්‍රමය`, rec: 100, cap: 0 },
      { id: 72, cat: `ආර්ථික සේවා (Economic Services)`, title: `Re-MSME Plus පොළී සහනාධාර ණය යෝජනා ක්‍රමය`, rec: 200, cap: 0 },
      { id: 73, cat: `ආර්ථික සේවා (Economic Services)`, title: `ග්‍රාමීය ව්‍යවසාය සංවර්ධන පොළී සහනාධාර ණය යෝජනා ක්‍රමය`, rec: 200, cap: 0 }
    ];

    function getToken(name) {
      return getComputedStyle(document.documentElement).getPropertyValue(name).trim();
    }

    function formatNum(n) {
      return n.toLocaleString('en-US');
    }

    function setActiveNav(el) {
      const links = document.querySelectorAll('.nav-link-btn');
      links.forEach(function(item) { item.classList.remove('active'); });
      if (el) el.classList.add('active');
    }

    function setScenario(scen) {
      APP_STATE.scenario = scen;
      const btnSupp = document.getElementById('btn-scen-supp');
      const btnBase = document.getElementById('btn-scen-base');
      const noteEl = document.getElementById('scenario-note');
      if (btnSupp && btnBase) {
        btnSupp.classList.toggle('active', scen === 'supp');
        btnBase.classList.toggle('active', scen === 'base');
      }
      if (noteEl) {
        noteEl.textContent = scen === 'supp'
          ? `දිට්වා සුළි කුණාටු හානි පුනරුත්ථාපනය සඳහා 2027 දී වෙන් කළ රු. බිලියන 260 ක පරිපූරක ඇස්තමේන්තුව (ලබාගත හැකි මුදල් සංචිත / Cash Buffer මඟින් මූල්‍යනය කෙරේ) ඇතුළත් සම්පූර්ණ අගයන් පෙන්වයි.`
          : `දිට්වා පරිපූරක ඇස්තමේන්තුව (රු. බිලියන 260) නොමැතිව 2027 මූලික අයවැය ඇස්තමේන්තු (Base Budget Estimates) පමණක් පෙන්වයි.`;
      }
      renderKpiCards();
    }

    function setUnit(unit) {
      APP_STATE.unit = unit;
      const btnBn = document.getElementById('btn-unit-bn');
      const btnGdp = document.getElementById('btn-unit-gdp');
      if (btnBn && btnGdp) {
        btnBn.classList.toggle('active', unit === 'bn');
        btnGdp.classList.toggle('active', unit === 'gdp');
      }
      renderKpiCards();
    }

    function renderKpiCards() {
      const container = document.getElementById('kpi-cards-container');
      if (!container) return;

      const isSupp = APP_STATE.scenario === 'supp';
      const isBn = APP_STATE.unit === 'bn';

      container.innerHTML = FISCAL_CARDS_DATA.map(function(c) {
        const primaryVal = isBn
          ? (isSupp ? c.valBnSupp : c.valBnBase)
          : (isSupp ? c.valGdpSupp : c.valGdpBase);
        const secondaryBadge = isBn
          ? (isSupp ? c.valGdpSupp : c.valGdpBase)
          : (isSupp ? c.valBnSupp : c.valBnBase);
        const compText = isSupp ? c.compSupp : c.compBase;

        return `
          <article class="figure-card">
            <div class="figure-label">
              <span>${c.label}</span>
              <span class="badge-brass">${secondaryBadge}</span>
            </div>
            <div class="figure-value">${primaryVal}</div>
            <div class="figure-sub ${c.deltaClass}">${compText}</div>
            <div class="figure-note">${c.note}</div>
          </article>
        `;
      }).join('');
    }

    function selectSector(sectorId) {
      APP_STATE.activeSector = sectorId;
      renderSectorBar();
      renderSectors();
    }

    function renderSectorBar() {
      const bar = document.getElementById('sector-filter-bar');
      if (!bar) return;

      let html = `<button type="button" class="sector-tab ${APP_STATE.activeSector === 'all' ? 'active' : ''}" onclick="selectSector('all')">සියලු ක්ෂේත්‍ර 9 (All 9 Sectors)</button>`;
      SECTORS_DATA.forEach(function(s) {
        const activeClass = APP_STATE.activeSector === s.id ? 'active' : '';
        html += `<button type="button" class="sector-tab ${activeClass}" onclick="selectSector('${s.id}')">${s.name}</button>`;
      });
      bar.innerHTML = html;
    }

    function renderSectors() {
      const container = document.getElementById('sectors-container');
      if (!container) return;

      const list = APP_STATE.activeSector === 'all'
        ? SECTORS_DATA
        : SECTORS_DATA.filter(function(s) { return s.id === APP_STATE.activeSector; });

      container.innerHTML = list.map(function(s) {
        return `
          <article class="sector-dossier" id="sector-${s.id}">
            <div class="sector-header">
              <div class="sector-title-block">
                <span class="badge-brass">${s.enName}</span>
                <h3>${s.name}</h3>
              </div>
              <div class="sector-headline-stat">
                <span class="stat-label">${s.headlineStatLabel}</span>
                <span class="stat-val">${s.headlineStatValue}</span>
              </div>
            </div>

            <div class="sector-body-grid">
              <div class="sector-block">
                <div class="sector-block-title">
                  <span>මූල්‍ය ප්‍රතිපාදන (Budget Allocations)</span>
                  <span class="badge-official">නිල රාජ්‍ය ප්‍රතිඥාව</span>
                </div>
                <ul>
                  ${s.allocations.map(function(a) { return `<li>${a}</li>`; }).join('')}
                </ul>
              </div>

              <div class="sector-block">
                <div class="sector-block-title">
                  <span>ප්‍රතිපත්ති වෙනස්කම් සහ නීති ප්‍රතිසංස්කරණ (Policy Commitments)</span>
                  <span class="badge-official">නිල රාජ්‍ය ප්‍රතිඥාව</span>
                </div>
                <ul>
                  ${s.commitments.map(function(c) { return `<li>${c}</li>`; }).join('')}
                </ul>
              </div>

              <div class="sector-block">
                <div class="sector-block-title">
                  <span>ප්‍රධාන ප්‍රතිලාභීන් (Beneficiaries)</span>
                </div>
                <ul>
                  ${s.beneficiaries.map(function(b) { return `<li>${b}</li>`; }).join('')}
                </ul>
              </div>

              <div class="sector-block">
                <div class="sector-block-title">
                  <span>ආයෝජන අවස්ථා (Investment & PPP Opportunities)</span>
                </div>
                <ul>
                  ${s.investments.map(function(i) { return `<li>${i}</li>`; }).join('')}
                </ul>
              </div>

              <div class="sector-block full-span">
                <div class="analysis-callout">
                  <div class="sector-block-title">
                    <span>සාර්ව ආර්ථික ඇඟවුම් හා ක්‍රියාත්මක කිරීමේ විග්‍රහය (Economic Implications)</span>
                    <span class="badge-analysis">විශ්ලේෂණාත්මක අර්ථකථනය</span>
                  </div>
                  <p>${s.implications}</p>
                </div>
              </div>
            </div>
          </article>
        `;
      }).join('');
    }

    function resetAnnex2Filters() {
      const searchEl = document.getElementById('ann2-search');
      const catEl = document.getElementById('ann2-cat');
      const typeEl = document.getElementById('ann2-type');
      if (searchEl) searchEl.value = '';
      if (catEl) catEl.value = 'all';
      if (typeEl) typeEl.value = 'all';
      APP_STATE.annex2SortCol = 'none';
      renderAnnex2();
    }

    function toggleAnnex2Sort(col) {
      if (APP_STATE.annex2SortCol === col) {
        APP_STATE.annex2SortDir = APP_STATE.annex2SortDir === 'desc' ? 'asc' : 'desc';
      } else {
        APP_STATE.annex2SortCol = col;
        APP_STATE.annex2SortDir = 'desc';
      }
      renderAnnex2();
    }

    function renderAnnex2() {
      const searchEl = document.getElementById('ann2-search');
      const catEl = document.getElementById('ann2-cat');
      const typeEl = document.getElementById('ann2-type');
      const tbody = document.getElementById('ann2-tbody');
      const summary = document.getElementById('ann2-summary');
      if (!tbody || !summary) return;

      const query = searchEl ? searchEl.value.trim().toLowerCase() : '';
      const cat = catEl ? catEl.value : 'all';
      const type = typeEl ? typeEl.value : 'all';

      let filtered = ANNEX2_PROPOSALS.filter(function(item) {
        const matchCat = cat === 'all' || item.cat === cat;
        const matchType = type === 'all' ||
          (type === 'capital' && item.cap > 0) ||
          (type === 'recurrent' && item.rec > 0);
        const matchQuery = !query ||
          item.title.toLowerCase().includes(query) ||
          item.cat.toLowerCase().includes(query);
        return matchCat && matchType && matchQuery;
      });

      if (APP_STATE.annex2SortCol !== 'none') {
        filtered = filtered.slice().sort(function(a, b) {
          const valA = APP_STATE.annex2SortCol === 'recurrent' ? a.rec : (APP_STATE.annex2SortCol === 'capital' ? a.cap : (a.rec + a.cap));
          const valB = APP_STATE.annex2SortCol === 'recurrent' ? b.rec : (APP_STATE.annex2SortCol === 'capital' ? b.cap : (b.rec + b.cap));
          return APP_STATE.annex2SortDir === 'desc' ? valB - valA : valA - valB;
        });
      }

      let sumRec = 0;
      let sumCap = 0;
      filtered.forEach(function(item) {
        sumRec += item.rec;
        sumCap += item.cap;
      });
      const sumTotal = sumRec + sumCap;

      summary.innerHTML = `
        <span><strong>පෙන්වන යෝජනා:</strong> ${filtered.length} / 73</span>
        <span><strong>පෙරූ වර්තන එකතුව:</strong> රු. මිලියන ${formatNum(sumRec)}</span>
        <span><strong>පෙරූ ප්‍රාග්ධන එකතුව:</strong> රු. මිලියන ${formatNum(sumCap)}</span>
        <span><strong>මුළු එකතුව:</strong> රු. මිලියන ${formatNum(sumTotal)} (රු. බිලියන ${(sumTotal / 1000).toFixed(2)})</span>
      `;

      if (filtered.length === 0) {
        tbody.innerHTML = `<tr><td colspan="6" style="text-align:center; padding: var(--space-lg); color: var(--on-surface-variant);">ඔබගේ සෙවුමට ගැළපෙන වියදම් යෝජනා හමු නොවීය. පෙරහන් යළි සකසා බලන්න.</td></tr>`;
        return;
      }

      tbody.innerHTML = filtered.map(function(item) {
        const tot = item.rec + item.cap;
        return `
          <tr>
            <td class="num">${item.id}</td>
            <td>${item.cat}</td>
            <td>${item.title}</td>
            <td class="num">${item.rec > 0 ? formatNum(item.rec) : '—'}</td>
            <td class="num">${item.cap > 0 ? formatNum(item.cap) : '—'}</td>
            <td class="num"><strong>${formatNum(tot)}</strong></td>
          </tr>
        `;
      }).join('');
    }

    function initCharts() {
      if (typeof Chart === 'undefined') return;

      const cPrimary = getToken('--data-1');
      const cBrass = getToken('--data-2');
      const cGreen = getToken('--data-3');
      const cSlate = getToken('--data-4');
      const cError = getToken('--error');
      const cGrid = getToken('--outline-variant');
      const cInk = getToken('--on-surface');
      const cMuted = getToken('--on-surface-variant');
      const cFont = getToken('--font-body');

      Chart.defaults.font.family = cFont;
      Chart.defaults.font.size = 12;
      Chart.defaults.color = cMuted;

      // Chart 1: Fiscal Overview (2025, 2026 Rev, 2027 Base, 2027 Supp)
      const ctx1 = document.getElementById('chart-fiscal-overview');
      if (ctx1) {
        new Chart(ctx1, {
          type: 'bar',
          data: {
            labels: ['2025 (තාවකාලික)', '2026 (සංශෝධිත)', '2027 (මූලික)', '2027 (පරිපූරක සමඟ)'],
            datasets: [
              { label: 'ආදායම සහ ප්‍රදාන', data: [5486, 5981, 6180, 6180], backgroundColor: cGreen, borderRadius: 2 },
              { label: 'වර්තන වියදම', data: [5232, 5848, 5934, 5944], backgroundColor: cSlate, borderRadius: 2 },
              { label: 'ප්‍රාග්ධන ආයෝජන', data: [1016, 1480, 1750, 2000], backgroundColor: cBrass, borderRadius: 2 },
              { label: 'අයවැය හිඟය (-)', data: [745, 1328, 1493, 1753], backgroundColor: cError, borderRadius: 2 }
            ]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
              legend: { position: 'bottom', labels: { boxWidth: 12, color: cInk } },
              tooltip: {
                callbacks: {
                  label: function(ctx) { return ctx.dataset.label + ': රු. බිලියන ' + formatNum(ctx.parsed.y); }
                }
              }
            },
            scales: {
              x: { grid: { display: false } },
              y: { grid: { color: cGrid }, ticks: { callback: function(v) { return formatNum(v); } } }
            }
          }
        });
      }

      // Chart 2: 2027 Revenue vs Recurrent Composition
      const ctx2 = document.getElementById('chart-composition');
      if (ctx2) {
        new Chart(ctx2, {
          type: 'bar',
          data: {
            labels: [
              'භාණ්ඩ/සේවා බදු',
              'ආදායම් බදු',
              'විදේශ වෙළඳ බදු',
              'බදු නොවන/ප්‍රදාන',
              'පොළී ගෙවීම්',
              'සහනාධාර/පැවරුම්',
              'වැටුප් හා වේතන',
              'වෙනත් භාණ්ඩ/සේවා'
            ],
            datasets: [{
              label: '2027 ඇස්තමේන්තුව (රු. බිලියන)',
              data: [3592, 1341, 754, 493, 2643, 1482, 1410, 409],
              backgroundColor: [
                cGreen, cGreen, cGreen, cSlate,
                cError, cBrass, cPrimary, cSlate
              ],
              borderRadius: 2
            }]
          },
          options: {
            indexAxis: 'y',
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
              legend: { display: false },
              tooltip: {
                callbacks: {
                  label: function(ctx) { return 'රු. බිලියන ' + formatNum(ctx.parsed.x); }
                }
              }
            },
            scales: {
              x: { grid: { color: cGrid } },
              y: { grid: { display: false }, ticks: { color: cInk } }
            }
          }
        });
      }

      // Chart 3: Debt & Interest Trajectory
      const ctx3 = document.getElementById('chart-debt-trajectory');
      if (ctx3) {
        new Chart(ctx3, {
          type: 'line',
          data: {
            labels: ['2022 (අර්බුදය)', '2025 (PDMO)', '2026 සැප්.', '2032 IMF ඉලක්කය', '2032 IMF පුරෝකථනය'],
            datasets: [
              {
                label: 'මධ්‍යම රජයේ ණය (% GDP)',
                data: [114, 95, null, 95, 87],
                borderColor: cPrimary,
                backgroundColor: cPrimary,
                borderWidth: 2.5,
                pointRadius: 5,
                spanGaps: true
              },
              {
                label: 'රාජ්‍ය ආදායමෙන් පොළී ගෙවීම් (%)',
                data: [79.1, 45.9, 39.6, null, null],
                borderColor: cBrass,
                backgroundColor: cBrass,
                borderWidth: 2.5,
                pointRadius: 5,
                spanGaps: false
              }
            ]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
              legend: { position: 'bottom', labels: { boxWidth: 12, color: cInk } },
              tooltip: {
                callbacks: {
                  label: function(ctx) { return ctx.dataset.label + ': ' + ctx.parsed.y + '%'; }
                }
              }
            },
            scales: {
              x: { grid: { display: false } },
              y: {
                min: 20,
                max: 125,
                grid: { color: cGrid },
                ticks: { callback: function(v) { return v + '%'; } }
              }
            }
          }
        });
      }

      // Chart 4: Deficit Financing Mix
      const ctx4 = document.getElementById('chart-financing');
      if (ctx4) {
        new Chart(ctx4, {
          type: 'bar',
          data: {
            labels: ['2025 (තාවකාලික)', '2026 (සංශෝධිත)', '2027 (මූලික)', '2027 (පරිපූරක සමඟ)'],
            datasets: [
              { label: 'දේශීය බැංකු නොවන ණය', data: [496, 1128, 1383, 1383], backgroundColor: cPrimary, borderRadius: 2 },
              { label: 'බැංකු ණය / මුදල් සංචිතය', data: [106, 0, 0, 260], backgroundColor: cBrass, borderRadius: 2 },
              { label: 'ශුද්ධ විදේශීය මූල්‍යනය', data: [142, 200, 110, 110], backgroundColor: cGreen, borderRadius: 2 }
            ]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
              legend: { position: 'bottom', labels: { boxWidth: 12, color: cInk } },
              tooltip: {
                callbacks: {
                  label: function(ctx) { return ctx.dataset.label + ': රු. බිලියන ' + formatNum(ctx.parsed.y); }
                }
              }
            },
            scales: {
              x: { stacked: true, grid: { display: false } },
              y: { stacked: true, grid: { color: cGrid } }
            }
          }
        });
      }
    }

    document.addEventListener('DOMContentLoaded', function() {
      renderKpiCards();
      renderSectorBar();
      renderSectors();
      renderAnnex2();
      initCharts();
    });
  </script>
</body>
</html>
