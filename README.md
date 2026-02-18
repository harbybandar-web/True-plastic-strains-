<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Advanced Plasticity Simulator - Visual Feedback</title>
    <style>
        :root { --primary: #1a365d; --accent: #3182ce; --bg: #f7fafc; --success: #27ae60; --danger: #e74c3c; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: var(--bg); color: #2d3748; padding: 20px; }
        .container { max-width: 1100px; margin: auto; background: white; padding: 35px; border-radius: 16px; box-shadow: 0 20px 25px rgba(0,0,0,0.1); }
        h1 { text-align: center; color: var(--primary); margin-bottom: 25px; border-bottom: 2px solid #e2e8f0; padding-bottom: 15px; }
        
        .grid-layout { display: grid; grid-template-columns: 380px 1fr; gap: 40px; }
        .controls-panel { background: #edf2f7; padding: 25px; border-radius: 12px; border: 1px solid #e2e8f0; }
        .input-group { margin-bottom: 15px; }
        label { display: block; font-weight: 700; margin-bottom: 5px; font-size: 0.85rem; color: #4a5568; }
        select, input { width: 100%; padding: 10px; border: 1px solid #cbd5e0; border-radius: 6px; font-size: 1rem; box-sizing: border-box; }
        .mat-info { font-size: 0.85rem; color: #2b6cb0; margin-top: 5px; font-weight: 600; }

        .eqn-display { background: #2d3748; color: #edf2f7; padding: 15px; border-radius: 8px; font-family: 'Courier New', monospace; margin-top: 20px; font-size: 0.85rem; }
        .eqn-line { margin-bottom: 8px; border-bottom: 1px solid #4a5568; padding-bottom: 4px; }
        .highlight { color: #63b3ed; }

        .viz-panel { display: flex; flex-direction: column; align-items: center; justify-content: space-between; }
        .cube-wrapper { perspective: 1000px; height: 300px; width: 100%; display: flex; align-items: center; justify-content: center; position: relative; }
        .cube { position: relative; width: 100px; height: 100px; transform-style: preserve-3d; transform: rotateX(-22deg) rotateY(35deg); transition: transform 0.2s ease-out; }
        .face { position: absolute; width: 100px; height: 100px; border: 2px solid var(--primary); background: rgba(49, 130, 206, 0.2); display: flex; align-items: center; justify-content: center; font-weight: bold; font-size: 12px; }
        .front  { transform: rotateY(0deg) translateZ(50px); }
        .back   { transform: rotateY(180deg) translateZ(50px); }
        .right  { transform: rotateY(90deg) translateZ(50px); }
        .left   { transform: rotateY(-90deg) translateZ(50px); }
        .top    { transform: rotateX(90deg) translateZ(50px); }
        .bottom { transform: rotateX(-90deg) translateZ(50px); }

        .strain-cards { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; width: 100%; margin-top: 20px; }
        .strain-card { padding: 15px; border-radius: 8px; text-align: center; color: white; font-weight: bold; transition: 0.3s; background: #94a3b8; }
        .strain-card.extension { background: var(--success); box-shadow: 0 4px 10px rgba(39, 174, 96, 0.3); }
        .strain-card.contraction { background: var(--danger); box-shadow: 0 4px 10px rgba(231, 76, 60, 0.3); }
        .strain-label { display: block; font-size: 0.75rem; opacity: 0.9; margin-bottom: 5px; }

        .vol-check { width: 100%; margin-top: 20px; padding: 12px; background: #1a202c; color: #fff; border-radius: 8px; text-align: center; font-size: 0.9rem; border: 2px solid #4a5568; }
    </style>
</head>
<body>

<div class="container">
    <h1>Material Plasticity & Flow Analysis</h1>
    
    <div class="grid-layout">
        <div class="controls-panel">
            <div class="input-group">
                <label>Material Library (Fig 5.2)</label>
                <select id="mat" onchange="updateMatDisplay(); calculate();">
                    <option value="0.261,77100">0.05% Carbon Rimmed (Annealed)</option>
                    <option value="0.234,73100">0.05% Carbon Killed (Annealed)</option>
                    <option value="0.284,75500">Decarburized Killed (Annealed)</option>
                    <option value="0.156,93330">0.05/0.07% Phosphorus (Annealed)</option>
                    <option value="0.118,169400">SAE 4130 Steel (Annealed)</option>
                    <option value="0.156,154500">SAE 4130 Steel (Normalized)</option>
                    <option value="0.229,143000" selected>Type 430 Stainless (Annealed)</option>
                    <option value="0.211,55900">Alcoa 24-S Aluminum (Annealed)</option>
                    <option value="0.211,48450">Reynolds R-301 Aluminum (Annealed)</option>
                </select>
                <div id="matConst" class="mat-info">n = 0.229 | k = 143,000 psi</div>
            </div>

            <div class="input-group"><label>σ'x (psi)</label><input type="number" id="sx" value="15000" oninput="calculate()"></div>
            <div class="input-group"><label>σ'y (psi)</label><input type="number" id="sy" value="35000" oninput="calculate()"></div>
            <div class="input-group"><label>σ'z (psi)</label><input type="number" id="sz" value="75000" oninput="calculate()"></div>

            <div class="eqn-display">
                <div class="eqn-line">C<sub>i</sub> (Eq 5-79) = <span id="valCi" class="highlight">--</span></div>
                <div class="eqn-line">δ<sub>1</sub> = (2C<sub>i</sub>/3)[σ'x - 0.5(σ'y+σ'z)] = <span id="valD1" class="highlight">--</span></div>
                <div class="eqn-line">δ<sub>2</sub> = (2C<sub>i</sub>/3)[σ'y - 0.5(σ'x+σ'z)] = <span id="valD2" class="highlight">--</span></div>
                <div class="eqn-line">δ<sub>3</sub> = (2C<sub>i</sub>/3)[σ'z - 0.5(σ'x+σ'y)] = <span id="valD3" class="highlight">--</span></div>
            </div>
        </div>

        <div class="viz-panel">
            <div class="cube-wrapper">
                <div class="cube" id="cube">
                    <div class="face front">Y-Axis</div><div class="face back"></div>
                    <div class="face right">X-Axis</div><div class="face left"></div>
                    <div class="face top">Z-Axis</div><div class="face bottom"></div>
                </div>
            </div>
            
            <div class="strain-cards">
                <div class="strain-card" id="cardX"><span class="strain-label">δ<sub>x</sub> (Strain)</span><span id="txtX">0.000</span></div>
                <div class="strain-card" id="cardY"><span class="strain-label">δ<sub>y</sub> (Strain)</span><span id="txtY">0.000</span></div>
                <div class="strain-card" id="cardZ"><span class="strain-label">δ<sub>z</sub> (Strain)</span><span id="txtZ">0.000</span></div>
            </div>

            <div class="vol-check">
                Σδ (Volumetric Sum) = <span id="sumVal" style="color: #63b3ed;">0.0000</span>
            </div>
        </div>
    </div>
</div>

<script>
function updateMatDisplay() {
    const [n, k] = document.getElementById('mat').value.split(',').map(Number);
    document.getElementById('matConst').innerText = `n = ${n} | k = ${k.toLocaleString()} psi`;
}

function calculate() {
    const [n, k] = document.getElementById('mat').value.split(',').map(Number);
    const s1 = parseFloat(document.getElementById('sx').value) || 0;
    const s2 = parseFloat(document.getElementById('sy').value) || 0;
    const s3 = parseFloat(document.getElementById('sz').value) || 0;

    // Plasticity Constant Ci
    const term1 = Math.pow(2, (-1 - n) / (2 * n));
    const term2 = Math.pow(1 / k, 1 / n);
    const stressSum = Math.pow(s1-s2, 2) + Math.pow(s2-s3, 2) + Math.pow(s3-s1, 2);
    const Ci = 3 * term1 * term2 * Math.pow(stressSum, (1 - n) / (2 * n));

    const f = (2 * Ci) / 3;
    const d1 = f * (s1 - 0.5 * (s2 + s3));
    const d2 = f * (s2 - 0.5 * (s1 + s3));
    const d3 = f * (s3 - 0.5 * (s1 + s2));

    // Update Eqn Display
    document.getElementById('valCi').innerText = Ci.toExponential(3);
    document.getElementById('valD1').innerText = d1.toFixed(5);
    document.getElementById('valD2').innerText = d2.toFixed(5);
    document.getElementById('valD3').innerText = d3.toFixed(5);

    // Update Strain Cards & Text
    updateStrainUI('cardX', 'txtX', d1);
    updateStrainUI('cardY', 'txtY', d2);
    updateStrainUI('cardZ', 'txtZ', d3);
    
    document.getElementById('sumVal').innerText = (d1 + d2 + d3).toFixed(8);

    // Visual Cube Scaling (Amplify strain x10 for clear visual)
    const cube = document.getElementById('cube');
    cube.style.transform = `rotateX(-22deg) rotateY(35deg) scale3d(${1+d1*10}, ${1+d3*10}, ${1+d2*10})`;
}

function updateStrainUI(cardId, textId, val) {
    const card = document.getElementById(cardId);
    document.getElementById(textId).innerText = val.toFixed(5);
    card.classList.remove('extension', 'contraction');
    if (val > 0.00001) card.classList.add('extension');
    else if (val < -0.00001) card.classList.add('contraction');
}

updateMatDisplay();
calculate();
</script>
</body>
</html>
