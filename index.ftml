<!DOCTYPE html>
<html lang="fr" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Adam Elhamim - Dimensionnement des Poteaux (BAEL)</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --card: #ffffff;
      --primary: #1d4ed8;
      --primary-light: #eff6ff;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
      --success-bg: #dcfce7;
      --success-text: #166534;
      --error-bg: #fee2e2;
      --error-text: #991b1b;
      --info-bg: #e0f2fe;
      --info-text: #075985;
    }
    * { box-sizing: border-box; font-family: "Segoe UI", Tahoma, sans-serif; }
    body {
      margin: 0;
      padding: 20px;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }
    .container {
      max-width: 1150px;
      margin: 0 auto;
    }
    header {
      background: var(--card);
      padding: 24px;
      border-radius: 14px;
      border: 1px solid var(--border);
      margin-bottom: 20px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.04);
    }
    header h1 {
      margin: 0 0 8px 0;
      font-size: 1.6rem;
      color: var(--primary);
    }
    header p { margin: 0; color: var(--muted); }
    .card {
      background: var(--card);
      padding: 20px;
      border-radius: 14px;
      border: 1px solid var(--border);
      margin-bottom: 18px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.04);
    }
    h2 {
      margin-top: 0;
      font-size: 1.25rem;
      border-bottom: 2px solid var(--primary-light);
      padding-bottom: 8px;
      color: #0f172a;
    }
    h3 { margin: 0 0 12px 0; font-size: 1.05rem; color: var(--primary); }
    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px;
    }
    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
    }
    .field { margin-bottom: 12px; }
    label {
      display: block;
      font-weight: 600;
      font-size: 0.92rem;
      margin-bottom: 5px;
    }
    input[type="number"], select {
      width: 100%;
      padding: 9px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 0.95rem;
      background: #fff;
    }
    .radio-group label {
      font-weight: normal;
      display: flex;
      align-items: center;
      gap: 8px;
      margin-bottom: 6px;
      cursor: pointer;
      font-size: 0.9rem;
    }
    .alert {
      padding: 12px 15px;
      border-radius: 10px;
      margin-top: 10px;
      font-weight: 600;
    }
    .alert-success { background: var(--success-bg); color: var(--success-text); }
    .alert-error { background: var(--error-bg); color: var(--error-text); }
    .alert-info { background: var(--info-bg); color: var(--info-text); }
    .result-list p { margin: 6px 0; font-size: 0.98rem; }
    .hidden { display: none; }
    footer {
      text-align: center;
      color: var(--muted);
      font-size: 0.85rem;
      margin-top: 20px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>🏗️ Adam Elhamim - Dimensionnement des Poteaux (BAEL)</h1>
      <p>Calcul du ferraillage des poteaux en compression centrée selon l'organigramme officiel BAEL 91 révisé 99</p>
    </header>

    <!-- 1. Données -->
    <div class="card">
      <h2>1. Données d'entrée</h2>
      <div class="grid-3">
        <!-- Section -->
        <div>
          <h3>📐 Section</h3>
          <div class="field">
            <label for="shape">Type de section :</label>
            <select id="shape">
              <option value="Rectangulaire">Rectangulaire</option>
              <option value="Circulaire">Circulaire</option>
            </select>
          </div>
          <div id="rect-inputs">
            <div class="field">
              <label for="a">Largeur du poteau a (m) :</label>
              <input type="number" id="a" value="0.25" step="0.05" min="0.05" />
            </div>
            <div class="field">
              <label for="b">Hauteur du poteau b (m) :</label>
              <input type="number" id="b" value="0.30" step="0.05" min="0.05" />
            </div>
          </div>
          <div id="circ-inputs" class="hidden">
            <div class="field">
              <label for="d">Diamètre du poteau D (m) :</label>
              <input type="number" id="d" value="0.30" step="0.05" min="0.05" />
            </div>
          </div>
        </div>

        <!-- Charges & Longueur -->
        <div>
          <h3>⚖️ Charges &amp; Longueur</h3>
          <div class="field">
            <label for="G">Charge permanente G (kN) :</label>
            <input type="number" id="G" value="300" step="10" min="0" />
          </div>
          <div class="field">
            <label for="Q">Charge d'exploitation Q (kN) :</label>
            <input type="number" id="Q" value="100" step="10" min="0" />
          </div>
          <div class="field">
            <label for="poteau_rive">Type de poteau (Majoration Nu) :</label>
            <select id="poteau_rive">
              <option value="1.0">Poteau courant (Pas de majoration)</option>
              <option value="1.15">Poteau de rive principal (+15% : Plus de 2 poteaux de rive)</option>
              <option value="1.10">Poteau de rive secondaire (+10% : 1 poteau de rive)</option>
            </select>
          </div>
          <div class="field">
            <label for="l0">Longueur libre L0 (m) :</label>
            <input type="number" id="l0" value="3.00" step="0.10" min="0.10" />
          </div>
          <div class="field">
            <label for="liaison">Longueur de flambement Lf :</label>
            <select id="liaison">
              <option value="0.7">Bâtiment courant (Lf = 0.7 × L0)</option>
              <option value="1.0">Articulé - Articulé (Lf = 1.0 × L0)</option>
              <option value="2.0">Encastré - Libre (Lf = 2.0 × L0)</option>
              <option value="0.707">Encastré - Articulé (Lf = 0.707 × L0)</option>
            </select>
          </div>
        </div>

        <!-- Matériaux -->
        <div>
          <h3>🧪 Matériaux &amp; Application des charges</h3>
          <div class="field">
            <label for="fc28">fc28 (MPa) :</label>
            <input type="number" id="fc28" value="25" step="1" min="10" />
          </div>
          <div class="field">
            <label for="fe">fe (MPa) :</label>
            <input type="number" id="fe" value="500" step="10" min="200" />
          </div>
          <div class="field radio-group">
            <label>Application des charges :</label>
            <label><input type="radio" name="k_charge" value="1.0" checked /> Moitié des charges appliquée après 90j (α = α)</label>
            <label><input type="radio" name="k_charge" value="1.10" /> Moitié des charges appliquée avant 90j (α = α / 1.10)</label>
            <label><input type="radio" name="k_charge" value="1.20" /> Majeure partie des charges appliquée à j &lt; 28j (α = α / 1.20)</label>
          </div>
        </div>
      </div>
    </div>

    <!-- Charges et Lf -->
    <div class="card result-list">
      <h3>📌 Charges et longueur de flambement calculées :</h3>
      <p>• <strong>Combinaison de base Nu</strong> = 1.35G + 1.50Q = <strong id="out-nu-base">-</strong></p>
      <p>• <strong>Nu final (avec majoration éventuelle)</strong> = <strong id="out-nu-final">-</strong></p>
      <p>• <strong>Longueur de flambement Lf</strong> = <strong id="out-lf">-</strong></p>
    </div>

    <!-- 2. Élancement & Flambage -->
    <div class="card result-list">
      <h2>2. Élancement (λ) &amp; Coefficient de flambage (α)</h2>
      <p>• <strong>Élancement λ = <span id="out-lambda">-</span></strong></p>
      <div id="lambda-status"></div>
      <p id="alpha-line" class="hidden">• <strong>Coefficient de flambage α = <span id="out-alpha">-</span></strong></p>
    </div>

    <!-- Results Section (hidden if lambda > 70) -->
    <div id="results-wrapper">
      <!-- 3. Br & Ath -->
      <div class="card result-list">
        <h2>3. Section réduite (Br) &amp; Armatures théoriques (Ath)</h2>
        <p>• <strong>Br = <span id="out-br">-</span> m²</strong></p>
        <div id="ath-output"></div>
      </div>

      <!-- 4. Amin & Asc -->
      <div class="card result-list">
        <h2>4. Armatures minimales (Amin) &amp; Section retenue (Asc)</h2>
        <p>• <strong>A(4u)</strong> = <span id="out-a4u">-</span></p>
        <p>• <strong>A(0.2% B)</strong> = <span id="out-a02b">-</span></p>
        <p>• <strong>Amin = sup(A(4u) ; A(0.2% B)) = <span id="out-amin">-</span> cm²</strong></p>
        <p>• <strong>Asc = sup(Ath ; Amin) = <span id="out-asc">-</span> cm²</strong></p>
        <div id="asc-status"></div>
      </div>

      <!-- 5. Choix des armatures -->
      <div class="card">
        <h2>5. Choix des armatures</h2>
        <div class="grid-2">
          <div class="result-list">
            <h3>Armatures longitudinales</h3>
            <div class="field">
              <label for="phi_long">Diamètre des barres longitudinales (mm) :</label>
              <select id="phi_long">
                <option value="10">10</option>
                <option value="12" selected>12</option>
                <option value="14">14</option>
                <option value="16">16</option>
                <option value="20">20</option>
                <option value="25">25</option>
              </select>
            </div>
            <p>• <strong>Nombre de barres requis : <span id="out-nb-bars">-</span></strong></p>
            <p>• <strong>Section réelle mise en place A_réel = <span id="out-a-reel">-</span> cm²</strong></p>
          </div>

          <div class="result-list">
            <h3>Armatures transversales</h3>
            <p>• <strong>Diamètre des cadres Øt &gt; ØL,max / 3 = <span id="out-phi-t">-</span> mm</strong></p>
            <div id="out-esp" class="alert alert-info"></div>
          </div>
        </div>
      </div>
    </div>

    <footer>Adam Elhamim • Génie Civil (BAEL 91 révisé 99)</footer>
  </div>

  <script>
    function val(id) {
      return parseFloat(document.getElementById(id).value) || 0;
    }

    function calculate() {
      const shape = document.getElementById("shape").value;
      document.getElementById("rect-inputs").classList.toggle("hidden", shape !== "Rectangulaire");
      document.getElementById("circ-inputs").classList.toggle("hidden", shape !== "Circulaire");

      let a, b, d;
      if (shape === "Rectangulaire") {
        a = val("a");
        b = val("b");
        d = a;
      } else {
        d = val("d");
        a = d;
        b = d;
      }

      const G = val("G");
      const Q = val("Q");
      const maj = parseFloat(document.getElementById("poteau_rive").value);
      const l0 = val("l0");
      const k_lf = parseFloat(document.getElementById("liaison").value);
      const fc28 = val("fc28");
      const fe = val("fe");
      const k_charge = parseFloat(document.querySelector('input[name="k_charge"]:checked').value);

      // Calculs préliminaires
      const lf = k_lf * l0;
      const Nu_base = 1.35 * G + 1.50 * Q;
      const Nu_kN = Nu_base * maj;
      const Nu_MN = Nu_kN / 1000.0;

      document.getElementById("out-nu-base").textContent = `${Nu_base.toFixed(2)} kN`;
      document.getElementById("out-nu-final").textContent = `${Nu_kN.toFixed(2)} kN = ${Nu_MN.toFixed(4)} MN`;
      document.getElementById("out-lf").textContent = `${lf.toFixed(2)} m`;

      // Élancement
      let lambd, B, perimetre;
      if (shape === "Rectangulaire") {
        lambd = 2 * Math.sqrt(3) * (lf / a);
        B = a * b;
        perimetre = 2 * (a + b);
      } else {
        lambd = 4 * (lf / d);
        B = Math.PI * (d * d) / 4.0;
        perimetre = Math.PI * d;
      }

      document.getElementById("out-lambda").textContent = lambd.toFixed(2);
      const lambdaStatus = document.getElementById("lambda-status");
      const alphaLine = document.getElementById("alpha-line");
      const resultsWrapper = document.getElementById("results-wrapper");

      if (lambd > 70) {
        lambdaStatus.innerHTML = `<div class="alert alert-error">❌ <strong>λ &gt; 70</strong> : Pas de compression centrée pure -&gt; <strong>Flexion composée</strong> (augmenter la section du poteau).</div>`;
        alphaLine.classList.add("hidden");
        resultsWrapper.classList.add("hidden");
        return;
      }

      lambdaStatus.innerHTML = `<div class="alert alert-success">✅ <strong>λ ≤ 70</strong> : Pas de flambement excessif.</div>`;
      alphaLine.classList.remove("hidden");
      resultsWrapper.classList.remove("hidden");

      let alpha;
      if (lambd <= 50) {
        alpha = 0.85 / (1 + 0.2 * Math.pow(lambd / 35, 2));
      } else {
        alpha = 0.60 * Math.pow(50 / lambd, 2);
      }
      alpha = alpha / k_charge;
      document.getElementById("out-alpha").textContent = alpha.toFixed(4);

      // Br & Ath
      let Br;
      if (shape === "Rectangulaire") {
        Br = (a - 0.02) * (b - 0.02);
      } else {
        Br = Math.PI * Math.pow(d - 0.02, 2) / 4.0;
      }
      document.getElementById("out-br").textContent = Br.toFixed(4);

      const gamma_b = 1.5;
      const gamma_s = 1.15;
      const fbu = fc28 / (0.9 * gamma_b);

      const term1 = Nu_MN / alpha;
      const term2 = Br * fbu;
      const Ath_m2 = (term1 - term2) * (gamma_s / fe);
      let Ath_cm2 = Ath_m2 * 10000.0;

      const athOutput = document.getElementById("ath-output");
      if (Ath_cm2 < 0) {
        Ath_cm2 = 0.0;
        athOutput.innerHTML = `<div class="alert alert-info">💡 <strong>Ath ≤ 0</strong> : Le béton seul suffit à reprendre l'effort normal sans armatures théoriques.</div>`;
      } else {
        athOutput.innerHTML = `<p>• <strong>Ath calculée = ${Ath_cm2.toFixed(2)} cm²</strong></p>`;
      }

      // Amin & Asc
      const A_4u = 4.0 * perimetre;
      const A_02B = (0.2 * (B * 10000.0)) / 100.0;
      const Amin_cm2 = Math.max(A_4u, A_02B);
      const Asc_cm2 = Math.max(Ath_cm2, Amin_cm2);
      const A_max_cm2 = (5.0 * (B * 10000.0)) / 100.0;

      document.getElementById("out-a4u").textContent = `4 × ${perimetre.toFixed(2)} m = ${A_4u.toFixed(2)} cm²`;
      document.getElementById("out-a02b").textContent = `0.2 × ${(B * 10000).toFixed(1)} / 100 = ${A_02B.toFixed(2)} cm²`;
      document.getElementById("out-amin").textContent = Amin_cm2.toFixed(2);
      document.getElementById("out-asc").textContent = Asc_cm2.toFixed(2);

      const ascStatus = document.getElementById("asc-status");
      if (Asc_cm2 < A_02B || Asc_cm2 > A_max_cm2) {
        ascStatus.innerHTML = `<div class="alert alert-error">⚠️ <strong>Attention :</strong> Le ferraillage est hors limites (doit être compris entre ${A_02B.toFixed(2)} cm² et ${A_max_cm2.toFixed(2)} cm²).</div>`;
      } else {
        ascStatus.innerHTML = `<div class="alert alert-success">✅ <strong>Condition vérifiée :</strong> 0.2% B ≤ Asc ≤ 5% B (${A_02B.toFixed(2)} cm² ≤ ${Asc_cm2.toFixed(2)} cm² ≤ ${A_max_cm2.toFixed(2)} cm²)</div>`;
      }

      // Choix des armatures
      const phi_long = parseInt(document.getElementById("phi_long").value, 10);
      const sec_unitaire = Math.PI * Math.pow(phi_long / 10.0, 2) / 4.0;
      const nb_bars = Math.ceil(Asc_cm2 / sec_unitaire);
      const nb_bars_final = Math.max(4, nb_bars);
      const A_reel = nb_bars_final * sec_unitaire;

      document.getElementById("out-nb-bars").textContent = `${nb_bars_final} HA ${phi_long}`;
      document.getElementById("out-a-reel").textContent = A_reel.toFixed(2);

      const phi_t_min = phi_long / 3.0;
      document.getElementById("out-phi-t").textContent = phi_t_min.toFixed(2);

      const a_cm = a * 100.0;
      const t_max1 = 15 * (phi_long / 10.0);
      const t_max2 = 40.0;
      const t_max3 = a_cm + 10.0;
      const t_opt = Math.min(t_max1, t_max2, t_max3);

      document.getElementById("out-esp").innerHTML = `• <strong>Espacement des cadres (t) :</strong><br>t &lt; min(15 ØL ; 40 cm ; a + 10 cm)<br><strong>t ≤ ${t_opt.toFixed(1)} cm</strong>`;
    }

    document.querySelectorAll("input, select").forEach((el) => {
      el.addEventListener("input", calculate);
      el.addEventListener("change", calculate);
    });

    calculate();
  </script>
</body>
</html>
