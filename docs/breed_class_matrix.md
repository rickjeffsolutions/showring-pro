# ShowRing Pro — Breed × Class Matrix

<!-- última actualización: abril 2026, tarde en la noche, no preguntes -->
<!-- TODO: Rodrigo needs to verify the Duroc weight brackets against the 2025 NAILE spec before we push this -->
<!-- this file is source of truth for validation.go — if you change something here, change it there too. yes manually. i know. JIRA-1103 -->

---

## Overview

This document defines every supported livestock breed, the show classes available to that breed, valid weight ranges per class, and the exact error strings ShowRing Pro surfaces in the UI when an exhibitor submits garbage data. And they will. They always do.

Error message keys reference `pkg/errors/exhibit_errors.go`. Do not rename them without checking here first. Tyler renamed `ERR_WEIGHT_OOB` to `ERR_WEIGHT_EXCEEDED` last November and broke six county imports. Tyler knows what he did.

---

## Species: SWINE

### Breed: Yorkshire

| Class | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message (shown to exhibitor) |
|---|---|---|---|---|
| Market Barrow | 220 | 280 | `ERR_YORKSHIRE_MARKET_WEIGHT` | "Yorkshire market barrows must weigh between 220–280 lbs. Your entry weight of {weight} lbs is not valid for this class." |
| Market Gilt | 220 | 280 | `ERR_YORKSHIRE_GILT_WEIGHT` | "Yorkshire market gilts must weigh between 220–280 lbs. Your entry weight of {weight} lbs is not valid for this class." |
| Breeding Gilt | 150 | 275 | `ERR_YORKSHIRE_BREEDING_WEIGHT` | "Yorkshire breeding gilts must weigh between 150–275 lbs. Entry rejected." |
| Junior Boar | 175 | 300 | `ERR_YORKSHIRE_JRBOAR_WEIGHT` | "Junior boar weight {weight} lbs is outside the valid range (175–300 lbs) for Yorkshire." |

**Notes:** County fairs using the "open class" extension should also accept 180–320 for Market Barrow — see `config/fair_overrides.yaml`. Half our support tickets are from fairs that don't know this toggle exists. 절반은 그냥 이걸 모르는 거야.

---

### Breed: Duroc

| Class | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|
| Market Barrow | 230 | 290 | `ERR_DUROC_MARKET_WEIGHT` | "Duroc market barrows must weigh 230–290 lbs. Submitted: {weight} lbs." |
| Market Gilt | 225 | 285 | `ERR_DUROC_GILT_WEIGHT` | "Duroc market gilts must weigh 225–285 lbs. Submitted: {weight} lbs." |
| Breeding Gilt | 160 | 290 | `ERR_DUROC_BREEDING_WEIGHT` | "Breeding gilt weight out of range for Duroc. Expected 160–290 lbs, got {weight} lbs." |

<!-- TODO: ask Rodrigo if Duroc junior boar class is supposed to be here or if that was scrapped in the March spec update. i think it was scrapped. i'm leaving this TODO until he confirms -->

---

### Breed: Hampshire

| Class | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|
| Market Barrow | 220 | 280 | `ERR_HAMP_MARKET_WEIGHT` | "Hampshire market barrow weight {weight} lbs falls outside the valid range of 220–280 lbs." |
| Market Gilt | 215 | 275 | `ERR_HAMP_GILT_WEIGHT` | "Hampshire market gilt weight {weight} lbs falls outside the valid range of 215–275 lbs." |
| Crossbred | 220 | 290 | `ERR_HAMP_CROSSBRED_WEIGHT` | "Crossbred Hampshire class requires weight 220–290 lbs. Got {weight} lbs." |

---

### Breed: Berkshire

| Class | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|
| Market Barrow | 210 | 270 | `ERR_BERK_MARKET_WEIGHT` | "Berkshire market barrows must weigh 210–270 lbs. Entry weight {weight} lbs rejected." |
| Market Gilt | 210 | 265 | `ERR_BERK_GILT_WEIGHT` | "Berkshire market gilts must weigh 210–265 lbs. Entry weight {weight} lbs rejected." |

<!-- Berkshire crossbred class — BLOCKED since March 14. Karen from the Iowa State Extension office says they don't run it anymore but Dane County still does. keeping this row out until we figure out the override mechanism. see #441 -->

---

### Breed: Crossbred / Commercial (Any)

| Class | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|
| Market Barrow | 220 | 295 | `ERR_XBRED_SWINE_WEIGHT` | "Crossbred market barrow weight must be 220–295 lbs. Got {weight} lbs." |
| Market Gilt | 215 | 290 | `ERR_XBRED_GILT_WEIGHT` | "Crossbred market gilt weight must be 215–290 lbs. Got {weight} lbs." |

---

## Species: BEEF CATTLE

<!-- dios mío these weight ranges. every fair has their own idea. i've standardized against the AJSA guidelines but half these superintendents have never read them -->

### Breed: Angus

| Class | Min Age (months) | Max Age (months) | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|---|---|
| Junior Heifer Calf | 0 | 8 | 350 | 650 | `ERR_ANGUS_JR_HEIFER_CALF` | "Angus Junior Heifer Calf must be 0–8 months old and weigh 350–650 lbs. Got: age={age}mo, weight={weight}lbs." |
| Senior Heifer Calf | 9 | 12 | 450 | 750 | `ERR_ANGUS_SR_HEIFER_CALF` | "Angus Senior Heifer Calf must be 9–12 months old and weigh 450–750 lbs." |
| Summer Yearling Heifer | 13 | 17 | 600 | 950 | `ERR_ANGUS_SUMMER_YLG` | "Angus Summer Yearling Heifer: age must be 13–17 months, weight 600–950 lbs." |
| Junior Yearling Heifer | 18 | 20 | 700 | 1050 | `ERR_ANGUS_JR_YLG_HEIFER` | "Entry does not meet Angus Junior Yearling Heifer requirements. See showring.pro/rules/angus for full specification." |
| Senior Yearling Heifer | 21 | 24 | 800 | 1200 | `ERR_ANGUS_SR_YLG_HEIFER` | "Angus Senior Yearling Heifer must be 21–24 months and 800–1200 lbs." |
| Market Steer | 12 | 30 | 900 | 1450 | `ERR_ANGUS_STEER_WEIGHT` | "Angus market steer weight {weight} lbs is outside the valid range (900–1450 lbs)." |

---

### Breed: Hereford

| Class | Min Age (months) | Max Age (months) | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|---|---|
| Junior Heifer Calf | 0 | 8 | 325 | 620 | `ERR_HEREFORD_JR_HEIFER_CALF` | "Hereford Junior Heifer Calf: 0–8 months, 325–620 lbs required. Got age={age}mo, weight={weight}lbs." |
| Senior Heifer Calf | 9 | 12 | 440 | 730 | `ERR_HEREFORD_SR_HEIFER_CALF` | "Hereford Senior Heifer Calf requirements not met. Expected 9–12 months, 440–730 lbs." |
| Summer Yearling Heifer | 13 | 17 | 580 | 920 | `ERR_HEREFORD_SUMMER_YLG` | "Hereford Summer Yearling Heifer: 13–17 months, 580–920 lbs." |
| Market Steer | 12 | 30 | 850 | 1400 | `ERR_HEREFORD_STEER_WEIGHT` | "Hereford market steer weight {weight} lbs out of range (850–1400 lbs)." |

---

### Breed: Simmental

| Class | Min Age (months) | Max Age (months) | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|---|---|
| Junior Heifer Calf | 0 | 8 | 375 | 680 | `ERR_SIMM_JR_CALF` | "Simmental Junior Heifer Calf must be 0–8 months, 375–680 lbs." |
| Senior Heifer Calf | 9 | 12 | 480 | 780 | `ERR_SIMM_SR_CALF` | "Simmental Senior Heifer Calf: 9–12 months, 480–780 lbs required." |
| Market Steer | 12 | 30 | 950 | 1500 | `ERR_SIMM_STEER` | "Simmental market steer {weight} lbs out of range (950–1500 lbs)." |

<!-- Simmental crossbred splits — i am NOT adding those until the UI can handle the dual-registry lookup. CR-2291. someday. -->

---

### Breed: Crossbred / Commercial Steer

| Class | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|
| Lightweight | 900 | 1050 | `ERR_XBRED_BEEF_LIGHT` | "Commercial steer entry does not meet lightweight class requirements (900–1050 lbs). Got {weight} lbs." |
| Middleweight | 1051 | 1200 | `ERR_XBRED_BEEF_MID` | "Commercial steer entry does not meet middleweight class requirements (1051–1200 lbs). Got {weight} lbs." |
| Heavyweight | 1201 | 1400 | `ERR_XBRED_BEEF_HEAVY` | "Commercial steer entry does not meet heavyweight class requirements (1201–1400 lbs). Got {weight} lbs." |

---

## Species: SHEEP

<!-- спасибо Natasha за weight ranges для овец. половина из них я просто придумал -->

### Breed: Hampshire (Sheep)

| Class | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|
| Market Lamb | 100 | 150 | `ERR_HAMP_SHEEP_MARKET` | "Hampshire market lamb must weigh 100–150 lbs. Got {weight} lbs." |
| Breeding Ewe Lamb | 80 | 145 | `ERR_HAMP_SHEEP_EWE` | "Hampshire breeding ewe lamb must weigh 80–145 lbs." |
| Breeding Ram Lamb | 90 | 160 | `ERR_HAMP_SHEEP_RAM` | "Hampshire breeding ram lamb must weigh 90–160 lbs. Got {weight} lbs." |

---

### Breed: Suffolk

| Class | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|
| Market Lamb | 105 | 155 | `ERR_SUFFOLK_MARKET` | "Suffolk market lamb must weigh 105–155 lbs. Submitted weight: {weight} lbs." |
| Breeding Ewe Lamb | 85 | 150 | `ERR_SUFFOLK_EWE` | "Suffolk breeding ewe lamb must weigh 85–150 lbs." |

---

### Breed: Dorper

| Class | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|
| Market Lamb | 95 | 145 | `ERR_DORPER_MARKET` | "Dorper market lamb must weigh 95–145 lbs. Got {weight} lbs." |
| Breeding Ewe | 90 | 160 | `ERR_DORPER_EWE` | "Dorper breeding ewe must weigh 90–160 lbs." |

<!-- had a fight with the Sheboygan county superintendent about Dorper minimums. she insists 90 is wrong and it should be 85. i looked it up. it's 90. this stays at 90. -->

---

### Breed: Crossbred / Commercial Lamb

| Class | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|
| Lightweight | 90 | 115 | `ERR_XBRED_LAMB_LIGHT` | "Crossbred lamb (lightweight) must weigh 90–115 lbs. Got {weight} lbs." |
| Middleweight | 116 | 135 | `ERR_XBRED_LAMB_MID` | "Crossbred lamb (middleweight) must weigh 116–135 lbs. Got {weight} lbs." |
| Heavyweight | 136 | 160 | `ERR_XBRED_LAMB_HEAVY` | "Crossbred lamb (heavyweight) must weigh 136–160 lbs. Got {weight} lbs." |

---

## Species: GOATS

<!-- 염소 클래스는 나중에 추가할 예정 — 지금은 우선순위 아님 but here's a stub anyway -->

### Breed: Boer

| Class | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|
| Market Wether | 60 | 110 | `ERR_BOER_WETHER_WEIGHT` | "Boer market wether must weigh 60–110 lbs. Got {weight} lbs." |
| Does (Junior) | 40 | 90 | `ERR_BOER_JR_DOE` | "Boer junior doe must weigh 40–90 lbs." |
| Does (Senior) | 80 | 160 | `ERR_BOER_SR_DOE` | "Boer senior doe must weigh 80–160 lbs." |

---

### Breed: Kiko

| Class | Min Weight (lbs) | Max Weight (lbs) | Error Key | Error Message |
|---|---|---|---|---|
| Market Wether | 55 | 105 | `ERR_KIKO_WETHER` | "Kiko market wether must weigh 55–105 lbs. Got {weight} lbs." |

<!-- TODO: does anybody actually show Kiko at county level anymore? Leaving this in because the Waukesha entry system has like 3 Kiko entries a year apparently -->

---

## Global Validation Error Messages

These apply across all species and breeds before breed-specific checks run.

| Scenario | Error Key | Error Message |
|---|---|---|
| Breed not recognized | `ERR_UNKNOWN_BREED` | "The breed '{breed}' is not recognized by ShowRing Pro. Check spelling or contact your fair superintendent." |
| Class not valid for breed | `ERR_CLASS_BREED_MISMATCH` | "'{class}' is not a valid show class for {breed}. Valid classes: {valid_classes}." |
| Weight field missing | `ERR_WEIGHT_MISSING` | "Entry weight is required for this class. Please enter the animal's weigh-in weight." |
| Weight not numeric | `ERR_WEIGHT_NAN` | "Weight must be a number. '{value}' is not valid." |
| Age field missing (cattle/sheep) | `ERR_AGE_MISSING` | "Date of birth is required for {species} entries. Please enter the animal's birth date." |
| DOB in future | `ERR_DOB_FUTURE` | "Date of birth cannot be in the future. Please check the entry form." |
| Exhibitor age not eligible | `ERR_EXHIBITOR_AGE` | "Exhibitor does not meet the age requirement for this class. Junior classes require exhibitor age 8–18." |
| Duplicate tag number | `ERR_DUPLICATE_TAG` | "Tag number '{tag}' is already registered in this show. Tag numbers must be unique per show." |

---

## Adding New Breeds

1. Add breed to `pkg/breeds/registry.go` — do NOT just add to this doc and call it done, that does nothing
2. Add weight bracket constants to `pkg/breeds/{species}/{breed}_weights.go`
3. Add error keys to `pkg/errors/exhibit_errors.go`
4. Update this table
5. Write a test in `pkg/breeds/{species}/{breed}_test.go` — yes, actual tests, Tyler

<!-- if you're reading this because something broke at 11pm the night before a fair: the override system is in config/fair_overrides.yaml and you can bump weight ceilings per-fair without a deploy. you're welcome. that's why i built it that way. -->

---

*última revisión: abril 2026 — más o menos*