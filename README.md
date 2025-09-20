<!doctype html>
<html lang="es">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Problema de Flujo de Volumen</title>
    <script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
    <script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
    <style>
        :root{--bg:#f6f9fc;--card:#ffffff;--accent:#0b6fab}
        body{font-family:Inter, system-ui, Arial, sans-serif;background:var(--bg);color:#0b2240;margin:24px}
        .card{background:var(--card);border-radius:12px;box-shadow:0 6px 18px rgba(10,20,40,0.08);padding:20px;max-width:820px;margin:0 auto}
        h1{font-size:20px;margin:0 0 12px}
        p{margin:6px 0}
        .line{margin:10px 0}
        button{background:var(--accent);color:white;border:0;padding:10px 12px;border-radius:8px;cursor:pointer;margin-top:15px}
        .resultado{font-weight:bold;color:var(--accent);margin-top:10px}
    </style>
</head>
<body>
    <div class="card">
        <h1>Rapidez del flujo de volumen</h1>
        <p><strong>Problema:</strong> Determine la rapidez del flujo de volumen máxima permisible en L/min que puede presentarse en un tubo de acero estándar con diámetro exterior de <strong>32 mm</strong> y espesor de pared de <strong>1.5 mm</strong> si la velocidad máxima debe ser de <strong>3.0 m/s</strong>.</p>
        
        <div id="solution"></div>
        <button id="nextBtn">Mostrar siguiente paso</button>
    </div>

    <script>
        const pasos = [
            {tipo:"intro", texto:"1) Calcular el radio interior del tubo:"},
            {tipo:"eq", linea:0, partes:["D_{int} = D_{ext} - 2 \\times \\text{espesor} = 32 - 2(1.5) = 29 \\, mm"]},
            {tipo:"add", linea:0, texto:"= 0.029 \\, m"},
            {tipo:"add", linea:0, texto:"\\Rightarrow r = \\frac{D_{int}}{2} = \\frac{0.029}{2} = 0.0145 \\, m"},

            {tipo:"intro", texto:"2) Calcular el área de la sección transversal (A):"},
            {tipo:"eq", linea:1, partes:["A = \\pi r^2 = \\pi (0.0145)^2"]},
            {tipo:"add", linea:1, texto:"= 6.605 \\times 10^{-4} \\, m^2"},

            {tipo:"intro", texto:"3) Calcular el flujo de volumen (Q) en m³/s:"},
            {tipo:"eq", linea:2, partes:["Q = A \\times v = (6.605 \\times 10^{-4} \\, m^2) \\times (3.0 \\, m/s)"]},
            {tipo:"add", linea:2, texto:"= 1.982 \\times 10^{-3} \\, m^3/s"},

            {tipo:"intro", texto:"4) Convertir el flujo de volumen a L/min:"},
            {tipo:"eq", linea:3, partes:["Q_{L/min} = (1.982 \\times 10^{-3} \\, \\frac{m^3}{s}) \\times (\\frac{1000 \\, L}{1 \\, m^3}) \\times (\\frac{60 \\, s}{1 \\, min})"]},
            {tipo:"add", linea:3, texto:"= 119 \\, L/min"},
        ];

        const contenedor = document.getElementById('solution');
        const lineas = [];
        let pasoActual = 0;

        document.getElementById('nextBtn').addEventListener('click', () => {
            if(pasoActual >= pasos.length){
                const resultado = document.createElement('p');
                resultado.className = 'resultado';
                resultado.innerHTML = "El flujo máximo permitido es de <strong>119 L/min</strong>.";
                contenedor.appendChild(resultado);
                document.getElementById('nextBtn').style.display = 'none';
                return;
            }
            const paso = pasos[pasoActual];

            if(paso.tipo === "intro"){
                const p = document.createElement('p');
                p.className = 'line';
                p.textContent = paso.texto;
                contenedor.appendChild(p);
            } else if(paso.tipo === "eq"){
                const p = document.createElement('p');
                p.className = 'line eq';
                p.dataset.linea = paso.linea;
                p.innerHTML = `\\[ ${paso.partes.join(' ')} \\]`;
                contenedor.appendChild(p);
                lineas[paso.linea] = {elemento: p, partes:[...paso.partes]};
            } else if(paso.tipo === "add"){
                const linea = lineas[paso.linea];
                if (linea) { // Verifica si la línea existe antes de agregarle partes
                    linea.partes.push(paso.texto);
                    linea.elemento.innerHTML = `\\[ ${linea.partes.join(' ')} \\]`;
                }
            }

            MathJax.typesetPromise();
            pasoActual++;
        });
    </script>
</body>
</html>
