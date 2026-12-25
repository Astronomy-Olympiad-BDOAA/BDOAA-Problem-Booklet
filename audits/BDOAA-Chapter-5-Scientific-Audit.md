# Chapter 5 scientific audit · Celestial Mechanics

**BDOAA Problem Booklet 2018–2026**  
**For Arnab Chowdhury, Chapter 5 editor** · 25 December 2026  
[Verified PDF, Chapter 5 on pages 86–101](https://github.com/Astronomy-Olympiad-BDOAA/BDOAA-Problem-Booklet/blob/c72679bc18599cae828e53163ea061315a41c4ae/BDOAA_Booklet.pdf) · [Reviewed booklet source](https://github.com/Astronomy-Olympiad-BDOAA/BDOAA-Problem-Booklet/blob/2c604f63ecaba50ef6d775b8f0eda5b04e9c6bd7/BDOAA_Booklet.tex) · [Constants](https://github.com/Astronomy-Olympiad-BDOAA/BDOAA-Problem-Booklet/blob/2c604f63ecaba50ef6d775b8f0eda5b04e9c6bd7/reference_constants.tex)

The review covers all 26 problems in the order used in this edition. The answer boxes use the printed data and label extra assumptions where necessary. The changes proposed below are for editorial review. Apply accepted revisions to both languages and update the answer box in the same edit.

## Decisions to make first

| Problem | Finding | Recommended decision |
|---|---|---|
| ৫.৯ | The stated launch speed cannot reach the stated height. | Use a height of 1.5 Earth radii, or ask students to prove the original height impossible. |
| ৫.১০ | Ruchbah’s parallax is off by a factor of ten. | Check the original round paper and correct the decimal in both languages, or explicitly label the value hypothetical. |
| ৫.১২ | Part (c) omits latitude. A similar Chapter 2 problem uses a different longitude. | Give the observer coordinates and specify whether students should find elevation alone or both pointing angles. |
| ৫.১৩ | Launching from the centre of Mars requires an interior model. | Prefer a surface launch. Keep the central launch only as an explicit uniform-sphere thought experiment. |
| ৫.১৬ | Part (e) names the wrong central object in English and leaves illumination ambiguous. | Specify a Sun-like star, thermal model and whether the satellite is eclipsed. |
| ৫.২৫ | The oxygen mass unit is wrong. The proposed speed comparison gives no physical atmospheric height. | Make the question a test of atmospheric escape and ask students to explain the limitation. |
| ৫.২৬ | A rotation speed at one radius does not determine the whole galaxy’s dark-matter fraction. | Ask for the fraction enclosed within 20 kpc under spherical symmetry. |

## Checks and suggested revisions

### ৫.৯ · High Altitude Projectile (p. 89)

With μ = GM⊕ and R = R⊕, the specific energy is v₀²/2 − μ/R = −μ/(3R). Thus a = 1.5R. Even a purely radial launch reaches at most r = 3R, or h = 2R above the surface. The printed h = 3R requires r = 4R and gives v² = −μ/(6R). Parts (b) and (c) have no real solution.

**Suggested wording**  
The maximum height above Earth’s surface is 1.5R⊕. Find the launch angle above the local horizontal. Neglect Earth’s rotation and air resistance.

পৃথিবীপৃষ্ঠ থেকে বস্তুটির সর্বোচ্চ উচ্চতা ১.৫R⊕। স্থানীয় অনুভূমিকের সঙ্গে নিক্ষেপ কোণ নির্ণয় করো। পৃথিবীর ঘূর্ণন ও বায়ুর বাধা উপেক্ষা করো।

**Revised key** · Elliptical arc, rₐ = 2.5R, vₐ = √[2μ/(15R)], launch angle ≈ 37.8°. The angle follows from Rv₀ cos θ = rₐvₐ.

### ৫.১০ · The First Interstellar Comet (p. 89)

[National-round source](https://github.com/Astronomy-Olympiad-BDOAA/BDOAA-Problem-Booklet/blob/2c604f63ecaba50ef6d775b8f0eda5b04e9c6bd7/national_2022/interstellar_comet.tex) · [SIMBAD entry for Ruchbah](https://simbad.u-strasbg.fr/simbad/sim-basic?Ident=Ruchbah)

SIMBAD gives 32.81 ± 0.14 mas. The booklet uses 0.00328″, equivalent to 3.28 mas. With the given comet data, v∞ = √(vₚ² − 2GM☉/rₚ) ≈ 31.69 km/s. In the specified one-dimensional model the lookback time is d/(v∞ + vᵣ), with positive stellar radial velocity away from the Sun.

| Input | Distance | Time for vᵣ = 0 | Time for vᵣ = −6.7 km/s | Sun’s apparent V magnitude |
|---|---:|---:|---:|---:|
| Printed 0.00328″ | 304.9 pc | 9.41 Myr | 11.93 Myr | 12.25 |
| Catalogue 0.03281″ | 30.48 pc | 0.941 Myr | 1.19 Myr | 7.25 |

The Sun remains below the naked-eye threshold in both cases. The encounter is hypothetical. A similar sky direction alone cannot establish the comet’s origin.

### ৫.১২ · Visibility of Bangabandhu Satellite 1 (p. 91)

For an equatorial geostationary satellite, cos γ = cos φ cos Δλ, where γ is the geocentric separation and φ the observer latitude. The two longitudes alone cannot fix γ. At 23.5° N, 90° E with the stated satellite longitude of 113° E, the elevation is 52.3° and the azimuth is 133.2° clockwise from true north. These differ from Chapter 2, which assumes 110° E and gives 54.5° elevation.

**Suggested wording**  
For this calculation assume a satellite longitude of 113° E. Find the elevation above the horizon for an observer at 23.5° N, 90° E.

এই হিসাবের জন্য উপগ্রহটির দ্রাঘিমা ১১৩° পূর্ব ধরো। ২৩.৫° উত্তর অক্ষাংশ ও ৯০° পূর্ব দ্রাঘিমা থেকে দেখা উপগ্রহটির উন্নতি কোণ নির্ণয় করো।

Use the same satellite name as Chapter 2. If both versions remain, label the longitudes as exercise data and consider cross-referencing the repeated visibility calculation.

### ৫.১৩ · Not a Circle! (p. 91)

Part (b) requires the circular reference orbit to have the same semimajor axis. In (c), eccentricity and the semiminor axis fix a = b/√(1 − e²). They do not fix the gravitational potential at the centre. With R♂ = 3,396 km from the booklet, M♂ = 6.39 × 10²³ kg from the problem and m = 100 kg, the two interpretations give different results.

| Starting point at rest | Minimum mechanical energy increase |
|---|---:|
| Surface, neglect rotation and losses | GM♂m[1/R♂ − 1/(2a)] ≈ 1.04 × 10⁹ J |
| Centre of a uniform sphere, ideal passage to the surface | GM♂m[3/(2R♂) − 1/(2a)] ≈ 1.67 × 10⁹ J |

For the surface version ask for the change in mechanical energy between the initial and final states. The final orbit does not intersect the surface, so a single impulse there cannot place the satellite directly onto that ellipse.

### ৫.১৬ · Kepler’s Law (p. 94)

In (d), escape speed is possible after an impulse. A bound ellipse cannot already have escape speed at either apsis. In (e), English says “sunlike planet” while Bangla says star. At the most distant collinear position the planet can block direct starlight. The given 1 m² also does not say which area absorbs or emits.

**Suggested wording**  
An Earth-sized planet orbits a star of solar luminosity at 2 AU. Treat the satellite as an isothermal sphere of Bond albedo 0.7 and unit thermal emissivity. Neglect eclipses, heating by the planet and the small difference between the planet’s and satellite’s distances from the star.

সূর্যের সমান দীপ্তির একটি তারাকে পৃথিবীর সমান আকারের একটি গ্রহ ২ জ্যোতির্বৈজ্ঞানিক একক দূরত্বে প্রদক্ষিণ করে। উপগ্রহটিকে সমতাপবিশিষ্ট গোলক ধরো। এর বন্ড আলবিডো ০.৭ এবং তাপীয় বিকিরণক্ষমতা ১। গ্রহণ, গ্রহ থেকে পাওয়া তাপ এবং তারা থেকে গ্রহ ও উপগ্রহের দূরত্বের সামান্য পার্থক্য উপেক্ষা করো।

**Key** · T = [(1 − A)L☉/(16πσd²)]¹⁄⁴ ≈ 146 K. The surface area cancels in this model.

### ৫.২৫ · To Breathe or Not to Breathe (p. 101)

Use the molar mass of molecular oxygen, 0.032 kg/mol. Reserve M for planetary mass. The data imply mean density ≈ 6.95 kg/m³. Check the mass exponent against the original paper before changing it. At 290.15 K, v(rms) ≈ 476 m/s while surface escape speed is only 255 m/s. Escape speed decreases with altitude. No nonnegative height satisfies the proposed comparison at this temperature.

**Suggested wording**  
Compare the RMS speed of oxygen molecules with the surface escape speed. If the temperature stays constant, is there any height above the surface at which the two speeds are equal? Explain why the comparison alone cannot define the top of an atmosphere.

অক্সিজেন অণুগুলোর দ্রুতির বর্গের গড়ের বর্গমূল (RMS) ও গ্রহপৃষ্ঠের মুক্তিবেগ তুলনা করো। তাপমাত্রা অপরিবর্তিত থাকলে গ্রহপৃষ্ঠের ওপরে কোনো উচ্চতায় কি এই দুই দ্রুতি সমান হবে? শুধু এই তুলনা থেকে বায়ুমণ্ডলের ঊর্ধ্বসীমা নির্ধারণ করা যায় না কেন?

A retention calculation would also need the temperature and particle distribution at the exobase and an escape timescale.

### ৫.২৬ · Missing Mass (p. 101)

**Suggested wording**  
Assume spherical symmetry and circular motion. What fraction of the mass enclosed within 20 kpc is dark matter?

গোলীয় প্রতিসাম্য ও বৃত্তাকার গতি ধরে গ্যালাক্সির কেন্দ্র থেকে ২০ কিলোপারসেক ব্যাসার্ধের মধ্যে মোট ভরের কত অংশ গুপ্ত পদার্থ তা নির্ণয় করো।

**Key** · 1 − (150/250)² = 0.64. Mass outside this radius is unconstrained.

## Other problems and answer checks

The following 19 entries complete the chapter review. Each row gives the main check or the smallest clarification needed. Numerical values are rounded for comparison with the printed key.

| Problem | Editorial check | Answer or action |
|---|---|---|
| ৫.১ · Elliptical Orbits (p. 86) | The Earth entry in the constants table uses 1 AU. The problem gives 1.015 AU, close to aphelion distance. | With the printed value, b = 1.014858 AU. With 1 AU, b = 0.999860 AU. Label the orbit hypothetical or use 1 AU and request enough decimals. |
| ৫.২ · Driving the Space Car (p. 86) | The given light travel times are sufficient. Assume constant separation and straight-line travel. | About 13,000 yr. Use the supplied 4.4 ly here. See also ৫.২৪. |
| ৫.৩ · Earth’s Mass Loss (p. 86) | An instantaneous distance is not generally a semimajor axis. A sudden loss of this much mass would unbind an initially circular satellite without a manoeuvre. | Say the measured orbit is circular after the mass loss. At r = 18,400 km, P = 5.48. |
| ৫.৪ · Geological Blackhole (p. 87) | Specify the relative semimajor axis or the velocity immediately after replacement. Treat the Sun and hole as a two-body system. | At a = 1 AU the period is about 0.50 yr. Keeping the initial circular Earth–Sun relative speed at 1 AU gives a = 4/7 AU and about 0.215 yr. Suggested title “A Black Hole in Earth’s Place”. |
| ৫.৫ · Great Opposition (p. 87) | The 7 yr interval is one quarter of X’s orbit. The direction and reference ray are clear. | Y travels 5^(3/2)/4 turns, ending 286.2° counterclockwise from the initial ray. |
| ৫.৬ · Apparent Weight in a Rocket (p. 88) | Evaluate near the surface, with upward acceleration measured relative to Earth. | Normal force = 50(9.8 + 9.8) = 980 N. |
| ৫.৭ · Kepler’s Second Law (p. 88) | Arbitrary subdivisions of the ellipse need not correspond to elapsed time. | Specify sectors swept by the star–planet radius vector, with the star at a focus. Region C takes 20 d. |
| ৫.৮ · Orbital Resonance (p. 89) | The stated rule describes a particular family of commensurabilities. It is not a general definition of resonance. | Assume prograde motion and ask for the idealized period ratio Ganymede, Europa, Io = 4, 2, 1. |
| ৫.১১ · Sun–Jupiter Barycenter (p. 90) | Use a circular orbit, separation 5.2 AU, and angular semiamplitude on the projected major axis. | 738,000 km, 12.4 m/s, 2.47 mas, 11.8 yr. |
| ৫.১৪ · Early Solar System (p. 92) | Keep the cloud as a uniform-sphere model. In (c) use an area distribution of centres and require the entire body to lie within the annulus. | Radius ratio 10.0, period 3.97 d, final radius 4,915 km, probability 0.00640%, Roche limit 0.0723 AU. |
| ৫.১৫ · Kilonova (p. 93) | The two cases are independent. The second starts from rest and contact occurs at separation 2R. The Newtonian assumption matters near contact. | The two radial-velocity curves differ by half a period. In (c), each star’s speed is √[GM(1/(2R) − 1/a)]. The time in (d) tends to zero as a approaches 2R. |
| ৫.১৭ · Retrograde Motion (p. 95) | Use inertial angular velocity for stationarity. The rotating-frame contribution alone does not vanish there. | Jupiter 120.6 d, Saturn 137.6 d, Mars 72.7 d. Mars reaches stationary points at heliocentric longitude differences ±16.8°. |
| ৫.১৮ · Orbital Period (p. 97) | The English “semi-minor axis” has one endpoint at the centre. Bangla correctly refers to the full minor axis. The two possible arcs take different times. | Ask for both arcs. Major-axis transit 183 d. Minor-axis transit T(1/2 ∓ e/π) gives 0.231 yr through periapsis and 0.770 yr through apoapsis. |
| ৫.১৯ · Asteroid Belt (p. 97) | Specify coplanar prograde motion and a circular Earth orbit. Neglect Earth’s gravity and light travel time. | New a = 2 AU, e = 0.5. The asteroid overtakes Earth at 6.7 km/s relative speed. Warning time 1.41 yr. |
| ৫.২০ · Escape!! (p. 98) | Outside a spherical planet, g varies as 1/r². Altitude 3R means centre distance 4R. | 5,000 m/s. |
| ৫.২১ · Satellite Worlds (p. 98) | Replace “atomic mass 28” with molecular mass 28 u for N₂. Treat 0.8″ as angular diameter and neglect Titan’s separation from Saturn in the distance estimate. | Density ≈ 1,950 kg/m³, exobase escape speed 2.04 km/s, RMS speed 283 m/s, ratio 7.2. Extra digits are useful for checking intermediate steps. |
| ৫.২২ · Realistic Orbits (p. 99) | One root gives 8,236 km, less than the sum of radii, 9,400 km. The other implies an unusually dense moon of about 25,600 kg/m³. | Retain 72,918 km and mass ratio 8.85 for the idealized model. Consider a larger moon radius if a realistic bulk density is intended. Recheck both roots after any change. |
| ৫.২৩ · Perturbed Circular Orbit (p. 100) | Match Bangla to the English altitude of 15R⊕ above the surface, hence r = 16R⊕. Specify a single 500 kg packet at 4 km/s relative to the remaining craft. Choose the mass whose energy is compared. | For the same 4,500 kg before and after, ΔL = 0 and ΔE = 3.60 × 10⁸ J. Comparing the whole initial craft to the remnant gives ΔL = −1.01 × 10¹⁴ kg m²/s and ΔE = 1.34 × 10⁹ J. The two radii are 84,785 and 127,786 km. |
| ৫.২৪ · Shrinking Space (p. 100) | Specify the clock used, neglect acceleration and treat 192 km/s as a hypothetical constant cruise speed. Use a consistent distance with ৫.২ or label each value as a separate approximation. | For 4.2 ly each way and 48 yr in transit, the threshold is 0.175c classically or 0.1724c for traveller time. The effective path must shorten by a factor of about 273 at 192 km/s. |

## Before approving the chapter

- [ ] Compare the disputed numerical inputs against the original round papers, especially ৫.৯, ৫.১০ and ৫.২৫. Keep historical values explicitly labelled if the source wording must be preserved.
- [ ] Confirm the intended models for ৫.৪, ৫.১২, ৫.১৩, ৫.১৬, ৫.১৮ and ৫.২৩. Give students the assumptions in the question itself.
- [ ] Confirm the official marks for ৫.১৮–৫.২৬. These nine questions currently have no printed allocations. Sort only after the totals are known.
- [ ] Recheck the corresponding Bangla wording, units, answer precision and diagrams after editing. Rebuild the PDF and verify the order against the contents page.

**Scope** · The calculations use the chapter data first and the booklet constants where needed. The Ruchbah catalogue entry is the external numerical cross-check. The original exam papers have not been independently reconciled with this edition.

