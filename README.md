<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MÉTODO 50/30/20 PARA ESTUDIANTES</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        /* Reset básico para evitar desbordamientos en móviles */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background: #050505;
            color: #9ff;
            line-height: 1.5;
            padding: 10px;
        }

        .container {
            max-width: 600px; /* Ideal para lectura y pantallas móviles */
            margin: auto;
            padding: 10px;
        }

        h1 {
            text-align: center;
            color: #0ff;
            text-shadow: 0 0 12px #0ff;
            font-size: 1.8rem;
            margin: 15px 0;
        }

        h2 {
            color: #0ff;
            font-size: 1.3rem;
            margin-top: 15px;
            margin-bottom: 8px;
            border-bottom: 1px solid #0ff3;
            padding-bottom: 5px;
        }

        .card {
            background: #111;
            border: 1px solid #0ff;
            border-radius: 12px;
            padding: 20px;
            margin: 16px 0;
            box-shadow: 0 0 15px #0ff4;
        }

        label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
            font-size: 1.1rem;
        }

        input {
            width: 100%;
            padding: 12px;
            font-size: 18px;
            background: #000;
            color: #0ff;
            border: 1px solid #0ff;
            border-radius: 8px;
            margin-bottom: 12px;
            /* Mejora la experiencia en iOS */
            -webkit-appearance: none; 
        }

        /* Contenedor para botones en una sola línea o adaptables */
        .btn-group {
            display: flex;
            gap: 10px;
        }

        button {
            flex: 1;
            padding: 14px; /* Más alto para facilitar el toque digital */
            font-size: 16px;
            border: none;
            border-radius: 8px;
            background: #0ff;
            color: #000;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 0 12px #0ff;
            transition: transform 0.1s ease;
            /* Evita retraso de clic en algunos móviles */
            touch-action: manipulation; 
        }

        button.btn-clear {
            background: #222;
            color: #0ff;
            border: 1px solid #0ff;
            box-shadow: none;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 5px;
        }

        td, th {
            border: 1px solid #0ff3;
            padding: 12px 10px;
            text-align: left;
        }

        th {
            background: #0ff2;
            color: #0ff;
        }

        td:last-child, th:last-child {
            text-align: right;
            font-weight: bold;
        }

        /* Contenedor controlado para que el gráfico no explote en tamaño */
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 300px;
            margin: auto;
        }

        ul, ol {
            padding-left: 20px;
            margin-bottom: 10px;
        }

        li {
            margin-bottom: 6px;
        }

        p {
            margin-bottom: 10px;
        }
    </style>
</head>
<body>
<div class="container">
    <h1>Método 50/30/20</h1>
    
    <div class="card">
        <label for="ingreso">Ingreso mensual</label>
        <input id="ingreso" type="number" inputmode="numeric" pattern="[0-9]*" placeholder="Ej: 500000">
        <div class="btn-group">
            <button onclick="calc()">Calcular</button>
            <button class="btn-clear" onclick="limpiar()">Limpiar</button>
        </div>
    </div>

    <div class="card">
        <table>
            <thead>
                <tr><th>CONCEPTO</th><th>MONTO</th></tr>
            </thead>
            <tbody>
                <tr><td>50% Necesidades</td><td id="n">$0</td></tr>
                <tr><td>30% Deseos</td><td id="d">$0</td></tr>
                <tr><td>20% Ahorro</td><td id="a">$0</td></tr>
            </tbody>
        </table>
    </div>

    <div class="card">
        <div class="chart-container">
            <canvas id="graf"></canvas>
        </div>
    </div>

    <div class="card">
        <h2>Fórmulas</h2>
        <p><strong>Necesidades:</strong> Ingreso × 0,50</p>
        <p><strong>Deseos:</strong> Ingreso × 0,30</p>
        <p><strong>Ahorro:</strong> Ingreso × 0,20</p>
        
        <h2>Procedimiento</h2>
        <ol>
            <li>Ingresar el ingreso mensual.</li>
            <li>Multiplicar por 0,50; 0,30 y 0,20.</li>
            <li>Asignar cada resultado a su categoría.</li>
        </ol>
        
        <h2>Interpretación</h2>
        <p>El método ayuda a mantener equilibrio entre gastos esenciales, gastos personales y ahorro.</p>
        
        <h2>Recomendaciones</h2>
        <ul>
            <li>Priorice las necesidades.</li>
            <li>Evite sobrepasar el 30% en deseos.</li>
            <li>Mantenga el hábito de ahorrar al menos el 20%.</li>
        </ul>
    </div>
</div>

<script>
let ch;

function fmt(x){
    return new Intl.NumberFormat('es-CL',{style:'currency',currency:'CLP',maximumFractionDigits:0}).format(x);
}

function calc(){
    let i = Number(document.getElementById('ingreso').value);
    if(i <= 0 || isNaN(i)){
        alert('Por favor, ingrese un valor válido.');
        return;
    }
    
    let n = i * .5, d = i * .3, a = i * .2;
    document.getElementById('n').textContent = fmt(n);
    document.getElementById('d').textContent = fmt(d);
    document.getElementById('a').textContent = fmt(a);
    
    if(ch) ch.destroy();
    
    // Configuración móvil y estética del gráfico
    ch = new Chart(document.getElementById('graf'), {
        type: 'pie',
        data: {
            labels: ['Necesidades', 'Deseos', 'Ahorro'],
            datasets: [{
                data: [n, d, a],
                backgroundColor: ['#00ffcc', '#ff007f', '#00bfff'], // Colores Neón personalizados
                borderWidth: 1,
                borderColor: '#111'
            }]
        },
        options: {
            responsive: true,
            maintainAspectRatio: true,
            plugins: {
                legend: {
                    position: 'bottom',
                    labels: { color: '#9ff', font: { size: 12 } }
                }
            }
        }
    });
}

function limpiar(){
    document.getElementById('ingreso').value = '';
    ['n','d','a'].forEach((id) => document.getElementById(id).textContent = '$0');
    if(ch){
        ch.destroy(); 
        ch = null;
    }
}
</script>
</body>
</html>
