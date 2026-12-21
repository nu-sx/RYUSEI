# RYUSEI User Manual

**R**eduction **Y**ielding **U**nified **S**olutions for the **E**ntry and **I**mpact of meteors

A Python program combining METEOR J2000 (Kanto Photographic Meteor Network / Tokyo Meteor Network) and the alpha–beta method (Gritsevich 2009)

[日本語版](ja.md) · [PDF](RYUSEI_Manual_en.pdf) · [Word](RYUSEI_Manual_en.docx)

## Contents

- [1. What the program does](#1-what-the-program-does)
- [2. Installation and start-up](#2-installation-and-start-up)
  - [2.1 Requirements](#21-requirements)
  - [2.2 Starting the program](#22-starting-the-program)
- [3. The main window](#3-the-main-window)
- [4. Basic use (with the practice data)](#4-basic-use-with-the-practice-data)
- [5. Reading the results](#5-reading-the-results)
  - [5.1 Report tab](#51-report-tab)
  - [5.2 Plot tabs](#52-plot-tabs)
- [6. Writing a data file (.bas)](#6-writing-a-data-file-bas)
- [7. Reading SonotaCo (UFOAnalyzer) CSV](#7-reading-sonotaco-ufoanalyzer-csv)
- [8. Dark flight (meteorite fall prediction)](#8-dark-flight-meteorite-fall-prediction)
  - [8.1 Input](#81-input)
  - [8.2 Getting the wind](#82-getting-the-wind)
  - [8.3 Running and results](#83-running-and-results)
- [9. Deceleration and mass (Alpha-Beta tab)](#9-deceleration-and-mass-alpha-beta-tab)
  - [9.1 Input](#91-input)
  - [9.2 Method](#92-method)
  - [9.3 Results](#93-results)
  - [9.4 Using the alpha–beta v∞ as V0](#94-using-the-alphabeta-v-as-v0)
- [10. Measuring from video (Video Analysis)](#10-measuring-from-video-video-analysis)
- [11. Comparing with WMPL](#11-comparing-with-wmpl)
  - [11.1 One-time setup](#111-one-time-setup)
  - [11.2 Use](#112-use)
- [12. Other functions](#12-other-functions)
  - [12.1 Solar longitude (Solar Longitude…)](#121-solar-longitude-solar-longitude)
  - [12.2 Maps](#122-maps)
- [13. Troubleshooting](#13-troubleshooting)
- [Appendix. List of files](#appendix-list-of-files)

## 1. What the program does

From observations of the same meteor made at two or more sites, RYUSEI
computes:

- **the radiant** (the direction the meteor came from), and the radiant
  corrected for Earth's gravity

- **the atmospheric trajectory** (positions and heights of the beginning
  and end of the luminous path)

- **the speed** (the speed before entering the atmosphere, V0, and the
  geocentric speed, VG)

- **deceleration and mass** (α and β of the single-body model of
  Gritsevich 2009, and the entry and terminal masses)

- **the heliocentric orbit** (orbital elements q, e, i, ω, Ω, a, P)

- **the meteorite fall area** (dark flight: where fragments land after
  the luminous flight ends)

It began as the 1996 N88-BASIC program metj2.bas (METEOR J2000 v2.11).
The calculation steps are unchanged, and the program can now be operated
on screen. It reads three kinds of data:

| **Data** | **Content** |
|----|----|
| METEOR J2000 data file (.bas) | The DATA format of the original program: reference stars and trajectory points as plate coordinates (plate-constant method), or the right ascension and declination of the points (D method) |
| SonotaCo (UFOAnalyzer) CSV | R90 or R80 rows: right ascension and declination of the start and end of each observation |
| Video | Calibrate on stars and measure the meteor in the video analysis window, then write a .bas file |

It can also compute the solar longitude (the original sollong.bas) and
compare the results with another trajectory program, WesternMeteorPyLib
(WMPL).

## 2. Installation and start-up

### 2.1 Requirements

Python 3 and the following packages:

> pip install numpy matplotlib astropy \# astropy is used by "Auto
> constants" (recommended)
>
> pip install scipy opencv-python yt-dlp \# scipy for the Alpha-Beta
> tab; the others only for the video window

To compare with WMPL, set up a separate environment for WMPL (Section
11).

### 2.2 Starting the program

In the program folder (RYUSEI), type the following. If you give a data
file, it is loaded at start-up.

> cd RYUSEI
>
> python3 meteor_gui.py
>
> python3 meteor_gui.py ../samples/gem251214_practice.bas \# start with
> this file loaded

To run the calculation without the window:

> python3 meteor_core.py ../samples/gem251214_practice.bas \[--auto\]
> \[--wgs84\] \[--v0 35.5\]
>
> python3 alpha_beta.py ../met/911204.bas \[--auto\] \[--wgs84\]
> \[--rho-m 3500\] \[--v0-ab\] \# deceleration and mass (Section 9);
> --v0-ab also runs with V0 = alpha-beta v_inf

## 3. The main window

<img
src="images/layout_en.png"
title="layout_en.png" style="width:6.25in;height:3.78125in"
alt="layout_en.png" />

Figure 1. Layout of the main window (schematic)

| **No.** | **Area** | **Purpose** |
|----|----|----|
| 1 | Button row | Open data, run the reduction, save results, open other windows (table below) |
| 2 | Option row | Settings of the reduction (Section 4) |
| 3 | Left panel | Event: name, date and constants of the event. Observations: list of observations. Key results: main results |
| 4 | Right tabs | Results: Report (text record), Radiant, Trajectory, Velocity, Orbit (plots), Dark Flight (fall prediction), Alpha-Beta (deceleration and mass) |
| 5 | Status bar | Status (loading or reduction finished, errors, etc.) |

| **Button** | **Purpose** |
|----|----|
| Open Data File… | Open a METEOR J2000 data file (.bas) |
| Open UFO CSV… | Open a SonotaCo CSV (R90 / R80) (Section 7) |
| Run Reduction | Run the reduction |
| Export Report… | Save the text of the Report tab to a file |
| Solar Longitude… | Open a small window that computes the solar longitude (Section 12) |
| Video Analysis… | Open the video analysis window (Section 10) |
| Compare with WMPL… | Open a window that solves the event again with WMPL and compares the results (Section 11) |

## 4. Basic use (with the practice data)

The practice file samples/gem251214_practice.bas is a synthetic Geminid
meteor observed from two sites, with known true values. Use it to try
every step once.

1.  Press "**Open Data File…**" and choose gem251214_practice.bas. The
    Event panel shows the name (GEM2512-PR) and date, and the
    Observations panel shows two observations (MITAKA, NOBEYAMA).

2.  Set the options (table below). For the practice data, keep all
    defaults.

3.  Press "**Run Reduction**". The status bar shows "Reduction
    finished." and the results appear under Key results.

4.  Look at the results in the tabs on the right (Section 5).

5.  Save the text record with "**Export Report…**".

**Options**

| **Option** | **Default** | **Description** |
|----|----|----|
| Auto constants (astropy) | Off | When on, the sidereal time (GST), ΔT, solar longitude and the table of solar positions are computed with astropy, and the values written in the data file are not used. When you make a new data file, it is easiest to fill these fields with dummy values and switch this on |
| Ellipsoid | bessel | Earth ellipsoid for the latitudes and longitudes of the sites. The original program uses Bessel. Choose WGS-84 (wgs84) for GPS or map coordinates |
| UTC offset | 9.0 | Difference between the times in the data file and UTC (+9 for Japan Standard Time) |
| V0 override \[km/s\] | Empty | Give the pre-atmospheric speed as a number. Use it when the observations have no shutter-break interval (SBT) or when the speed was determined separately. If empty, V0 is computed from the spacing of the points |
| V0 = α–β v∞ | Off | When on, V0 is the entry speed v∞ of the alpha–beta fit (Section 9) instead of the mean of the frame-to-frame speeds. All points and times are fitted together, so the uncertainties of V0, VG and the orbit become smaller (9.4). A value in V0 override takes priority |

**True values of the practice data and the results**

| **Quantity** | **True value (used to make the data)** | **Result of this program** |
|----|----|----|
| Apparent radiant (J2000) | RA 113.200°, Dec +32.400° | RA 113.191°, Dec +32.401° |
| V0 | 35.80 km/s | 35.87 km/s |
| Beginning height | 98.0 km | 98.07 km |
| Orbit | — | q 0.1512 AU, e 0.8888, i 22.57° |

Even with noise-free data the results differ by about 0.01° and 0.1
km/s. This comes from an approximation in the original program, which
applies the annual aberration to the pole of each observation's great
circle; the Python version reproduces it as it is.

## 5. Reading the results

### 5.1 Report tab

The full record of the reduction, in the same order as the printout of
the original program: time constants; the points of each observation
(RA, Dec) and the pole of its great circle; reference-star residuals
(plate-constant method); the apparent radiant; positions and heights of
the trajectory points; the speed at each point; the corrected radiant;
geocentric and heliocentric positions and velocities; and the orbital
elements.

### 5.2 Plot tabs

In the plot tabs, zoom in and out with the mouse wheel (centred on the
cursor) and drag with the left button to pan. The toolbar below each
plot (zoom, pan, save) can also be used.

<img
src="images/Radiant.png"
title="Radiant.png" style="width:4.89583in;height:3.48958in"
alt="Radiant.png" />

Figure 2. Radiant tab: the meteor path of each observation on the sky,
the apparent radiant (black star) and the corrected radiant (red star)

<img
src="images/Trajectory.png"
title="Trajectory.png" style="width:4.89583in;height:3.47917in"
alt="Trajectory.png" />

Figure 3. Trajectory tab: ground track and sites (left), height along
the trajectory (right). The map uses the bundled coastline data

<img
src="images/Velocity.png"
title="Velocity.png" style="width:4.89583in;height:3.47917in"
alt="Velocity.png" />

Figure 4. Velocity tab: speed at each shutter break and length along the
trajectory. With V0 override only the line of that value is drawn

<img
src="images/Orbit.png"
title="Orbit.png" style="width:3.95833in;height:3.75in"
alt="Orbit.png" />

Figure 5. Orbit tab: the orbit projected on the ecliptic, with the
orbits of Mercury to Mars

## 6. Writing a data file (.bas)

The program reads the DATA statements of the original METEOR J2000 as
they are (a line number and DATA, followed by comma-separated values).
Lines beginning with "'" are comments. The file may be in Shift_JIS. The
beginning of the practice file:

> 60040 DATA GEM2512-PR,2025Y12M14/15D 23h46m30s
>
> 60050 DATA 5 31 40.952,69.2,262.4942
>
> 60060 DATA -0.156489784,-0.139200310,-0.121866201,-0.104492959
>
> 60070 DATA -0.891830655,-0.894147354,-0.896186376,-0.897946758
>
> 60080 DATA -0.386592870,-0.387597813,-0.388482309,-0.389245918
>
> 60090 DATA 2
>
> 60110 DATA K.SEIUN,KS
>
> 60120 DATA MITAKA,139 32 27.96,35 40 31.08,60
>
> 60140 DATA D,,28,,2,50
>
> 60150 DATA 2 50 59.048,45 04 19.63
>
> … (28 lines of trajectory points)
>
> 60430 DATA 0.0333333333333

| **Item (in reading order)** | **Content** |
|----|----|
| Name, date and time | Date and time as "yearYmonthMday/next-dayD hourHminutemsecondS" in local time (converted to UTC with UTC offset) |
| GST, ΔT, solar longitude | Sidereal time at 0h UT (h m s), ΔT (s), solar longitude (deg). Dummy values are fine with Auto constants |
| Table of solar positions | Four values each for X, Y and Z (12 in all). Dummy values are fine with Auto constants |
| Number of observations | Number of observations that follow |
| Observer, code | Name and two-letter code |
| Site | Name, east longitude (d m s), north latitude (d m s), height (m) |
| Method etc. | Method (S, C or D; D gives RA and Dec directly), number of reference stars (empty or 0 for RA/Dec given directly), number of points, time offset (min), order of the plate constants (1 or 2), focal length (mm) |
| Trajectory points | RA (h m s) and Dec (d m s). With reference stars: the field centre and the reference stars (PPM number, magnitude, spectrum, RA, proper motion, Dec, proper motion, x, y), followed by x and y of the points |
| SBT | Interval between shutter breaks (s). With 0 no speed is computed (use V0 override) |

Your own data files are easiest to make by following the practice files
or the files written by the video analysis window. Practice data with
other dates, sites, radiants, speeds and noise can be made with
tools/make_sample.py.

## 7. Reading SonotaCo (UFOAnalyzer) CSV

Use "**Open UFO CSV…**" to open a CSV that contains R90 or R80 rows.

- Rows from different sites at the same time (within ±5 s) are grouped
  automatically, and a list of candidates is shown. Choose the event to
  reduce and press "Use selected event".

- RA and Dec are J2000. In R90 the azimuth is 0° at south and 90° at
  west. 999.9 means unknown.

- One speed is computed for each observation from the length between the
  start and end points and the duration (Dur). The time constants are
  computed automatically.

- The M\*.csv files of UFOAnalyzer cannot be read, because the site
  coordinates are encrypted. Export R90, or convert them with INF2MCSV.

## 8. Dark flight (meteorite fall prediction)

After a successful reduction (Run Reduction), the "**Dark Flight**" tab
computes the fall of fragments from the end of the luminous path to the
ground. It includes air drag (air density of the U.S. Standard
Atmosphere 1976), the change of gravity with height, the Coriolis force
and the wind. Fragmentation is not included.

### 8.1 Input

| **Item** | **Default** | **Description** |
|----|----|----|
| End speed \[km/s\] | Empty | Speed at the end of the luminous path. If empty, the mean of the last quarter of the point speeds (at least 3 points); 4.0 if there are no speeds |
| Density \[kg/m³\] | 3500 | Density of the fragments (ordinary chondrites 3000–3500) |
| Drag coefficient Cd | 0.8 | Drag coefficient (0.7–1.0 for a tumbling stone) |
| Masses \[kg, list\] | 0.01, 0.1, 1, 10 | Fragment masses to compute (separated by commas or spaces) |
| Ground elev. \[m\] | 0 | Height of the ground |
| Wind profile | Four example rows | One row per line: "height km, wind speed m/s, direction the wind blows from (north 0°, east 90°)". Values are interpolated linearly between heights. Above the top row and below the bottom row, the wind of that row is used |
| N runs | 200 | Number of Monte Carlo runs |
| σ end speed \[km/s\] | 0.3 | Scatter of the end speed (1σ) |
| σ direction \[deg\] | 0.3 | Scatter of the flight direction (1σ) |
| Ellipse mass \[kg\] | 1.0 | Fragment mass for which the error ellipse is drawn |

In the Monte Carlo runs, Cd (15%), density (10%) and wind (±3 m/s in
speed and ±10° in direction at each height) are also varied, in addition
to the speed and direction above.

### 8.2 Getting the wind

The landing points depend strongly on the wind. Press "**Fetch wind
(model / radiosonde)…**" to open a window filled in with the end point
of the luminous path and the time of the event (UTC).

| **Source** | **Content** |
|----|----|
| jma_msm+gfs (recommended) | JMA MSM (up to 100 hPa, about 16 km) and NOAA GFS above it (up to 10 hPa, about 31 km) |
| gfs / ecmwf / jma_gsm | NOAA GFS, ECMWF IFS 0.25°, JMA GSM |
| radiosonde (Wyoming) | Radiosondes from the University of Wyoming. Choose a nearby station (Tateno, Hachijojima, etc.). The 00 and 12 UTC soundings before and after the event are interpolated in time |

Press "Fetch" to download and "Use this wind" to put the profile in the
wind field. Numerical models are taken from Open-Meteo (no key needed),
and the hourly values are interpolated to the time of the event. From
the command line: python3 wind_fetch.py model 35.76 140.20 "2026-12-14
17:54".

### 8.3 Running and results

Press "**Run Dark Flight**". The map shows the luminous path, the fall
path and landing point for each mass, the Monte Carlo points, and the 1σ
and 2σ ellipses. Save the text results with "**Export DF report…**". If
the speeds show real deceleration, a mass estimated from the
deceleration (assuming a sphere) is also given in the text.

<img
src="images/DarkFlight.png"
title="DarkFlight.png" style="width:3.75in;height:3.34375in"
alt="DarkFlight.png" />

Figure 6. Dark Flight tab (practice data fbl251214_practice.bas, End
speed 4 km/s, default wind)

For practice, use the slow fireball samples/fbl251214_practice.bas with
End speed 4. The answer (ANSWERS.txt): fragments drift 14–20 km toward
an azimuth of about 60°, and the 1σ ellipse for 1 kg is about 0.7 × 0.3
km.

## 9. Deceleration and mass (Alpha-Beta tab)

After a successful reduction, the "**Alpha-Beta**" tab fits the
single-body model (Gritsevich 2009) to the deceleration and estimates
the entry and terminal masses. If the meteoroid is a single body that
does not break and the air density is ρ = 1.29 exp(−h / 7.16 km) kg/m³,
height h and speed v are related by:

> h / 7.16 km = ln α + β − ln\[(Ei(β) − Ei(β V²)) / 2\], V = v / v_e
> (v_e: speed at atmospheric entry)

| **Quantity** | **Meaning** |
|----|----|
| α (ballistic coefficient) | Proportional to the inverse of mass per cross-section (α = c_d ρ0 h0 S_e / (2 M_e sin γ), γ: slope of the trajectory). A larger α means a lighter body that decelerates higher |
| β (mass-loss parameter) | The fraction of kinetic energy that goes into ablation (β = (1 − μ) c_h v_e² / (2 c_d H\*)). A larger β means stronger ablation and a smaller final mass |
| v_e | Speed at atmospheric entry |

### 9.1 Input

| **Item** | **Default** | **Description** |
|----|----|----|
| Bulk density \[kg/m³\] | 3500 | Density of the meteoroid ρm (ordinary chondrites 3000–3500, Geminids about 2900–3000) |
| c_d·A | 1.5 | Product of drag coefficient and shape factor (about 1.5 for a sphere) |
| Shape change μ | 0.6667 | 2/3 if the shape does not change during ablation |
| Terminal speed \[km/s\] | Empty | Speed used for the terminal mass. If empty, the model speed at the end height |
| σ_L per station \[km\] | Empty | Position uncertainty of each observation, written with the names in the Report (number:code), e.g. "1:AU=0.3, 2:TA=0.05". If empty, the residual size from a first fit with equal weights is used |

### 9.2 Method

- Point times come from \<data file name\>.times.json (written by the
  video analysis window) if it exists, otherwise from "number × SBT".
  Observations without times and observations with fewer than 3 points
  are not used.

- The model speed is integrated along the trajectory (t = t0 + ∫ dL /
  v), and ln α, ln β, v_e, t0 and the time offset of each observation
  (zero for the observation with the most points) are found by
  minimizing the differences between the model position at each point
  time and the measured position.

- The height along the trajectory is a quadratic function of the length
  (for Earth's curvature). sin γ is also taken from this function.

- Masses follow Sansom et al. (2019): M_e = \[c_d A ρ0 h0 / (2 α
  ρm^(2/3) sin γ)\]³, M_t = M_e exp\[−β / (1 − μ) (1 − V_t²)\]. The
  ranges (16–84%) come from a Monte Carlo on the fit covariance.

### 9.3 Results

Press "**Run alpha-beta fit**" (a few to about ten seconds). The left
plot shows the model speed against height (black line) and the speeds of
the points (as in the Velocity tab). The right plot shows the position
residuals of each observation. The box below lists α, β and v_e with
their uncertainties, the residual RMS, the time offsets, the masses and
a table along the trajectory (time, speed, deceleration, density,
dynamic pressure). Save with "**Export alpha-beta report…**".

<img
src="images/AlphaBeta.png"
title="AlphaBeta.png" style="width:4.89583in;height:3.25in"
alt="AlphaBeta.png" />

Figure 7. Alpha-Beta tab (911204.bas, Auto constants)

Notes:

- Fragmentation is not included. For meteors that flared (broke up) on
  the way, α and β describe the whole flight as one smooth deceleration,
  and the entry mass tends to be larger than the photometric mass.

- The entry mass scales with (c_d A)³ and ρm⁻², so the assumed values
  can change it by several times. With a large β the terminal mass
  changes by orders of magnitude.

- For meteors with hardly measurable deceleration (such as the practice
  file gem251214_practice.bas), α or β sticks to a bound of the search
  range and "WARNING: … is at its bound" is shown. α, β and the masses
  then have no meaning.

- If the model speed falls below 20% of v_e before the end of the
  luminous path, "note: …" is shown. The terminal mass is then very
  uncertain.

### 9.4 Using the alpha–beta v∞ as V0

METEOR J2000 takes V0 as the mean of the speeds between neighbouring
points. Each of these speeds is a difference of two points and carries
the position errors of both, so the scatter is large (for example, 35.80
± 0.60 km/s from the 13 TK8-PZ speeds of the Geminid fireball of 14
December 2026). When "**V0 = α–β v∞**" is switched on in the main
window, V0 is the entry speed v∞ of the alpha–beta model fitted to the
positions and times of all points. Because the fit includes the
deceleration, the same fireball gives 35.47 ± 0.15 km/s, and the
uncertainties of VG and the orbital elements become about four times
smaller.

The reduction runs twice (normal reduction → alpha–beta fit → reduction
again with V0 = v∞). The trajectory does not depend on V0 and stays the
same; the radiant correction, VG and the orbit change. The fit settings
(σ_L per station, ρm, etc.) are taken from the Alpha-Beta tab. v∞
changes slightly with σ_L, so enter the position uncertainties if you
know them (if empty, the RMS of the first fit is used). The end of the
Report shows the source of V0, v∞ ± 1σ and the two VG values. If the fit
fails, the normal V0 is used and a warning is shown. scipy and point
times (times.json or SBT) are required.

## 10. Measuring from video (Video Analysis)

"**Video Analysis…**" opens the video analysis window. Work through its
five tabs from top to bottom. Use only videos you are allowed to use,
and credit the person who recorded them.

| **Tab** | **What to do** |
|----|----|
| 1 Source | Open a video file (Open video file…) or paste a URL and press "Download & open" (yt-dlp). For a long live stream, write a range such as "1:23-1:40" in Section to take only that part |
| 2 Station | Observer, code (two letters), site name, latitude, longitude and height (WGS-84). In Time reference, enter a frame number and its UTC (a frame where the seconds of the on-screen clock change is a good choice; "Frame no. = current frame" enters the current frame number). In recordings of live streams, repeated frames are found and skipped |
| 3 Calibrate | Average frames before the meteor (Mean-stack frames). Enter the approximate pointing (azimuth, altitude, horizontal field of view, rotation) and press "Set initial model". With "Pick star (click)", click 4–5 stars, choose their names and press "Fit". "Auto-refine (catalogue)" matches the bundled star catalogue (1630 stars to magnitude 5) automatically and also fits the lens distortion. Hide clocks and logos with Ignore bottom / top \[px\]. Save and load the camera model with "Save camera… / Load camera…" |
| 4 Meteor | Draw a box around the meteor with "Draw ROI", set the frame range and press "Detect". The background is subtracted, and the position and brightness of the meteor head are found in each frame. Frames with a sky flash, repeated frames and points off the line are removed automatically. Where the head is saturated, add points by clicking with "Manual point", and use "Toggle point" to include or exclude a point. Enter Peak mag to scale the light curve in magnitudes. With clouds, "Whole-frame light curve (clouds)" measures the brightness of the whole frame |
| 5 Export | "Save measurements CSV…" saves the measurements. "Add this station" adds the observation (repeat with other videos; "Import stations from .bas…" brings in other observations). "Write .bas…" writes a D-method data file, including the time constants, and loads it into the main window. The UTC of each point is saved in \<name\>.times.json (used for the WMPL comparison) |

Frames in a video are not always evenly spaced in time. When the time
intervals of the points are uneven, the file is written with SBT = 0, so
enter a speed in V0 override in the main window.

## 11. Comparing with WMPL

"**Compare with WMPL…**" also solves the loaded observations with
WesternMeteorPyLib (WMPL, Vida et al.) and lists both results side by
side: begin and end points, apparent and geocentric radiants, V0, Vg,
orbital elements, the WMPL Monte Carlo 1σ and the differences. The WMPL
plots (residuals, lag, velocity, orbit, ground track) are saved in the
output folder.

### 11.1 One-time setup

WMPL needs numpy older than version 2, so it runs in a separate
environment (example for macOS with Homebrew Python 3.11):

> cd ../external
>
> git clone --depth 1 https://github.com/wmpg/WesternMeteorPyLib.git
>
> python3.11 -m venv wmpl-venv
>
> wmpl-venv/bin/pip install "numpy\<2.0" scipy matplotlib jplephem ephem
> pytz pandas \\
>
> numba "pymsis\>=0.13" astropy pyyaml simplekml gitpython cython
> setuptools \\
>
> basemap PyQt5 paramiko watchdog pyswarms
>
> curl -o WesternMeteorPyLib/wmpl/share/de430.bsp \\
>
> https://naif.jpl.nasa.gov/pub/naif/generic_kernels/spk/planets/de430.bsp
> \# about 120 MB

Python is searched in the order: the environment variable WMPL_PYTHON →
../external/wmpl-venv → the conda environment "wmpl". The WMPL source:
WMPL_SRC → ../external/WesternMeteorPyLib.

### 11.2 Use

1.  At the top of the window, enter the WMPL Python, the output folder
    and the number of Monte Carlo runs (20 to start with; 0 for none).

2.  Check the list of observations passed to WMPL. WMPL needs **the time
    of each point**, taken from: \<data file name\>.times.json (written
    by the video analysis window), SBT (i × SBT), the UFOAnalyzer XML,
    or the start and end of the UFO CSV. Observations without times and
    plate-constant observations (x and y only) are shown as "(skipped)"
    and not used.

3.  For SonotaCo observations, add M…A.XML with "**Add UFOAnalyzer
    XML…**" to read the RA and Dec of each frame and the site
    coordinates directly. The time of frame n is "clip time + n ÷ rate",
    where rate is the frame rate, or 2 × fps for clips measured by
    interlaced field (determined from sec = (fe − fs) ÷ rate in the
    XML).

4.  Press "**Run WMPL and compare**". "Open output folder" opens the
    folder with the results.

Reading the table: the apparent radiant of METEOR J2000 is compared with
WMPL's "ground-fixed apparent radiant" converted to J2000. V0 is also
compared with the ground-fixed initial speed (the WMPL value including
Earth's rotation is on a separate row). METEOR J2000 uses the ellipsoid
chosen in the window; WMPL uses WGS-84. WMPL fits the clock offsets
between sites itself (up to ±5 s).

From the command line: python3 wmpl_bridge.py run EVENT.bas \[--xml
A.XML …\] \[--mc 100\] \[--out DIR\].

## 12. Other functions

### 12.1 Solar longitude (Solar Longitude…)

Enter year, month and day (TT, with decimals) and press "Compute" to get
the solar longitude for the equinox of date and for J2000 (replacing the
original sollong.bas).

### 12.2 Maps

The maps in the Trajectory tab and in dark flight draw land and
coastlines from the bundled land data (data/landmask.npz; about 1 km
around Japan, 0.1° elsewhere). They are redrawn in more detail when you
zoom in. No network connection is needed.

## 13. Troubleshooting

| **Problem** | **What to do** |
|----|----|
| "Cannot read date" | Write the date as "2025Y12M14/15D 23h46m30s" |
| Time constants unknown for new data | Set GST, ΔT, solar longitude and the solar table to dummy values (e.g. 0) and switch on Auto constants |
| No speed; the Velocity plot is empty | SBT is 0 or the points have no times. Enter a speed in V0 override |
| Positions slightly off although GPS or map coordinates were used | Set Ellipsoid to wgs84 (the default is bessel) |
| Dark Flight shows "Run a successful reduction first." | Run Reduction successfully first |
| Fetching the wind fails | Check the network connection. Radiosonde data are missing for some dates and times; try another station or a numerical model |
| Observations are skipped in the WMPL comparison | The points have no times. Provide times.json, enter SBT, or add the UFOAnalyzer XML |
| WMPL Python not found | Do the setup in 11.1, or write the path directly in "WMPL Python" in the window |
| Alpha-Beta shows "needs scipy" | pip install scipy |
| Alpha-Beta shows "fewer than 6 timed points" | The points have no times. Provide times.json or enter SBT |
| Alpha-Beta shows "WARNING: … is at its bound" | The deceleration is not measured. Do not use α, β or the masses (9.3) |

## Appendix. List of files

| **File** | **Content** |
|----|----|
| meteor_gui.py | Main window |
| meteor_core.py | Reading data (.bas, R90/R80 CSV) and the main calculation |
| dark_flight.py | Dark flight, fall area and error ellipses |
| alpha_beta.py | Fit of the single-body model (Gritsevich 2009) and masses (needs scipy) |
| wind_fetch.py | Wind profiles (Open-Meteo numerical models, University of Wyoming radiosondes) |
| video_gui.py, video_tools.py | Video analysis window and its calculations |
| wmpl_bridge.py, wmpl_runner.py | Comparison with WMPL (the first runs in this program's Python, the second in the WMPL environment) |
| basemap_lite.py | Maps and zoom/pan with the mouse |
| data/bright_stars.csv | Star catalogue for video calibration (BSC5, to magnitude 5) |
| data/landmask.npz | Land data for the maps |
| tools/make_sample.py | Makes practice data |
| tools/make_icon.py, tools/make_logo.py | Make the icon and the wide logo (written to data/icon/) |
| tools/n88detok.py | Converts N88-BASIC binaries to text (used to recover the original program) |
| ../samples/ | Practice data and answers (ANSWERS.txt) |
| manual/ | This manual, its build scripts and figures |
