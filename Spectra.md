# Spectra

The **Response** window plots the spectra stored in a VeloxChem calculation. Open **Windows > Quantum Chemistry > Response**. Its sections depend on what the calculation computed; a section with no data is not shown.

> **Image placeholder:** the Response window with an absorption spectrum, its ECD spectrum below, and one selected excited state.

## Electronic spectra

The **Electronic Spectroscopy** section shows the spectra of a response calculation:

| Plot | From |
|---|---|
| **Absorption** | oscillator strengths of the excited states, or σ from a complex polarization propagator (CPP) calculation |
| **ECD** | rotatory strengths, or Δε from CPP |
| **ORD** | optical rotatory dispersion from CPP |
| **Two Photon Absorption** | two-photon strengths for linear and circular polarization, or a TPA cross section |

Set the **Broadening FWHM**, the **Broadening mode** (**Gaussian** or **Lorentzian**) and the **X unit**: energy in eV or au, wavelength in nm, or wavenumber in cm⁻¹. The plots share the x-axis.

For excited states, the sticks are the states and the curve is their broadened sum. Hover a stick to see the state and its values. Click it to select the state; the selection is shared with [Transition Analysis](Transition-analysis), so selecting a state in either window updates the other.

The **State Table** lists every state with its energy in the chosen unit, oscillator strength, rotatory strength in 10⁻⁴⁰ cgs and two-photon strengths when available. Sort it by any column.

## Vibrational spectra

For a calculation with normal modes, the **Vibrational Spectroscopy** section shows the **IR** spectrum and, when computed, the **Raman Activity** for each **External Frequency** of the calculation.

- Set the **Broadening FWHM** in cm⁻¹, the **Broadening mode** and a **Frequency scaling factor** to compare with experiment.
- **Invert X** and **Invert Y** flip the axes to the conventions of an experimental IR spectrum.
- Select a mode by clicking a peak or a table row, or with **Index**, to animate it in the 3D view. Click the row again, or set **Index** to 0, to stop. **Amplitude** and **Frequency** scale the displacement and its speed.
- **Settings > VIB: Displace Atomic Orbitals** moves the orbitals with the atoms, so orbital surfaces follow the vibration.

## X-ray photoelectron spectra

The **XPS** section shows core-electron binding energies.

- Choose the **Element**; each element's binding energies are far apart, so one element is shown at a time. The number in brackets is the number of core holes computed for it, one per atom.
- Set the **Broadening FWHM** and **Broadening mode**, show the **Sticks**, and **Invert energy axis** to follow the XPS convention.
- **Weight by contribution** scales each peak by the atom's share of the core orbital, so a hole delocalized over several atoms sums to one. Off, every core hole contributes a unit peak, as VeloxChem plots it.

Hover a peak to highlight its atom in the 3D view and its core orbital in the [Orbital Grid](Electronic-Structure-Representation#orbital-grid).

## RIXS

For a resonant inelastic X-ray scattering calculation, the **RIXS** section has a **Spectrum** and a **Map**.

- The spectrum is the energy-loss spectrum for one incoming **Photon energy**; it is one row of the map.
- The map shows all incoming energies against energy loss. **Normalize map** scales it; it does not affect the spectrum.
- The **Broadening FWHM**, **Broadening mode** and **Elastic line** are shared by both plots.

## Export

**File > Export** in the Response window writes a broadened spectrum, **Absorption**, **ECD** or **Vibration**, as **XVG** or **CSV**, in the current x unit.
