/**
 * Calculator App — React Single-File Component
 * 
 * Architecture:
 *  - Frontend: React (hooks-based, no props required)
 *  - Backend simulation: Express-style evaluator function (mirroring a Node/Express API)
 *  - Design: Industrial glass-morphism with warm amber accent on deep charcoal
 * 
 * Folder structure (if separating frontend + backend):
 * 
 *  /calculator-app
 *  ├── /client                  ← React frontend
 *  │   ├── src/
 *  │   │   ├── App.jsx
 *  │   │   ├── components/
 *  │   │   │   ├── Calculator.jsx
 *  │   │   │   ├── Display.jsx
 *  │   │   │   └── Button.jsx
 *  │   │   └── index.jsx
 *  │   └── package.json
 *  └── /server                  ← Node.js / Express backend
 *      ├── index.js             ← Express server entry point
 *      ├── routes/
 *      │   └── calculate.js     ← POST /api/calculate route
 *      └── package.json
 * 
 * Backend API (Node/Express) — POST /api/calculate
 *   Request:  { "a": 10, "operator": "+", "b": 5 }
 *   Response: { "result": 15 }  |  { "error": "Division by zero" }
 */

import { useState, useCallback, useEffect } from "react";

/* ─────────────────────────────────────────────
   BACKEND LOGIC  (mirrors a Node/Express route)
   In a real app this lives in server/routes/calculate.js
   and is called via fetch('/api/calculate', { method:'POST', ... })
───────────────────────────────────────────── */

/**
 * Simulates the Express POST /api/calculate handler.
 * Accepts { a, operator, b } and returns { result } or { error }.
 */
function serverCalculate({ a, operator, b }) {
  const numA = parseFloat(a);
  const numB = parseFloat(b);

  if (isNaN(numA) || isNaN(numB)) {
    return { error: "Invalid input" };
  }

  switch (operator) {
    case "+":
      return { result: numA + numB };
    case "-":
      return { result: numA - numB };
    case "×":
      return { result: numA * numB };
    case "÷":
      if (numB === 0) return { error: "Division by zero" };
      return { result: numA / numB };
    default:
      return { error: "Unknown operator" };
  }
}

/**
 * Formats a number result to avoid floating-point noise.
 */
function formatResult(num) {
  if (typeof num !== "number") return num;
  const rounded = parseFloat(num.toPrecision(12));
  if (Math.abs(rounded) >= 1e12) return rounded.toExponential(4);
  return String(rounded);
}

/* ─────────────────────────────────────────────
   BUTTON COMPONENT
   Renders a single calculator key with ripple effect
───────────────────────────────────────────── */
function CalcButton({ label, onClick, variant = "default", wide = false }) {
  const [ripple, setRipple] = useState(false);

  const handleClick = () => {
    setRipple(true);
    setTimeout(() => setRipple(false), 300);
    onClick(label);
  };

  const variantStyles = {
    default:   { background: "rgba(255,255,255,0.07)", color: "#e8e0d5" },
    operator:  { background: "rgba(255,165,60,0.15)",  color: "#ffaa3b" },
    equals:    { background: "linear-gradient(135deg,#ff8c00,#ffaa3b)", color: "#1a1410" },
    clear:     { background: "rgba(255,80,80,0.15)",   color: "#ff6b6b" },
  };

  const base = variantStyles[variant] || variantStyles.default;

  return (
    <button
      onClick={handleClick}
      style={{
        ...base,
        gridColumn: wide ? "span 2" : "span 1",
        position: "relative",
        overflow: "hidden",
        border: "1px solid rgba(255,255,255,0.08)",
        borderRadius: "14px",
        fontSize: "1.25rem",
        fontFamily: "'DM Mono', 'Courier New', monospace",
        fontWeight: variant === "equals" ? "700" : "500",
        letterSpacing: "0.02em",
        cursor: "pointer",
        padding: "0",
        height: "68px",
        transition: "transform 0.1s ease, box-shadow 0.15s ease, filter 0.15s ease",
        boxShadow: ripple
          ? "0 0 0 3px rgba(255,165,60,0.3), 0 4px 20px rgba(0,0,0,0.4)"
          : "0 2px 8px rgba(0,0,0,0.3)",
        filter: ripple ? "brightness(1.3)" : "brightness(1)",
        transform: ripple ? "scale(0.94)" : "scale(1)",
        WebkitTapHighlightColor: "transparent",
      }}
      aria-label={`Calculator button ${label}`}
    >
      {label}
    </button>
  );
}

/* ─────────────────────────────────────────────
   DISPLAY COMPONENT
   Shows the current expression and result/input
───────────────────────────────────────────── */
function Display({ expression, current, hasError }) {
  return (
    <div
      style={{
        background: "rgba(0,0,0,0.35)",
        border: "1px solid rgba(255,255,255,0.08)",
        borderRadius: "16px",
        padding: "20px 24px 16px",
        marginBottom: "20px",
        minHeight: "110px",
        display: "flex",
        flexDirection: "column",
        justifyContent: "space-between",
        backdropFilter: "blur(10px)",
      }}
    >
      {/* Expression line */}
      <div
        style={{
          fontFamily: "'DM Mono', monospace",
          fontSize: "0.85rem",
          color: "rgba(255,170,59,0.6)",
          letterSpacing: "0.04em",
          minHeight: "20px",
          textAlign: "right",
          overflow: "hidden",
          textOverflow: "ellipsis",
          whiteSpace: "nowrap",
        }}
      >
        {expression || "\u00A0"}
      </div>

      {/* Main input/result display */}
      <div
        style={{
          fontFamily: "'DM Mono', monospace",
          fontSize: current.length > 12 ? "1.5rem" : current.length > 8 ? "2rem" : "2.6rem",
          fontWeight: "600",
          color: hasError ? "#ff6b6b" : "#f5ede0",
          textAlign: "right",
          letterSpacing: "-0.02em",
          lineHeight: "1.1",
          transition: "font-size 0.15s ease, color 0.2s ease",
          overflow: "hidden",
          textOverflow: "ellipsis",
          whiteSpace: "nowrap",
        }}
      >
        {current || "0"}
      </div>
    </div>
  );
}

/* ─────────────────────────────────────────────
   MAIN CALCULATOR COMPONENT
───────────────────────────────────────────── */
function Calculator() {
  const [current, setCurrent]       = useState("");
  const [stored, setStored]         = useState(null);
  const [operator, setOperator]     = useState(null);
  const [expression, setExpression] = useState("");
  const [justCalc, setJustCalc]     = useState(false);
  const [hasError, setHasError]     = useState(false);

  /** Append a digit or decimal point */
  const handleDigit = useCallback((digit) => {
    setHasError(false);
    if (justCalc) {
      setCurrent(digit === "." ? "0." : digit);
      setStored(null);
      setOperator(null);
      setExpression("");
      setJustCalc(false);
      return;
    }
    setCurrent((prev) => {
      if (digit === "." && prev.includes(".")) return prev;
      if (digit === "." && prev === "") return "0.";
      if (prev === "0" && digit !== ".") return digit;
      if (prev.length >= 15) return prev;
      return prev + digit;
    });
  }, [justCalc]);

  /** Handle an operator button press */
  const handleOperator = useCallback((op) => {
    setHasError(false);
    setJustCalc(false);
    const currentNum = current === "" ? stored : current;
    if (currentNum === null) return;

    if (stored !== null && current !== "" && operator) {
      const response = serverCalculate({ a: stored, operator, b: current });
      if (response.error) {
        setCurrent(response.error);
        setHasError(true);
        setStored(null);
        setOperator(null);
        setExpression("");
        return;
      }
      const res = formatResult(response.result);
      setExpression(`${res} ${op}`);
      setStored(res);
    } else {
      setExpression(`${currentNum} ${op}`);
      setStored(currentNum);
    }
    setOperator(op);
    setCurrent("");
  }, [current, stored, operator]);

  /** Evaluate the expression */
  const handleEquals = useCallback(() => {
    if (stored === null || current === "" || !operator) return;
    setJustCalc(false);
    const response = serverCalculate({ a: stored, operator, b: current });
    const expr = `${stored} ${operator} ${current} =`;
    if (response.error) {
      setExpression(expr);
      setCurrent(response.error);
      setHasError(true);
      setStored(null);
      setOperator(null);
    } else {
      const res = formatResult(response.result);
      setExpression(expr);
      setCurrent(res);
      setStored(null);
      setOperator(null);
      setJustCalc(true);
    }
  }, [stored, current, operator]);

  /** Clear everything */
  const handleClear = useCallback(() => {
    setCurrent("");
    setStored(null);
    setOperator(null);
    setExpression("");
    setJustCalc(false);
    setHasError(false);
  }, []);

  /** Toggle positive/negative */
  const handleToggleSign = useCallback(() => {
    if (!current || current === "0") return;
    setCurrent((prev) => prev.startsWith("-") ? prev.slice(1) : "-" + prev);
  }, [current]);

  /** Percentage */
  const handlePercent = useCallback(() => {
    if (!current) return;
    setCurrent((prev) => formatResult(parseFloat(prev) / 100));
  }, [current]);

  // Keyboard support
  useEffect(() => {
    const handleKey = (e) => {
      if (e.key >= "0" && e.key <= "9") handleDigit(e.key);
      else if (e.key === ".") handleDigit(".");
      else if (e.key === "+") handleOperator("+");
      else if (e.key === "-") handleOperator("-");
      else if (e.key === "*") handleOperator("×");
      else if (e.key === "/") { e.preventDefault(); handleOperator("÷"); }
      else if (e.key === "Enter" || e.key === "=") handleEquals();
      else if (e.key === "Escape" || e.key === "c") handleClear();
      else if (e.key === "%") handlePercent();
    };
    window.addEventListener("keydown", handleKey);
    return () => window.removeEventListener("keydown", handleKey);
  }, [handleDigit, handleOperator, handleEquals, handleClear, handlePercent]);

  const buttons = [
    { label: "C",   variant: "clear" },
    { label: "+/-", variant: "operator", action: handleToggleSign },
    { label: "%",   variant: "operator", action: handlePercent },
    { label: "÷",   variant: "operator" },
    { label: "7" }, { label: "8" }, { label: "9" },
    { label: "×",   variant: "operator" },
    { label: "4" }, { label: "5" }, { label: "6" },
    { label: "-",   variant: "operator" },
    { label: "1" }, { label: "2" }, { label: "3" },
    { label: "+",   variant: "operator" },
    { label: "0",   wide: true },
    { label: "." },
    { label: "=",   variant: "equals" },
  ];

  const handleButton = (label, customAction) => {
    if (customAction) { customAction(); return; }
    if (label >= "0" && label <= "9") { handleDigit(label); return; }
    if (label === ".") { handleDigit("."); return; }
    if (["+", "-", "×", "÷"].includes(label)) { handleOperator(label); return; }
    if (label === "=") { handleEquals(); return; }
    if (label === "C") { handleClear(); return; }
  };

  return (
    <div style={{
      background: "rgba(28,22,18,0.85)",
      backdropFilter: "blur(20px)",
      border: "1px solid rgba(255,255,255,0.1)",
      borderRadius: "28px",
      padding: "24px",
      width: "100%",
      maxWidth: "340px",
      boxShadow: "0 40px 80px rgba(0,0,0,0.6), 0 0 0 1px rgba(255,165,60,0.08), inset 0 1px 0 rgba(255,255,255,0.08)",
    }}>
      <Display expression={expression} current={current || "0"} hasError={hasError} />
      <div style={{
        display: "grid",
        gridTemplateColumns: "repeat(4, 1fr)",
        gap: "10px",
      }}>
        {buttons.map(({ label, variant = "default", wide, action }) => (
          <CalcButton
            key={label}
            label={label}
            variant={variant}
            wide={wide}
            onClick={() => handleButton(label, action)}
          />
        ))}
      </div>
      <p style={{
        fontFamily: "'DM Mono', monospace",
        fontSize: "0.65rem",
        color: "rgba(255,255,255,0.18)",
        textAlign: "center",
        marginTop: "18px",
        letterSpacing: "0.06em",
      }}>
        ⌨ KEYBOARD SUPPORTED
      </p>
    </div>
  );
}

/* ─────────────────────────────────────────────
   APP ROOT
───────────────────────────────────────────── */
export default function App() {
  return (
    <>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500;600&family=DM+Sans:wght@300;400;600&display=swap');
        *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
        body { font-family: 'DM Sans', sans-serif; background: #0e0b08; min-height: 100vh; }
        .bg {
          position: fixed; inset: 0; z-index: 0;
          background:
            radial-gradient(ellipse 60% 50% at 20% 20%, rgba(255,120,30,0.12) 0%, transparent 70%),
            radial-gradient(ellipse 50% 60% at 80% 80%, rgba(255,80,10,0.08) 0%, transparent 70%),
            radial-gradient(ellipse 80% 40% at 50% 50%, rgba(40,20,5,0.8) 0%, transparent 100%);
          animation: pulse 8s ease-in-out infinite alternate;
        }
        @keyframes pulse { from { opacity: 0.7; } to { opacity: 1; } }
        .grid-overlay {
          position: fixed; inset: 0; z-index: 0; pointer-events: none;
          background-image:
            linear-gradient(rgba(255,165,60,0.03) 1px, transparent 1px),
            linear-gradient(90deg, rgba(255,165,60,0.03) 1px, transparent 1px);
          background-size: 40px 40px;
        }
        .center {
          position: relative; z-index: 1; min-height: 100vh;
          display: flex; flex-direction: column; align-items: center;
          justify-content: center; padding: 24px; gap: 24px;
        }
        .title-block { text-align: center; }
        .title-block h1 {
          font-family: 'DM Mono', monospace; font-size: 0.75rem;
          letter-spacing: 0.3em; color: rgba(255,165,60,0.5);
          text-transform: uppercase; margin-bottom: 4px;
        }
        .title-block p { font-size: 0.7rem; color: rgba(255,255,255,0.2); letter-spacing: 0.1em; }
        @media (max-width: 400px) { .center { padding: 16px; } }
      `}</style>
      <div className="bg" />
      <div className="grid-overlay" />
      <main className="center">
        <div className="title-block">
          <h1>CALCULATOR</h1>
          <p>React · Node/Express Architecture</p>
        </div>
        <Calculator />
      </main>
    </>
  );
}
