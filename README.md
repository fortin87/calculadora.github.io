# calculadora.github.io
calculadora de cuotas nave
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Calculadora de pago con tarjeta — Dale Mono</title>
  <style>
    :root {
      --navy: #073451;
      --petrol: #086487;
      --glacier: #9BD4DF;
      --cream: #FFF9ED;
      --orange: #F79442;
      --ink: #0f2533;
      --muted: #4b6575;
      --border: #d5e4ea;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--cream);
      color: var(--ink);
      padding: 24px 16px;
    }

    .wrap {
      max-width: 780px;
      margin: 0 auto;
      background: #ffffff;
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
      box-shadow: 0 10px 30px rgba(7, 52, 81, 0.08);
    }

    header {
      background: linear-gradient(135deg, var(--navy), var(--petrol));
      color: var(--cream);
      padding: 22px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    header h1 {
      margin: 0;
      font-size: 1.35rem;
      letter-spacing: 0.02em;
      text-transform: lowercase;
    }

    header span {
      background: var(--orange);
      color: var(--navy);
      font-weight: 700;
      font-size: 0.8rem;
      padding: 5px 10px;
      border-radius: 999px;
    }

    .content {
      padding: 24px;
      display: grid;
      gap: 20px;
    }

    .form-grid {
      display: grid;
      grid-template-columns: 1.4fr 1fr;
      gap: 14px;
    }

    @media (max-width: 600px) {
      .form-grid { grid-template-columns: 1fr; }
    }

    label {
      display: flex;
      flex-direction: column;
      gap: 6px;
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--navy);
    }

    input {
      height: 44px;
      padding: 0 12px;
      border: 1.5px solid var(--border);
      border-radius: 8px;
      font-size: 1rem;
      color: var(--ink);
      background: #fcfefe;
    }

    input:focus {
      outline: none;
      border-color: var(--petrol);
    }

    .summary {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }

    .kpi {
      background: var(--cream);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 14px;
    }

    .kpi small {
      display: block;
      color: var(--muted);
      font-size: 0.8rem;
    }

    .kpi strong {
      font-size: 1.2rem;
      color: var(--navy);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.94rem;
    }

    th, td {
      padding: 11px 12px;
      border-bottom: 1px solid var(--border);
      text-align: left;
    }

    th {
      background: #f2f8fa;
      color: var(--navy);
      font-weight: 700;
    }

    .actions {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    button {
      border: none;
      border-radius: 8px;
      padding: 11px 16px;
      font-weight: 700;
      cursor: pointer;
      font-size: 0.92rem;
    }

    .btn-primary {
      background: var(--navy);
      color: var(--cream);
    }

    .btn-secondary {
      background: var(--glacier);
      color: var(--navy);
    }

    .note {
      font-size: 0.83rem;
      color: var(--muted);
      line-height: 1.45;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <h1>calculadora de pago con tarjeta</h1>
      <span>Dale Mono · Base +5,5 %</span>
    </header>

    <div class="content">
      <div class="form-grid">
        <label>
          Artículo / producto
          <input id="itemInput" type="text" placeholder="Ej. La Sportiva G2 Evo / Encargo" />
        </label>
        <label>
          Monto efectivo o transferencia ($)
          <input id="baseInput" type="number" min="0" step="100" value="0" />
        </label>
      </div>

      <div class="summary">
        <div class="kpi">
          <small>Efectivo / transferencia (sin recargo)</small>
          <strong id="cashDisplay">$0</strong>
        </div>
        <div class="kpi">
          <small>Base con comisión 5,5 % (débito / 1 pago ref.)</small>
          <strong id="baseFeeDisplay">$0</strong>
        </div>
      </div>

      <div style="overflow-x:auto;">
        <table>
          <thead>
            <tr>
              <th>Plan</th>
              <th>Recargo s/ base 5,5 %</th>
              <th>Valor cuota</th>
              <th>Total tarjeta</th>
            </tr>
          </thead>
          <tbody id="installmentsBody"></tbody>
        </table>
      </div>

      <div class="actions">
        <button class="btn-primary" id="downloadBtn" type="button">Descargar imagen de cotización (PNG)</button>
        <button class="btn-secondary" id="resetBtn" type="button">Limpiar (0)</button>
      </div>

      <p class="note">
        El monto ingresado corresponde al precio de contado (efectivo o transferencia). Primero se suma la comisión base del 5,5 % y luego se aplica el coeficiente CFT de cada plan.
      </p>
    </div>
  </div>

  <script>
    const BASE_FEE = 0.055;
    const PLANS = [
      { cuotas: 1, label: "1 pago", rate: 0.0 },
      { cuotas: 2, label: "2 cuotas", rate: 0.0722 },
      { cuotas: 3, label: "3 cuotas", rate: 0.0764 },
      { cuotas: 6, label: "6 cuotas", rate: 0.1389 },
      { cuotas: 9, label: "9 cuotas", rate: 0.2976 },
      { cuotas: 12, label: "12 cuotas", rate: 0.4024 }
    ];

    const itemInput = document.getElementById("itemInput");
    const baseInput = document.getElementById("baseInput");
    const cashDisplay = document.getElementById("cashDisplay");
    const baseFeeDisplay = document.getElementById("baseFeeDisplay");
    const bodyEl = document.getElementById("installmentsBody");

    const fmt = (n) =>
      new Intl.NumberFormat("es-AR", {
        style: "currency",
        currency: "ARS",
        maximumFractionDigits: 0
      }).format(Math.round(n));

    function getRows() {
      const cash = Math.max(0, Number(baseInput.value) || 0);
      const withBase = cash * (1 + BASE_FEE);
      return {
        item: (itemInput.value || "Consulta de precios").trim(),
        cash,
        withBase,
        rows: PLANS.map((p) => {
          const total = withBase * (1 + p.rate);
          return { ...p, total, cuota: total / p.cuotas };
        })
      };
    }

    function render() {
      const { cash, withBase, rows } = getRows();
      cashDisplay.textContent = fmt(cash);
      baseFeeDisplay.textContent = fmt(withBase);

      bodyEl.innerHTML = rows
        .map(
          (r) => `
          <tr>
            <td><strong>${r.label}</strong></td>
            <td>${(r.rate * 100).toFixed(2).replace(".", ",")}%</td>
            <td><strong>${fmt(r.cuota)}</strong></td>
            <td>${fmt(r.total)}</td>
          </tr>
        `
        )
        .join("");
    }

    function exportImage() {
      const data = getRows();
      const canvas = document.createElement("canvas");
      canvas.width = 900;
      canvas.height = 640;
      const ctx = canvas.getContext("2d");

      ctx.fillStyle = "#FFF9ED";
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.fillStyle = "#073451";
      ctx.fillRect(0, 0, canvas.width, 96);

      ctx.fillStyle = "#FFF9ED";
      ctx.font = "700 30px system-ui, sans-serif";
      ctx.fillText("DALE MONO · COTIZACIÓN EN CUOTAS", 36, 58);

      ctx.fillStyle = "#086487";
      ctx.font = "600 22px system-ui, sans-serif";
      ctx.fillText(`Artículo: ${data.item}`, 36, 142);

      ctx.fillStyle = "#073451";
      ctx.font = "700 20px system-ui, sans-serif";
      ctx.fillText(`Efectivo / transf.: ${fmt(data.cash)}`, 36, 182);
      ctx.fillText(`Base c/ 5,5%: ${fmt(data.withBase)}`, 440, 182);

      let y = 240;
      ctx.font = "700 18px system-ui, sans-serif";
      ctx.fillStyle = "#073451";
      ctx.fillText("Plan", 36, y);
      ctx.fillText("Recargo", 240, y);
      ctx.fillText("Cuota", 450, y);
      ctx.fillText("Total", 680, y);

      y += 16;
      ctx.strokeStyle = "#9BD4DF";
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(36, y);
      ctx.lineTo(864, y);
      ctx.stroke();

      ctx.font = "500 20px system-ui, sans-serif";
      data.rows.forEach((r) => {
        y += 52;
        ctx.fillStyle = "#0f2533";
        ctx.fillText(r.label, 36, y);
        ctx.fillText(`${(r.rate * 100).toFixed(2)}%`, 240, y);
        ctx.fillStyle = "#073451";
        ctx.fillText(fmt(r.cuota), 450, y);
        ctx.fillText(fmt(r.total), 680, y);
      });

      ctx.fillStyle = "#4b6575";
      ctx.font = "500 16px system-ui, sans-serif";
      ctx.fillText("Incluye comisión base 5,5% + coeficientes CFT informados.", 36, 606);

      const link = document.createElement("a");
      link.download = "cotizacion-dale-mono.png";
      link.href = canvas.toDataURL("image/png");
      link.click();
    }

    itemInput.addEventListener("input", render);
    baseInput.addEventListener("input", render);
    document.getElementById("downloadBtn").addEventListener("click", exportImage);
    document.getElementById("resetBtn").addEventListener("click", () => {
      itemInput.value = "";
      baseInput.value = "0";
      render();
    });

    render();
  </script>
</body>
</html>
