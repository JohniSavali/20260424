
# ARIA v6.0 Validated Disaster Report

**Remote Sensing Analysis & Validation Authority (ARIA)**  
Case Study: Matai'an Barrier Lake, Taiwan  
Institution: National Taiwan University (NTU) — Remote Sensing Lab  
Report generated: 2026-04-24 11:42

---

## Executive Summary

A temporary barrier lake formed in the Matai'an valley (eastern Taiwan) during Typhoon Colo
(August 2025) when typhoon-triggered landslides blocked the river drainage. Sentinel-2 L2A
change detection using ΔNDWI (Pre→Mid) with an optimized threshold of 0.15
detected an inundation core area of **15.34 km²** with high confidence. Validation
against 60 instructor-corrected ground truth points yielded an Overall Accuracy of
**86.7%** and a Cohen's Kappa of **0.673** (Substantial agreement).
**Recommendation:** High-confidence zones should be treated as evacuation-priority areas;
low-confidence zones require field surveys before declaring safety.

---

## 1. Study Area & Temporal Coverage

| Parameter | Value |
|-----------|-------|
| Region | Matai'an, Hualien County, Taiwan |
| BBOX (W/S/E/N) | 121.28° / 23.56° / 121.52° / 23.76° |
| Scene Resolution | 10 m (Sentinel-2 L2A) |
| Pre-event (Baseline) | June 2025 | Cloud: 8.501057% |
| Mid-event (Lake Peak) | September 2025 |
| Post-event (Recovery) | October 2025 |

---

## 2. Change Detection Analysis

### Spectral Indices
Three indices were computed for all three scenes:

- **NDVI** = (NIR − Red) / (NIR + Red): Vegetation health indicator.  
  ΔNDVI (Pre→Mid) was negative in the lake area, confirming vegetation submergence.

- **NDWI** = (Green − NIR) / (Green + NIR): Water body detector.  
  ΔNDWI was strongly positive (+0.12 to +0.30) at the barrier lake site, making this
  the most reliable index for detecting inundation.

- **BSI** = ((SWIR+Red)−(NIR+Blue)) / ((SWIR+Red)+(NIR+Blue)): Bare soil / debris indicator.  
  ΔBSI was elevated along the landslide-affected slopes surrounding the lake,
  consistent with mass wasting that created the barrier.

### Cloud Masking
SCL (Scene Classification Layer) masking was applied before analysis. Without masking,
cloud shadows in the Mid-event scene create "phantom water" — false NDWI spikes that inflate
inundation area by **15,107 pixels (1.51 km²)**.
Post-masking, the signal is spatially confined to the true valley floor inundation.

---

## 3. Threshold Optimization

Seven ΔNDWI thresholds were swept (0.05 – 0.20). Performance at each:

|   Threshold |   TP |   FP |   TN |   FN |   PA (Recall) |   UA (Precision) |     F1 |
|------------:|-----:|-----:|-----:|-----:|--------------:|-----------------:|-------:|
|        0.05 |   13 |   11 |   34 |    2 |        0.8667 |           0.5417 | 0.6667 |
|        0.08 |   13 |   10 |   35 |    2 |        0.8667 |           0.5652 | 0.6842 |
|        0.1  |   13 |    8 |   37 |    2 |        0.8667 |           0.619  | 0.7222 |
|        0.12 |   13 |    7 |   38 |    2 |        0.8667 |           0.65   | 0.7429 |
|        0.15 |   13 |    6 |   39 |    2 |        0.8667 |           0.6842 | 0.7647 |
|        0.18 |   12 |    6 |   39 |    3 |        0.8    |           0.6667 | 0.7273 |
|        0.2  |   12 |    6 |   39 |    3 |        0.8    |           0.6667 | 0.7273 |

**Best threshold: ΔNDWI > 0.15** with F1 = 0.7647.  
At this threshold, PA = 86.7% and UA = 68.4%, providing a well-balanced
detection: sufficient sensitivity for evacuation planning without excessive false alarms.

---

## 4. Accuracy Assessment

| Metric | Value | Interpretation |
|--------|-------|----------------|
| Overall Accuracy (OA) | 86.7% | 86.7% of all 60 validation points correctly classified |
| Producer's Accuracy (PA) | 86.7% | Detected 86.7% of actual lake pixels; missed 13.3% |
| User's Accuracy (UA) | 68.4% | 68.4% of predicted lake pixels were truly water |
| F1-Score | 0.765 | Balanced accuracy metric |
| Cohen's Kappa | 0.673 | Substantial agreement beyond chance |

Confusion matrix: TP=13, FP=6, FN=2, TN=39.

---

## 5. Confidence Zones

| Zone | ΔNDWI Range | Area (km²) | Operational Meaning |
|------|-------------|------------|---------------------|
| Zone 1 — High Confidence | > 0.225 | 15.34 | Evacuate immediately |
| Zone 2 — Low Confidence  | 0.150 – 0.225 | 11.14 | Field survey required |
| Zone 3 — No Detection    | ≤ 0.150 | 393.24 | Safe for reconstruction |
| **Total Study Area** | | **419.72** | |

---

## 6. Recommendations

1. **Evacuation Priority**: High-confidence zones (15.34 km²) represent confirmed
   inundation and should be treated as danger zones.
2. **Ground Survey**: Low-confidence zones (11.14 km²) show borderline NDWI signals —
   field inspection is required before clearing these areas.
3. **Recovery Timeline**: Post-event (October) ΔNDWI returns toward baseline, suggesting the
   lake has drained. Recovery operations can begin in verified No-Detection zones.
4. **Threshold Sensitivity**: PA = 86.7% means 13.3% of actual water may
   be missed — planners should treat low-confidence zones conservatively.

---
*Report generated by ARIA v6.0 — Automated Remote Imaging Auditor*
