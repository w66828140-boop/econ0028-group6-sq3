# econ0028-group6-sq3
Interactive explorable for ECON0028 Group 6 SQ3: Long-run level effect of AI adoption gap closure
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#ffffff">
  <title>How large is the long-run level effect? — ECON0028 Group 6</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #17212b;
      --muted: #647383;
      --line: #dce3e9;
      --soft: #f5f8fa;
      --blue: #2874a6;
      --blue-soft: #edf5fa;
      --slate: #7a8998;
      --white: #fff;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      font-synthesis: none;
      text-rendering: optimizeLegibility;
    }

    * { box-sizing: border-box; }
    body { margin: 0; background: var(--white); color: var(--ink); }
    main { width: min(100% - 48px, 1040px); margin: 0 auto; padding: 54px 0 72px; }
    .eyebrow, .section-kicker {
      color: var(--blue); font-size: .73rem; font-weight: 750; letter-spacing: .12em;
      text-transform: uppercase;
    }
    h1 { max-width: 860px; margin: 18px 0 16px; font-size: clamp(2.35rem, 6vw, 4.35rem); line-height: 1.03; letter-spacing: -.055em; }
    .lead { max-width: 740px; color: #465563; font-family: Georgia, "Times New Roman", serif; font-size: 1.2rem; line-height: 1.6; }
    .meta { display: flex; flex-wrap: wrap; gap: 8px 18px; border-block: 1px solid var(--line); margin: 28px 0 46px; padding: 13px 0; color: var(--muted); font-size: .78rem; }
    .meta span + span::before { content: "·"; padding-right: 18px; color: #aab5bf; }
    section { margin-top: 44px; }
    h2 { margin: 9px 0 16px; font-size: clamp(1.55rem, 3vw, 2rem); line-height: 1.2; letter-spacing: -.035em; }
    p { max-width: 790px; line-height: 1.72; }
    .prose { color: #384653; font-family: Georgia, "Times New Roman", serif; font-size: 1.04rem; }
    .equation {
      overflow-x: auto; margin: 20px 0; padding: 18px 21px; border-left: 3px solid #9dbed2;
      background: var(--blue-soft); color: #20394c; font-family: "Cambria Math", Cambria, Georgia, serif;
      font-size: clamp(.98rem, 2vw, 1.12rem); line-height: 1.85; white-space: nowrap;
    }
    .equation div + div { margin-top: 2px; }
    .small-equation { font-size: 1rem; }
    .figure-card { margin-top: 27px; border: 1px solid var(--line); border-radius: 7px; background: #fff; }
    .controls { padding: 20px 22px 18px; border-bottom: 1px solid var(--line); background: #fbfcfd; }
    .control-heading { display: flex; justify-content: space-between; align-items: baseline; gap: 12px; margin-bottom: 16px; }
    .control-heading strong { font-size: .88rem; }
    .control-heading span { color: var(--muted); font-size: .76rem; }
    .presets { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 19px; }
    button {
      appearance: none; border: 1px solid #ccd6de; border-radius: 4px; background: #fff; color: #344452;
      padding: 8px 11px; font: inherit; font-size: .75rem; cursor: pointer;
    }
    button:hover, button:focus-visible { border-color: var(--blue); color: var(--blue); outline: none; }
    .sliders { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 17px 22px; }
    .slider label { display: flex; justify-content: space-between; gap: 8px; margin-bottom: 8px; color: #42515e; font-size: .77rem; }
    .slider output { color: var(--ink); font-variant-numeric: tabular-nums; font-weight: 700; }
    input[type="range"] { width: 100%; accent-color: var(--blue); cursor: pointer; }
    .chart-wrap { padding: 18px 20px 8px; }
    .chart-title { margin: 0 0 4px 8px; color: #485866; font-size: .78rem; }
    svg { display: block; width: 100%; height: auto; min-height: 250px; overflow: visible; }
    .legend { display: flex; flex-wrap: wrap; gap: 10px 24px; padding: 7px 10px 12px; color: #536271; font-size: .75rem; }
    .legend-item { display: inline-flex; align-items: center; gap: 8px; }
    .key { width: 24px; height: 0; border-top: 2px solid var(--blue); }
    .key.dashed { border-top-style: dashed; border-color: #8c99a5; }
    .key.dashdot { border-top: 2px dashed #d09140; }
    .kpis { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); border-top: 1px solid var(--line); }
    .kpi { padding: 19px 20px 20px; min-width: 0; }
    .kpi + .kpi { border-left: 1px solid var(--line); }
    .kpi strong { display: block; margin-bottom: 6px; font-size: clamp(1.55rem, 3vw, 2.25rem); letter-spacing: -.05em; font-variant-numeric: tabular-nums; }
    .kpi span { display: block; color: var(--muted); font-size: .73rem; line-height: 1.45; }
    figcaption { margin-top: 13px; color: var(--muted); font-size: .8rem; line-height: 1.6; }
    .callout { max-width: 820px; padding: 14px 17px; border-left: 3px solid #b9c9d5; background: #f7f9fa; color: #526170; font-size: .87rem; line-height: 1.65; }
    .notes { margin-top: 60px; padding-top: 26px; border-top: 1px solid var(--line); }
    .notes h2 { font-size: 1.35rem; }
    .notes p, .notes li { color: #566472; font-size: .88rem; line-height: 1.7; }
    .notes ol { padding-left: 22px; }
    .notes li { padding-left: 4px; margin: 8px 0; }
    .notes .equation { font-size: .96rem; }
    .sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0; }
    @media (max-width: 760px) {
      main { width: min(100% - 32px, 640px); padding-top: 34px; }
      .sliders { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .kpis { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .kpi:nth-child(3) { border-left: 0; border-top: 1px solid var(--line); }
      .kpi:nth-child(4) { border-top: 1px solid var(--line); }
    }
    @media (max-width: 420px) {
      main { width: calc(100% - 28px); }
      .sliders { gap: 15px 13px; }
      .controls { padding: 17px 14px; }
      .chart-wrap { padding-inline: 8px; }
      .kpi { padding: 15px 12px; }
      .meta span + span::before { padding-right: 9px; }
    }
  </style>
</head>
<body>
  <main>
    <header>
      <div class="eyebrow">ECON0028 ECONOMIC GROWTH · GROUP 6 · SQ3</div>
      <h1>How large is the long-run level effect of closing the gender gap in AI adoption?</h1>
      <p class="lead">If AI raises researchers’ productivity, permanently narrowing the adoption gap can leave output per worker higher—even when the economy returns to its original long-run growth rate.</p>
      <div class="meta" aria-label="Project metadata">
        <span>Words: ~270 (SQ3)</span><span>Model: Jones (1995) semi-endogenous R&amp;D growth</span><span>Illustrative calibration</span>
      </div>
    </header>

    <section aria-labelledby="theory-title">
      <div class="section-kicker">01 / THE MECHANISM</div>
      <h2 id="theory-title">A temporary growth acceleration, then a lasting level gain</h2>
      <p class="prose">Let <i>A</i> denote knowledge and <i>L</i><sub>A</sub> researchers. AI adoption raises research productivity through <i>M</i>. After reform, <i>M</i> is constant, the research labour share <i>r</i> is fixed, and researchers grow at population rate <i>n</i>. The knowledge equation and its growth-rate implication are:</p>
      <div class="equation" role="group" aria-label="Knowledge growth derivation">
        <div>g<sub>A</sub> = Ȧ / A = θ<sub>0</sub> · M · A<sup>φ − 1</sup> · L<sub>A</sub></div>
        <div>Ṁ / M = 0, &nbsp; L̇<sub>A</sub> / L<sub>A</sub> = n</div>
        <div>ġ<sub>A</sub> / g<sub>A</sub> = n + (φ − 1) · g<sub>A</sub></div>
        <div>On the BGP: &nbsp; g<sub>A</sub>* = g<sub>y</sub>* = n / (1 − φ)</div>
      </div>
      <p class="prose">A permanent rise in <i>M</i> initially boosts knowledge creation. As ideas accumulate, diminishing returns absorb the boost. Growth accelerates during transition, but the BGP rate depends on population growth and the idea elasticity—not adoption. Under this calibration, the initial innovation gain is 0.788%: a one-time increase in research productivity, not extra annual growth.</p>
      <p class="prose">On the BGP, capital per effective worker, <i>K</i> / (<i>A L</i><sub>Y</sub>), is identical across scenarios. Output per worker therefore scales with knowledge. Closing the gap creates a persistent output-level difference, though both paths eventually grow at the same rate. The chart shows the transition and long-run limit over 100 years.</p>
    </section>

    <section aria-labelledby="quant-title">
      <div class="section-kicker">02 / THE LONG-RUN GAIN</div>
      <h2 id="quant-title">How much higher is output per worker?</h2>
      <p class="prose">For constant post-reform <i>M</i> and <i>L</i><sub>A</sub> = <i>r L</i><sub>0</sub>e<sup><i>nt</i></sup>, integrating the knowledge equation gives:</p>
      <div class="equation small-equation" role="group" aria-label="Knowledge stock path">
        A(t)<sup>1 − φ</sup> = A<sub>0</sub><sup>1 − φ</sup> + (1 − φ) · θ<sub>0</sub> · M · r · L<sub>0</sub> · (e<sup>nt</sup> − 1) / n
      </div>
      <p class="prose">Let <i>a</i><sub>M</sub> and <i>a</i><sub>F</sub> be male and female adoption, <i>q</i> the female researcher share, and <i>c</i> the fraction of the adoption gap closed. Average adoption productivity before reform and after reform is:</p>
      <div class="equation small-equation" role="group" aria-label="Adoption productivity and long-run gain">
        <div>M<sub>U</sub> = 1 + β · ((1 − q) · a<sub>M</sub> + q · a<sub>F</sub>)</div>
        <div>M<sub>c</sub> = M<sub>U</sub> + β · q · c · (a<sub>M</sub> − a<sub>F</sub>)</div>
        <div>G<sub>y</sub><sup>LR</sup>(c) = 100 · ((M<sub>c</sub> / M<sub>U</sub>)<sup>1 / (1 − φ)</sup> − 1)</div>
      </div>
      <p class="prose">With regular coding-agent adoption at 22% for men and 9% for women, <i>q</i> = 0.314, β = 0.20, φ = 0.50 and <i>n</i> = 0.01, BGP growth is 2% per year. Half closure yields a +0.79% long-run output-per-worker gain; full closure yields +1.58%. The latter is about twice the initial innovation gain (0.788%), as the knowledge stock compounds the productivity improvement. These illustrative magnitudes are not causal estimates.</p>

      <figure class="figure-card" aria-labelledby="chart-caption">
        <div class="controls">
          <div class="control-heading"><strong>Explore the transition</strong><span>Illustrative model · years after reform</span></div>
          <div class="presets" aria-label="Adoption rate presets">
            <button type="button" data-preset="regular">Regular coding agents: 22% / 9%</button>
            <button type="button" data-preset="broad">Broad GenAI ever-use: 81% / 78%</button>
            <button type="button" data-preset="reset">Reset</button>
          </div>
          <div class="sliders">
            <div class="slider"><label for="closure">Gap closure <output id="closure-value">50%</output></label><input id="closure" type="range" min="0" max="100" step="1" value="50"></div>
            <div class="slider"><label for="beta">AI productivity premium β <output id="beta-value">20%</output></label><input id="beta" type="range" min="0" max="50" step="1" value="20"></div>
            <div class="slider"><label for="phi">Knowledge elasticity φ <output id="phi-value">0.50</output></label><input id="phi" type="range" min="0" max="0.8" step="0.01" value="0.5"></div>
            <div class="slider"><label for="q">Female researcher share q <output id="q-value">31.4%</output></label><input id="q" type="range" min="0" max="100" step="0.1" value="31.4"></div>
          </div>
        </div>
        <div class="chart-wrap">
          <p class="chart-title">Output-per-worker gain versus unequal-adoption baseline</p>
          <svg id="chart" viewBox="0 0 800 340" role="img" aria-labelledby="chart-title chart-desc">
            <title id="chart-title">Output per worker paths over 100 years</title>
            <desc id="chart-desc">Output-per-worker gains relative to the unequal-adoption baseline for no reform, selected gap closure, and full gap closure.</desc>
          </svg>
          <div class="legend" aria-label="Chart legend">
            <span class="legend-item"><i class="key dashed"></i>Unequal adoption baseline (c = 0)</span>
            <span class="legend-item"><i class="key dashdot"></i>Selected partial closure</span>
            <span class="legend-item"><i class="key"></i>Full closure (c = 1.0)</span>
          </div>
        </div>
        <div class="kpis" aria-live="polite">
          <div class="kpi"><strong id="kpi-selected">+0.79%</strong><span>Long-run output gain at selected closure</span></div>
          <div class="kpi"><strong id="kpi-full">+1.58%</strong><span>Long-run output gain at full closure</span></div>
          <div class="kpi"><strong id="kpi-ratio">~2.0×</strong><span>Full-closure gain / initial innovation gain</span></div>
          <div class="kpi"><strong id="kpi-growth">2.0%</strong><span>Common long-run BGP growth rate g*</span></div>
        </div>
        <figcaption id="chart-caption">The paths begin together because the reform changes research productivity, not the existing knowledge stock. Gains build as new ideas accumulate toward their long-run level; in log output, the reform paths become parallel to the baseline at the common slope g* = n / (1 − φ). The selected path responds to the closure slider; the solid path always shows full closure.</figcaption>
      </figure>
      <p class="callout">The figure isolates the knowledge-driven level effect using the integrated R&amp;D equation; its long-run endpoint matches the exact BGP formula above. Capital adjustment is included in the model’s steady-state interpretation, while the plotted transition illustrates the knowledge path.</p>
    </section>

    <section class="notes" aria-labelledby="technical-title">
      <div class="section-kicker">MODEL DETAILS</div>
      <h2 id="technical-title">Technical notes (not in word count)</h2>
      <p>The BGP rate is initialized as <i>g</i>* = <i>n</i> / (1 − φ), with θ<sub>0</sub> = <i>g</i>* / <i>r</i> so baseline knowledge growth is consistent with the chosen R&amp;D labour share. Initial capital <i>K</i><sub>0</sub> is set consistently with the pre-AI BGP; the baseline uses <i>n</i> = 0.01, α = 0.33, <i>s</i> = 0.20, δ = 0.05, <i>r</i> = 0.05 and <i>A</i><sub>0</sub> = <i>L</i><sub>0</sub> = 1. For a full transition simulation, compute Y = K<sup>α</sup>(A L<sub>Y</sub>)<sup>1−α</sup> at each step and integrate K̇ = sY − δK with an RK4 solver alongside the analytical A(t) path. This figure isolates the exact knowledge-path implication and does not simulate that capital transition.</p>
      <div class="equation small-equation">
        <div>G<sub>y</sub><sup>LR</sup>(c) = 100 · [(M<sub>c</sub> / M<sub>U</sub>)<sup>1 / (1 − φ)</sup> − 1]</div>
        <div>G<sub>I</sub>(c) = 100 · (M<sub>c</sub> / M<sub>U</sub> − 1)</div>
      </div>
      <p><i>G</i><sub>I</sub>(c) is the initial direct innovation-productivity gain; <i>G</i><sub>y</sub><sup>LR</sup>(c) is the long-run output-per-worker gain. For the default parameters, full closure implies <i>G</i><sub>I</sub> ≈ 0.788% and <i>G</i><sub>y</sub><sup>LR</sup> ≈ 1.58%. Numerical values are illustrative and sensitive to adoption rates and model parameters.</p>
    </section>
    <section class="notes" aria-labelledby="experiments-title">
      <h2 id="experiments-title">Suggested experiments</h2>
      <ol>
        <li>Compare the level gain in the KPI strip with the common BGP growth rate. Change φ to see how the BGP slope changes, then note that reform scenarios still share that slope.</li>
        <li>Move gap closure <i>c</i> from 0% to 100%. The selected path and its long-run KPI rise with closure; the no-reform reference remains unchanged.</li>
        <li>Set <i>c</i> = 0% or β = 0%. The selected and baseline paths should coincide, and the long-run gain should return to zero.</li>
      </ol>
    </section>
  </main>
  <script>
    (() => {
      const inputs = {
        closure: document.getElementById("closure"),
        beta: document.getElementById("beta"),
        phi: document.getElementById("phi"),
        q: document.getElementById("q")
      };
      const adoption = { male: 0.22, female: 0.09 };
      const n = 0.01;
      const formatGain = value => `${value >= 0 ? "+" : ""}${value.toFixed(2)}%`;
      const productivity = c => {
        const q = Number(inputs.q.value) / 100;
        const beta = Number(inputs.beta.value) / 100;
        const baseline = 1 + beta * ((1 - q) * adoption.male + q * adoption.female);
        return baseline + beta * q * c * (adoption.male - adoption.female);
      };
      const longRunGain = c => {
        const phi = Number(inputs.phi.value);
        return 100 * (Math.pow(productivity(c) / productivity(0), 1 / (1 - phi)) - 1);
      };
      const initialGain = c => 100 * (productivity(c) / productivity(0) - 1);

      function renderChart() {
        const svg = document.getElementById("chart");
        const closure = Number(inputs.closure.value) / 100;
        const phi = Number(inputs.phi.value);
        const g = n / (1 - phi);
        const width = 800, height = 340;
        const margin = { top: 20, right: 24, bottom: 43, left: 62 };
        const plotW = width - margin.left - margin.right;
        const plotH = height - margin.top - margin.bottom;
        const series = [
          { c: 0, color: "#8794a0", dash: "7 6" },
          { c: closure, color: "#d09140", dash: "9 4 2 4" },
          { c: 1, color: "#2874a6", dash: "" }
        ];
        const points = series.flatMap(s => Array.from({ length: 101 }, (_, i) => {
          const t = i;
          const researchScale = Math.expm1(n * t);
          const lnA = multiplier => Math.log(1 + multiplier * researchScale) / (1 - phi);
          const lnGain = lnA(productivity(s.c)) - lnA(productivity(0));
          return { t, y: 100 * Math.expm1(lnGain) };
        }));
        const yMax = Math.max(0.1, Math.max(...points.map(p => p.y)) * 1.08);
        const x = t => margin.left + (t / 100) * plotW;
        const y = value => margin.top + plotH - (value / yMax) * plotH;
        let markup = `<title id="chart-title">Output per worker paths over 100 years</title>
          <desc id="chart-desc">Output-per-worker gains versus baseline for no reform, selected ${Math.round(closure * 100)} percent closure, and full closure. Underlying log output paths converge to a common ${((g * 100).toFixed(1))} percent annual BGP growth rate.</desc>`;
        for (let i = 0; i <= 4; i++) {
          const value = yMax * i / 4;
          const yy = y(value);
          markup += `<line x1="${margin.left}" y1="${yy}" x2="${width - margin.right}" y2="${yy}" stroke="#e8edf1" stroke-width="1"/>`;
          markup += `<text x="${margin.left - 10}" y="${yy + 4}" text-anchor="end" fill="#758391" font-size="11">${value.toFixed(1)}</text>`;
        }
        for (let t = 0; t <= 100; t += 20) {
          markup += `<line x1="${x(t)}" y1="${margin.top}" x2="${x(t)}" y2="${margin.top + plotH}" stroke="#f0f3f5" stroke-width="1"/>`;
          markup += `<text x="${x(t)}" y="${height - 15}" text-anchor="middle" fill="#758391" font-size="11">${t}</text>`;
        }
        markup += `<line x1="${margin.left}" y1="${margin.top + plotH}" x2="${width - margin.right}" y2="${margin.top + plotH}" stroke="#aeb9c2"/>`;
        markup += `<text x="${width / 2}" y="${height - 1}" text-anchor="middle" fill="#647383" font-size="11">Years after reform</text>`;
        markup += `<text transform="translate(17 ${height / 2}) rotate(-90)" text-anchor="middle" fill="#647383" font-size="11">Gain vs baseline (%)</text>`;
        series.forEach(s => {
          let d = "";
          for (let i = 0; i <= 100; i++) {
            const t = i;
            const researchScale = Math.expm1(n * t);
            const lnA = multiplier => Math.log(1 + multiplier * researchScale) / (1 - phi);
            const value = 100 * Math.expm1(lnA(productivity(s.c)) - lnA(productivity(0)));
            d += `${i === 0 ? "M" : "L"}${x(t).toFixed(2)},${y(value).toFixed(2)} `;
          }
          markup += `<path d="${d}" fill="none" stroke="${s.color}" stroke-width="2.6" ${s.dash ? `stroke-dasharray="${s.dash}"` : ""}/>`;
        });
        svg.innerHTML = markup;
      }

      function update() {
        const closure = Number(inputs.closure.value) / 100;
        const phi = Number(inputs.phi.value);
        const g = n / (1 - phi);
        document.getElementById("closure-value").textContent = `${Math.round(closure * 100)}%`;
        document.getElementById("beta-value").textContent = `${inputs.beta.value}%`;
        document.getElementById("phi-value").textContent = phi.toFixed(2);
        document.getElementById("q-value").textContent = `${Number(inputs.q.value).toFixed(1)}%`;
        document.getElementById("kpi-selected").textContent = formatGain(longRunGain(closure));
        document.getElementById("kpi-full").textContent = formatGain(longRunGain(1));
        const ratio = initialGain(1) === 0 ? 0 : longRunGain(1) / initialGain(1);
        document.getElementById("kpi-ratio").textContent = `~${ratio.toFixed(1)}×`;
        document.getElementById("kpi-growth").textContent = `${(g * 100).toFixed(1)}%`;
        renderChart();
      }

      Object.values(inputs).forEach(input => input.addEventListener("input", update));
      document.querySelectorAll("[data-preset]").forEach(button => button.addEventListener("click", () => {
        const preset = button.dataset.preset;
        if (preset === "regular" || preset === "reset") {
          adoption.male = 0.22;
          adoption.female = 0.09;
        } else {
          adoption.male = 0.81;
          adoption.female = 0.78;
        }
        if (preset === "reset") {
          inputs.closure.value = "50";
          inputs.beta.value = "20";
          inputs.phi.value = "0.5";
          inputs.q.value = "31.4";
        }
        update();
      }));
      update();
    })();
  </script>
</body>
</html>
