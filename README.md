# 翼型面元法求解器 Airfoil Panel Method

Hess–Smith source/vortex panel method for incompressible potential flow around
arbitrary NACA 4-digit airfoils, in a single self-contained `index.html`
(zero external dependencies, zh-Hant UI).

## Features
- Cosine-spaced panels (closed trailing edge), per-panel source strengths plus
  one shared constant vortex strength; (N+1)×(N+1) influence matrix solved by
  Gaussian elimination with partial pivoting.
- Kutta condition closes the system (equal/opposite tangential velocity at the
  trailing-edge panels).
- Outputs surface Cp distribution (inverted-axis plot), Cl by pressure
  integration and by Kutta–Joukowski circulation, Cd (≈0 in potential flow),
  Cm about c/4, suction peak, and thin-airfoil-theory comparison (numeric
  Fourier integrals of the camber slope, incl. zero-lift angle).
- Controls: NACA presets, camber m / position p / thickness t, angle of
  attack, panel count. `window.__app` exposes the solver for testing.

## Disclaimer
非營利教育用途。教學模型／近似：不可壓縮無黏性位勢流，忽略邊界層、失速與
三維效應，不構成工程設計或飛行安全依據。
