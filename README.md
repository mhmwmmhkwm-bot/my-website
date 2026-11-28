<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>OTP Holo Foil</title>
  <style>
    * { box-sizing: border-box; font-family: system-ui, sans-serif; }
    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: #090a0f;
      color: #f3f4f6;
    }
    .ohf-root {
      text-align: center;
      padding: 2rem;
    }
    .ohf-sub {
      font-size: 0.75rem;
      letter-spacing: 0.22em;
      color: #9ca3af;
      margin-bottom: 0.4rem;
    }
    h2 {
      margin: 0 0 1.5rem;
      font-weight: 600;
    }
    .ohf-stage {
      position: relative;
      display: inline-block;
    }
    .ohf-row {
      display: flex;
      gap: 10px;
    }
    .ohf-cell {
      --mx: 50%;
      --my: 50%;
      width: 48px;
      height: 58px;
      border-radius: 12px;
      background:
        radial-gradient(120px circle at var(--mx) var(--my), rgba(125, 211, 252, 0.28), rgba(192, 132, 252, 0.14) 45%, transparent 75%),
        #12141c;
      border: 1px solid rgba(255, 255, 255, 0.12);
      display: grid;
      place-items: center;
      font-size: 1.35rem;
      font-weight: 700;
      transition: transform 0.15s ease, border-color 0.2s ease;
    }
    .ohf-cell.active {
      border-color: rgba(125, 211, 252, 0.8);
      transform: translateY(-2px);
    }
    .ohf-input {
      position: absolute;
      inset: 0;
      opacity: 0;
      cursor: text;
    }
    .ohf-hint {
      margin-top: 1.1rem;
      font-size: 0.78rem;
      letter-spacing: 0.14em;
      color: #6b7280;
    }
    .ohf-status {
      margin-top: 0.6rem;
      font-size: 0.85rem;
      color: #34d399;
      min-height: 1.2em;
    }
  </style>
</head>
<body>
  <div class="ohf-root">
    <div class="ohf-sub">TWO-STEP VERIFICATION</div>
    <h2>Enter your passkey</h2>

    <div class="ohf-stage">
      <div class="ohf-row" id="row"></div>
      <input class="ohf-input" id="otp" type="text" inputmode="numeric" maxlength="6" autocomplete="one-time-code" aria-label="6-digit code" />
    </div>

    <div class="ohf-hint">TRY 274906</div>
    <div class="ohf-status" id="status"></div>
  </div>

  <script>
    (function () {
      const root = document.querySelector(".ohf-root");
      if (!root) return;

      const input = root.querySelector("#otp");
      const row = root.querySelector("#row");
      const status = root.querySelector("#status");
      const length = 6;

      for (let i = 0; i < length; i++) {
        const cell = document.createElement("div");
        cell.className = "ohf-cell";
        row.appendChild(cell);
      }

      const cells = Array.from(row.querySelectorAll(".ohf-cell"));

      function render() {
        const val = input.value.replace(/\D/g, "").slice(0, length);
        input.value = val;

        cells.forEach((cell, idx) => {
          cell.textContent = val[idx] || "";
          cell.classList.toggle("active", idx === Math.min(val.length, length - 1) && document.activeElement === input);
        });

        status.textContent = val.length === length ? `Entered code: ${val}` : "";
      }

      input.addEventListener("input", render);
      input.addEventListener("focus", render);
      input.addEventListener("blur", render);

      cells.forEach((cell) => {
        cell.addEventListener("mousemove", (e) => {
          const rect = cell.getBoundingClientRect();
          const x = ((e.clientX - rect.left) / rect.width) * 100;
          const y = ((e.clientY - rect.top) / rect.height) * 100;
          cell.style.setProperty("--mx", `${x}%`);
          cell.style.setProperty("--my", `${y}%`);
        });
      });

      render();
    })();
  </script>
</body>
</html>
Keyboard interrupt received, exiting.

