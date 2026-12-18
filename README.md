# CT scanner simulator: from sinogram to image

**Try the tool:** https://valentin-auger-laboratoire.github.io/portfolio/outils/scanner/

> Teaching tool: simplified geometry (parallel rays, monoenergetic beam). **Not medical imaging software.**

## What the tool does
A CT scanner rotates around the patient and measures, for each angle, how much the X-rays are attenuated through the body. This gives a **sinogram**, from which the slice image is **computed**. This simulator, in plain JavaScript with no library, does both steps.

**Virtual patients**, made of ellipses:
- Shepp-Logan reference head;
- skull with a haematoma (70 HU, barely denser than the brain);
- chest: lungs, heart, aorta, spine, ribs;
- chest with two steel implants.

**Acquisition**
- Number of angles (10 to 720), detector cells, rotation from 60 to 180°.
- **Dose**: photon counting noise (Poisson law), "photon starvation" behind metal.

**Reconstruction**
- **Simple backprojection**: blurred image, to understand why filtering is needed.
- **Filtered backprojection**, the method used by clinical scanners, with three filters:
  - ramp (Ram-Lak);
  - Shepp-Logan;
  - Hann, softer, less noise.
- **Iterative (SART)**: the image is corrected angle by angle to match the measurements, with μ ≥ 0. It is much better when there are few angles.

**Display**
- Ground truth, sinogram, reconstructed image and difference map.
- **Hounsfield unit windows**: soft tissue, brain, lung, bone.
- Value on hover and horizontal profile.
- Mean error (RMSE) and PSNR against the ground truth.

**Animation**: the tube and detector rotate, the sinogram fills up line by line and the image appears as the filtered projections are backprojected.

**Cases to try**:
- standard scan;
- only 30 angles;
- low dose;
- no filter;
- 120° rotation (limited-angle artefacts);
- haematoma in brain window.

## How it is computed
- Beer-Lambert law: N = N₀·e^(−∫μ dl). The scanner measures −ln(N/N₀), the integral of μ along the ray.
- **Exact** ellipse projections (analytical formula), so there is no discretisation error at acquisition.
- Filtered backprojection:
  - discrete Ram-Lak ramp kernel (Kak and Slaney), windowed, applied with a hand-written **fast Fourier transform** and zero padding;
  - backprojection with linear interpolation;
  - π/number-of-angles normalisation.
- SART (Andersen and Kak, 1984):
  - ray-casting projector with bilinear interpolation;
  - interleaved angle order, relaxation factor 0.25.
- HU = 1,000·(μ − μ_water)/μ_water, with μ_water = 0.19 cm⁻¹ (about 70 keV).

## Files
| File | Role |
|---|---|
| `scanner.js` | Engine: phantoms, exact projections, noisy acquisition, FFT, filters, backprojections, SART, quality metrics (testable with Node) |
| `index.html` | Interface and animation, French / English |
| `tests/test.js` | Tests |

## Running the tests
```bash
node tests/test.js
```
- Exact ellipse projections compared with numerical integration along the ray.
- FFT compared with the direct discrete transform, round trip.
- Ramp filter with |ν| response, Hann window.
- **Uniform disc reconstructed at its exact value** (μ = 0.200).
- More angles or more dose give less error. SART beats filtered backprojection with 30 angles. Limited-angle artefacts. Hann reduces noise at low dose. Simple backprojection is blurred.
- Unbiased Poisson noise, with standard deviation ≈ 1/√N.
- Metal: rays almost fully absorbed and artefacts reaching into the heart.

## Limitations
- **Parallel geometry**: real scanners use a fan or cone beam, often helical.
- **Monoenergetic** beam: no beam hardening or scatter, so real metal artefacts are stronger.
- Patients made of ellipses, a single slice.
- SART is slow on large images (several seconds).

## References
- Kak AC, Slaney M. *Principles of Computerized Tomographic Imaging.* IEEE Press, 1988.
- Shepp LA, Logan BF. *The Fourier reconstruction of a head section.* IEEE Trans Nucl Sci 21(3):21-43 (1974). Modified version from Toft (1996).
- Andersen AH, Kak AC. *Simultaneous algebraic reconstruction technique (SART).* Ultrasonic Imaging 6(1):81-94 (1984).

## Running locally
Open `index.html` in a browser.

---

← [Portfolio](https://valentin-auger-laboratoire.github.io/portfolio/#projets)
