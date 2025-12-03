<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Fluency • AI-First Process Intelligence on Google Cloud</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="description" content="Fluency is an AI-powered process intelligence and automation platform built on Google Cloud, giving enterprises real-time visibility into how work happens and which GenAI initiatives move KPIs." />
  <style>
    :root {
      --bg: #ffffff;
      --bg-alt: #f6f7fb;
      --card: #ffffff;
      --border-subtle: #e4e7f2;
      --accent: #2563eb;
      --accent-soft: rgba(37,99,235,0.12);
      --accent-strong: #4f46e5;
      --text-main: #0f172a;
      --text-muted: #6b7280;
      --radius-xl: 22px;
      --shadow-soft: 0 14px 40px rgba(15,23,42,0.12);
      --max-width: 1120px;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "SF Pro Text",
        "Segoe UI", sans-serif;
      background: radial-gradient(circle at top, #eef2ff 0, #ffffff 50%, #ffffff 100%);
      color: var(--text-main);
      -webkit-font-smoothing: antialiased;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .page {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      backdrop-filter: blur(16px);
      background: linear-gradient(
        to bottom,
        rgba(255, 255, 255, 0.92),
        rgba(255, 255, 255, 0.85),
        rgba(255, 255, 255, 0.0)
      );
      border-bottom: 1px solid rgba(226, 232, 240, 0.7);
    }

    .nav {
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 16px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-mark {
      width: 30px;
      height: 30px;
      border-radius: 10px;
      background: conic-gradient(
        from 180deg,
        #2563eb,
        #4f46e5,
        #06b6d4,
        #2563eb
      );
      position: relative;
      box-shadow: 0 0 0 1px rgba(15, 23, 42, 0.06),
                  0 18px 45px rgba(15, 23, 42, 0.35);
      overflow: hidden;
    }

    .brand-mark::after {
      content: "";
      position: absolute;
      inset: 4px;
      border-radius: 8px;
      background: radial-gradient(circle at 20% 0, #eff6ff 0, #1d2233 60%);
      opacity: 0.95;
    }

    .brand-name {
      font-weight: 650;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      font-size: 13px;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 18px;
      font-size: 13px;
      color: var(--text-muted);
    }

    .nav-links a {
      padding: 6px 0;
      border-bottom: 1px solid transparent;
    }

    .nav-links a:hover {
      color: var(--text-main);
      border-color: rgba(148, 163, 184, 0.9);
    }

    .nav-cta {
      padding: 8px 14px;
      border-radius: 999px;
      border: 1px solid rgba(148, 163, 184, 0.6);
      font-size: 12px;
      display: flex;
      align-items: center;
      gap: 6px;
      background: rgba(255, 255, 255, 0.9);
    }

    .nav-cta span {
      font-weight: 500;
      color: var(--accent);
    }

    main {
      flex: 1;
    }

    .section {
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 40px 20px;
    }

    /* Hero */
    .hero {
      display: grid;
      grid-template-columns: minmax(0, 3fr) minmax(0, 2.7fr);
      gap: 40px;
      align-items: center;
      padding-top: 40px;
      padding-bottom: 10px;
    }

    .pill {
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 11px;
      border: 1px solid rgba(148, 163, 184, 0.6);
      display: inline-flex;
      align-items: center;
      gap: 8px;
      color: var(--text-muted);
      background: rgba(255, 255, 255, 0.85);
    }

    .pill-dot {
      width: 8px;
      height: 8px;
      border-radius: 999px;
      background: radial-gradient(circle, #22c55e 0, #16a34a 50%, #15803d 100%);
      box-shadow: 0 0 0 5px rgba(34, 197, 94, 0.25);
    }

    .hero h1 {
      margin: 14px 0 12px;
      font-size: clamp(32px, 4vw, 40px);
      letter-spacing: -0.04em;
    }

    .hero-highlight {
      background: linear-gradient(120deg, #2563eb, #4f46e5, #06b6d4);
      -webkit-background-clip: text;
      color: transparent;
    }

    .hero p {
      margin: 0 0 22px;
      color: var(--text-muted);
      font-size: 15px;
      max-width: 520px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
    }

    .btn-primary {
      padding: 11px 18px;
      border-radius: 999px;
      border: none;
      background: linear-gradient(135deg, #2563eb, #4f46e5);
      color: #ffffff;
      font-size: 13px;
      font-weight: 500;
      box-shadow: 0 16px 35px rgba(37, 99, 235, 0.45);
      cursor: pointer;
    }

    .btn-outline {
      padding: 10px 15px;
      border-radius: 999px;
      border: 1px solid rgba(148, 163, 184, 0.8);
      background: rgba(255, 255, 255, 0.9);
      font-size: 13px;
      color: var(--text-main);
      cursor: pointer;
    }

    .hero-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      margin-top: 18px;
      font-size: 11px;
      color: var(--text-muted);
    }

    .hero-meta span {
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .hero-meta strong {
      color: var(--text-main);
      font-weight: 500;
    }

    /* Hero right: Diagram */
    .hero-diagram {
      border-radius: var(--radius-xl);
      padding: 20px;
      background: radial-gradient(circle at top left, #eff6ff 0, #ffffff 45%);
      border: 1px solid rgba(226, 232, 240, 0.9);
      box-shadow: var(--shadow-soft);
      position: relative;
      overflow: hidden;
    }

    .hero-diagram::before {
      content: "";
      position: absolute;
      inset: -80px;
      background:
        radial-gradient(circle at 0 0, rgba(129, 140, 248, 0.18), transparent 52%),
        radial-gradient(circle at 100% 0, rgba(45, 212, 191, 0.18), transparent 52%);
      opacity: 0.75;
      pointer-events: none;
    }

    .diagram-inner {
      position: relative;
      z-index: 1;
      display: grid;
      grid-template-columns: 1.2fr 1.6fr;
      gap: 12px;
    }

    .diagram-column h3 {
      margin: 0 0 8px;
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: 0.13em;
      color: #6b7280;
    }

    .diagram-badge {
      font-size: 11px;
      padding: 3px 9px;
      border-radius: 999px;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: rgba(15, 23, 42, 0.88);
      color: #e5e7eb;
      box-shadow: 0 12px 30px rgba(15, 23, 42, 0.7);
    }

    .diagram-badge-dot {
      width: 6px;
      height: 6px;
      border-radius: 999px;
      background: linear-gradient(135deg, #34d399, #22c55e);
    }

    .diagram-list {
      margin-top: 9px;
      padding: 8px;
      border-radius: 16px;
      border: 1px solid rgba(203, 213, 225, 0.9);
      background: rgba(248, 250, 252, 0.95);
      font-size: 11px;
      color: var(--text-muted);
    }

    .diagram-list ul {
      list-style: none;
      padding: 0;
      margin: 0;
    }

    .diagram-list li {
      display: flex;
      align-items: center;
      gap: 6px;
      padding: 4px 0;
    }

    .tag {
      font-size: 10px;
      padding: 2px 7px;
      border-radius: 999px;
      border: 1px solid rgba(148, 163, 184, 0.7);
      background: rgba(255, 255, 255, 0.9);
      color: #475569;
      white-space: nowrap;
    }

    .diagram-gcp {
      border-radius: 18px;
      padding: 8px 10px 9px;
      border: 1px solid rgba(180, 198, 252, 0.95);
      background: linear-gradient(
        135deg,
        rgba(37, 99, 235, 0.04),
        rgba(59, 130, 246, 0.12)
      );
      font-size: 11px;
      color: var(--text-main);
    }

    .diagram-gcp-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 5px;
    }

    .badge-gcp {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 11px;
      font-weight: 500;
    }

    .gcp-dot {
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background:
        conic-gradient(from 150deg, #ea4335, #fbbc05, #34a853, #4285f4, #ea4335);
      box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.9);
    }

    .diagram-chip-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 6px;
    }

    .diagram-chip {
      font-size: 10px;
      padding: 3px 7px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.95);
      border: 1px solid rgba(191, 219, 254, 0.9);
      white-space: nowrap;
    }

    .diagram-foot {
      font-size: 10px;
      color: #1d4ed8;
    }

    /* Sections */
    .section-title {
      font-size: 13px;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: #9ca3af;
      margin-bottom: 8px;
    }

    .section-heading {
      font-size: 22px;
      letter-spacing: -0.03em;
      margin: 0 0 6px;
    }

    .section-subtitle {
      margin: 0 0 22px;
      color: var(--text-muted);
      font-size: 14px;
      max-width: 640px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 18px;
    }

    .card {
      border-radius: var(--radius-xl);
      background: var(--card);
      border: 1px solid var(--border-subtle);
      padding: 18px 18px 16px;
      box-shadow: 0 12px 30px rgba(148, 163, 184, 0.18);
    }

    .card h3 {
      margin: 0 0 6px;
      font-size: 15px;
    }

    .card p {
      margin: 0;
      font-size: 13px;
      color: var(--text-muted);
    }

    .card-label {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.16em;
      color: #9ca3af;
      margin-bottom: 3px;
    }

    .card-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 8px;
    }

    /* GCP section */
    .gcp-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 16px;
    }

    .gcp-card {
      border-radius: 18px;
      padding: 14px 14px 12px;
      background: var(--bg-alt);
      border: 1px solid rgba(191, 219, 254, 0.9);
      font-size: 12px;
      color: var(--text-muted);
    }

    .gcp-card h4 {
      margin: 0 0 4px;
      font-size: 13px;
      color: #1d4ed8;
    }

    .gcp-chip {
      display: inline-block;
      margin-top: 6px;
      padding: 2px 7px;
      border-radius: 999px;
      background: rgba(219, 234, 254, 0.9);
      font-size: 10px;
      color: #1d4ed8;
    }

    /* Metrics & CTA */
    .metrics-row {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 16px;
      margin-top: 12px;
    }

    .metric {
      padding: 14px 14px 12px;
      border-radius: 16px;
      background: rgba(248, 250, 252, 0.96);
      border: 1px dashed rgba(203, 213, 225, 0.9);
      text-align: left;
    }

    .metric strong {
      display: block;
      font-size: 18px;
      margin-bottom: 2px;
    }

    .metric span {
      font-size: 11px;
      color: var(--text-muted);
    }

    .cta-panel {
      margin-top: 30px;
      border-radius: var(--radius-xl);
      padding: 18px 18px 16px;
      background: linear-gradient(
        120deg,
        rgba(37, 99, 235, 0.1),
        rgba(79, 70, 229, 0.12),
        rgba(8, 47, 73, 0.96)
      );
      color: #e5e7eb;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 12px;
      align-items: center;
    }

    .cta-panel h3 {
      margin: 0 0 4px;
      font-size: 17px;
    }

    .cta-panel p {
      margin: 0;
      font-size: 13px;
      color: #cbd5f5;
      max-width: 520px;
    }

    .cta-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .btn-ghost-light {
      padding: 8px 12px;
      border-radius: 999px;
      border: 1px solid rgba(191, 219, 254, 0.9);
      background: rgba(15, 23, 42, 0.25);
      font-size: 12px;
      color: #e5e7eb;
    }

    footer {
      border-top: 1px solid rgba(226, 232, 240, 0.9);
      padding: 14px 20px 22px;
      font-size: 11px;
      color: var(--text-muted);
      background: rgba(255, 255, 255, 0.96);
    }

    footer .footer-inner {
      max-width: var(--max-width);
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    footer a {
      color: #2563eb;
    }

    @media (max-width: 900px) {
      .hero {
        grid-template-columns: minmax(0, 1fr);
      }
      .hero-diagram {
        order: -1;
      }
      .gcp-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
      .metrics-row {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    @media (max-width: 640px) {
      .nav {
        padding-inline: 14px;
      }
      .nav-links {
        display: none;
      }
      .section {
        padding-inline: 16px;
      }
      .grid-3 {
        grid-template-columns: minmax(0, 1fr);
      }
      .gcp-grid {
        grid-template-columns: minmax(0, 1fr);
      }
      .metrics-row {
        grid-template-columns: minmax(0, 1fr);
      }
      .hero {
        padding-top: 30px;
      }
    }
  </style>
</head>
<body>
<div class="page">
  <header>
    <div class="nav">
      <div class="brand">
        <div class="brand-mark"></div>
        <div>
          <div class="brand-name">FLUENCY</div>
          <div style="font-size:11px;color:#9ca3af;">Process Intelligence &amp; Automation</div>
        </div>
      </div>
      <div class="nav-links">
        <a href="#overview">Overview</a>
        <a href="#gcp">Google Cloud Integration</a>
        <a href="#use-cases">Use cases</a>
        <a href="#architecture">Architecture</a>
        <a href="#contact" class="nav-cta">
          <span>Contact</span>
          <span>→</span>
        </a>
      </div>
    </div>
  </header>

  <main>
    <!-- Hero -->
    <section class="section hero" id="overview">
      <div>
        <div class="pill">
          <div class="pill-dot"></div>
          <span>AI-first process intelligence on Google Cloud</span>
        </div>
        <h1>
          Turn enterprise execution into a
          <span class="hero-highlight">live, measurable map.</span>
        </h1>
        <p>
          Fluency reshapes how businesses run processes by automatically documenting work,
          mapping how teams operate, and revealing where GenAI and automation deliver
          real impact – across every tool and function.
        </p>
        <div class="hero-actions">
          <a href="#gcp"><button class="btn-primary">View Google Cloud solution</button></a>
          <a href="#architecture"><button class="btn-outline">See reference architecture</button></a>
        </div>
        <div class="hero-meta">
          <span><strong>No-code</strong> instrumentation</span>
          <span><strong>Real-time</strong> process visibility</span>
          <span><strong>ROI</strong> on GenAI you can prove</span>
        </div>
      </div>

      <div class="hero-diagram" aria-hidden="true">
        <div class="diagram-inner">
          <div class="diagram-column">
            <div class="diagram-badge">
              <span class="diagram-badge-dot"></span>
              <span>Execution graph</span>
            </div>
            <div class="diagram-list">
              <ul>
                <li>
                  <span class="tag">Capture</span>
                  <span>Live activity across processes, projects &amp; ad-hoc work</span>
                </li>
                <li>
                  <span class="tag">Understand</span>
                  <span>AI segments paths, owners, bottlenecks &amp; risks</span>
                </li>
                <li>
                  <span class="tag">Automate</span>
                  <span>Suggest no-code automations and GenAI copilots</span>
                </li>
              </ul>
            </div>
          </div>

          <div class="diagram-column">
            <div class="diagram-gcp">
              <div class="diagram-gcp-top">
                <div class="badge-gcp">
                  <div class="gcp-dot"></div>
                  <span>Powered by Google Cloud</span>
                </div>
                <span style="font-size:10px;color:#1d4ed8;">Fluency control layer</span>
              </div>
              <div class="diagram-chip-row">
                <div class="diagram-chip">Vertex AI • pattern &amp; ROI modeling</div>
                <div class="diagram-chip">BigQuery • process analytics</div>
                <div class="diagram-chip">Cloud Run • stateless inference</div>
                <div class="diagram-chip">Cloud Storage • encrypted histories</div>
              </div>
              <div class="diagram-foot">
                KPIs wired directly to execution: revenue, cost, speed, quality &amp; risk.
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- How it works -->
    <section class="section" id="how-it-works">
      <div class="section-title">How Fluency works</div>
      <h2 class="section-heading">From manual documentation to continuous, AI-driven optimization.</h2>
      <p class="section-subtitle">
        Fluency removes the need for teams to stop and describe what they do.
        Instead, our platform continuously learns how work flows through your organisation
        and connects it to measurable business outcomes.
      </p>

      <div class="grid-3">
        <div class="card">
          <div class="card-label">01 · Observe</div>
          <h3>Automatic process capture</h3>
          <p>
            Fluency passively observes how work is executed across tools and teams,
            building accurate process maps and documentation from day one – without
            the heavy integrations or manual workshops typically required.
          </p>
          <div class="card-tags">
            <span class="tag">Cross-tool visibility</span>
            <span class="tag">No-code setup</span>
          </div>
        </div>
        <div class="card">
          <div class="card-label">02 · Understand</div>
          <h3>Execution graph &amp; KPI impact</h3>
          <p>
            Our AI engine correlates every path and handoff with outcomes such as revenue,
            cost, cycle time, quality and risk. Leaders gain a live view of where effort
            is concentrated and which GenAI initiatives actually move the needle.
          </p>
          <div class="card-tags">
            <span class="tag">Outcome-linked processes</span>
            <span class="tag">GenAI ROI</span>
          </div>
        </div>
        <div class="card">
          <div class="card-label">03 · Act</div>
          <h3>No-code automation &amp; governance</h3>
          <p>
            Fluency surfaces automation suggestions, guardrails and playbooks that
            can be deployed without code. This turns your execution map into a
            control layer for continuous, governed improvement.
          </p>
          <div class="card-tags">
            <span class="tag">No-code flows</span>
            <span class="tag">Continuous improvement</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Google Cloud integration -->
    <section class="section" id="gcp">
      <div class="section-title">Google Cloud integration</div>
      <h2 class="section-heading">Built natively on Google Cloud for scale, security and insight.</h2>
      <p class="section-subtitle">
        Fluency is implemented as a cloud-native SaaS running on Google Cloud in Australia,
        with a reference architecture that combines Vertex AI, BigQuery and Cloud Run to
        process large volumes of execution data securely and cost-efficiently.
      </p>

      <div class="gcp-grid">
        <div class="gcp-card">
          <h4>Vertex AI</h4>
          <p>
            Used for multimodal embedding, anomaly detection and ROI modeling on GenAI
            initiatives. Vertex AI Workbench and Pipelines orchestrate training and
            evaluation workflows.
          </p>
          <span class="gcp-chip">AI/ML</span>
        </div>
        <div class="gcp-card">
          <h4>BigQuery</h4>
          <p>
            Serves as the analytical backbone for the Fluency execution graph, storing
            time-series events and KPI metrics with fine-grained access controls and
            federated queries across datasets.
          </p>
          <span class="gcp-chip">Analytics</span>
        </div>
        <div class="gcp-card">
          <h4>Cloud Run</h4>
          <p>
            Stateless microservices on Cloud Run power ingestion, scoring and real-time
            APIs. Autoscaling ensures capacity during peak process activity with
            per-second billing.
          </p>
          <span class="gcp-chip">Serverless</span>
        </div>
        <div class="gcp-card">
          <h4>Cloud Storage</h4>
          <p>
            Encrypted object storage for documentation versions, model artifacts and
            audit trails, with lifecycle policies to optimise cost and retention.
          </p>
          <span class="gcp-chip">Storage</span>
        </div>
        <div class="gcp-card">
          <h4>Looker &amp; Looker Studio</h4>
          <p>
            Optional semantic models on top of BigQuery power executive dashboards,
            ROI reports and governance views for operations, finance and risk teams.
          </p>
          <span class="gcp-chip">BI</span>
        </div>
        <div class="gcp-card">
          <h4>Security &amp; compliance</h4>
          <p>
            IAM, VPC Service Controls, CMEK, Cloud Audit Logs and Cloud Monitoring
            ensure data residency, least-privilege access and detailed observability
            for regulated customers.
          </p>
          <span class="gcp-chip">Security</span>
        </div>
      </div>

      <div class="metrics-row">
        <div class="metric">
          <strong>3×</strong>
          <span>Faster process documentation vs. manual discovery.</span>
        </div>
        <div class="metric">
          <strong>30%</strong>
          <span>Average reduction in cycle time on optimised workflows.</span>
        </div>
        <div class="metric">
          <strong>20–40%</strong>
          <span>More GenAI initiatives with measurable, positive ROI.</span>
        </div>
        <div class="metric">
          <strong>100%</strong>
          <span>Execution data encrypted at rest and in transit.</span>
        </div>
      </div>
    </section>

    <!-- Architecture -->
    <section class="section" id="architecture">
      <div class="section-title">Reference architecture</div>
      <h2 class="section-heading">Fluency as an AI-first control layer on Google Cloud.</h2>
      <p class="section-subtitle">
        The Fluency architecture is designed to plug into existing toolchains with minimal
        friction, while keeping sensitive business data inside a hardened Google Cloud
        perimeter.
      </p>

      <div class="card" style="display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px;align-items:flex-start;">
        <div>
          <div class="card-label">Sources</div>
          <h3 style="font-size:14px;margin:0 0 4px;">Tools &amp; teams</h3>
          <p style="font-size:12px;">
            Work management, collaboration and line-of-business systems provide events
            and metadata describing how work is executed.
          </p>
          <div class="card-tags">
            <span class="tag">Projects</span>
            <span class="tag">Tickets</span>
            <span class="tag">Docs</span>
          </div>
        </div>
        <div>
          <div class="card-label">Ingestion</div>
          <h3 style="font-size:14px;margin:0 0 4px;">Fluency edge services</h3>
          <p style="font-size:12px;">
            Lightweight collectors send normalized events into Cloud Run and
            Cloud Pub/Sub, before being persisted into BigQuery and Cloud Storage.
          </p>
          <div class="card-tags">
            <span class="tag">Pub/Sub</span>
            <span class="tag">Cloud Run</span>
          </div>
        </div>
        <div>
          <div class="card-label">Intelligence</div>
          <h3 style="font-size:14px;margin:0 0 4px;">Vertex AI models</h3>
          <p style="font-size:12px;">
            Vertex AI orchestrates embeddings, clustering and graph models that build
            the execution map and score processes against KPIs and risk policies.
          </p>
          <div class="card-tags">
            <span class="tag">Vertex AI</span>
            <span class="tag">BigQuery ML</span>
          </div>
        </div>
        <div>
          <div class="card-label">Experience</div>
          <h3 style="font-size:14px;margin:0 0 4px;">Fluency web app &amp; APIs</h3>
          <p style="font-size:12px;">
            A secure SaaS UI and APIs give operations, finance and technology leaders a
            shared live map for documentation, analysis and no-code automation.
          </p>
          <div class="card-tags">
            <span class="tag">SaaS UI</span>
            <span class="tag">REST / GraphQL APIs</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Use cases & CTA -->
    <section class="section" id="use-cases">
      <div class="section-title">Use cases</div>
      <h2 class="section-heading">Where Fluency delivers value first.</h2>
      <p class="section-subtitle">
        Organisations typically start with a high-value domain—such as customer-facing
        onboarding, service operations or revenue workflows—then expand Fluency across
        teams as the execution graph grows richer.
      </p>

      <div class="grid-3">
        <div class="card">
          <h3>GenAI initiative governance</h3>
          <p>
            Track which GenAI pilots and copilots actually shift KPIs, standardise
            successful patterns, and retire experiments that add complexity but no
            measurable value.
          </p>
        </div>
        <div class="card">
          <h3>Enterprise process documentation</h3>
          <p>
            Replace static SOPs with live documentation generated from observed behaviour.
            Keep processes evergreen as tools, teams and regulations change.
          </p>
        </div>
        <div class="card">
          <h3>Automation opportunity discovery</h3>
          <p>
            Identify bottlenecks, manual rework and cross-team friction where automation
            or AI assistants will remove the most waste with the least risk.
          </p>
        </div>
      </div>

      <div class="cta-panel" id="contact">
        <div>
          <h3>Ready to map how your organisation really runs?</h3>
          <p>
            Fluency is available today for enterprises running on Google Cloud. Contact us
            to explore a proof-of-concept focused on a single end-to-end journey, then
            scale to a full execution graph.
          </p>
        </div>
        <div class="cta-actions">
          <a href="mailto:finnlay@usefluency.xyz?subject=Fluency%20on%20Google%20Cloud%20-%20Partner%20Inquiry">
            <button class="btn-ghost-light">Email Fluency • finnlay@usefluency.xyz</button>
          </a>
          <a href="https://usefluency.xyz" target="_blank" rel="noreferrer">
            <button class="btn-outline">Visit main site</button>
          </a>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="footer-inner">
      <span>© Fluency • Built on Google Cloud in Australia.</span>
      <span>
        Solution overview for Google Cloud Partner qualification ·
        <a href="https
