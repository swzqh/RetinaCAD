# Input definitions

The fixed A3 model uses these 14 keys in the manifest's order.

| Key | Measurement | Unit or coding |
| --- | --- | --- |
| `Age` | Age | years |
| `Male` | Male sex | 0=female; 1=male |
| `HTN` | Hypertension | 0=no; 1=yes |
| `DM` | Diabetes mellitus | 0=no; 1=yes |
| `Smoke` | Smoking | 0=no; 1=yes, using the study definition |
| `LVEF_pct` | Left ventricular ejection fraction | % |
| `LVMI_g_m2` | Left ventricular mass index | g/m² |
| `RWT` | Relative wall thickness | unitless |
| `LVDdI_mm_m2` | Indexed LV end-diastolic diameter | mm/m² |
| `ratio_AV_DF` | Median arterial distance factor divided by median venous distance factor | unitless |
| `ELM_ISOS_OuterRing_um` | Mean external limiting membrane to ellipsoid zone thickness in the 3–6 mm annulus | µm |
| `RPE_Mean_um` | Overall mean retinal pigment epithelium thickness | µm |
| `L2ParaFovea` | Deep parafoveal vessel density (1–3 mm annulus) | % |
| `L2PeriFovea` | Deep perifoveal vessel density (3–6 mm annulus) | % |

Distance factor is vessel path length divided by chord length. `ratio_AV_DF` describes relative arterial and venous tortuosity, not fractal dimension. The application rounds the ratio to four decimal places and outer-ring ELM–IS/OS thickness to 0.1 µm, matching the study analysis.

Use left-eye imaging measurements. ELM–IS/OS is the distance between the manually marked external limiting membrane and the ellipsoid zone at the inner/outer segment junction. RPE thickness is the overall mean from the structural OCT segmentation. OCTA values retain the device-output percentage scale; do not divide by 100. L2 is the device-defined deep vascular complex. Parafoveal and perifoveal annuli have diameters of 1–3 mm and 3–6 mm, respectively.

All keys must be present. The inference service permits explicit missing values only for `LVMI_g_m2` and `RWT`, handled by the fitted TabPFN preprocessing. The desktop interface requests complete measurements.

The outcome is study-defined coronary disease at assessment: at least 20% fixed luminal stenosis in a major epicardial coronary artery or evaluable branch. It is not a future-event risk estimate.
