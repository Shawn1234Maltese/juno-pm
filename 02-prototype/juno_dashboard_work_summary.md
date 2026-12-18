# Juno Dashboard — Work Summary

**Prepared:** December 4, 2026  
**Status:** Dashboard available in the project preview; not yet published.

## Purpose

Create a graphical sample dashboard for Juno that consolidates real automobile owner feedback, shows where complaints cluster on a vehicle, and highlights an area with a recent increase in reports.

## Data source and sample

We selected the **NHTSA public complaints API** as the source and initially collected BMW i4 complaints, then expanded the sample to include i5 and i7 models.

| Product | Unique complaints | Model years represented |
|---|---:|---|
| BMW i4 | 21 | 2022, 2025 |
| BMW i5 | 30 | 2024, 2025 |
| BMW i7 | 2 | 2025 |
| **Total** | **53** | |

- Received dates span **September 30, 2022–November 13, 2026**.
- Records were deduplicated by NHTSA complaint ID, including complaints returned under multiple i4 trims.
- Feedback records include identifiers, dates, product and model year, component categories, complaint text, derived summaries and classifications, and source links.
- The expanded dataset was delivered in CSV and JSON formats; the dashboard uses a compact static snapshot rather than a live connection.
- Severity, sentiment, and summary titles were derived for the sample; they are not official NHTSA classifications.

During source research, i4talk.com was not collected because its robots policy blocks AI/data-mining access. Kaggle alternatives were compared, but licence and provenance concerns made them less suitable than the selected NHTSA source for this sample.

## Completed dashboard

The page now has three content sections: a vehicle heat map at the top and two summaries below it.

### 1. Top: vehicle complaint heat map

- A generic SUV-style wireframe sits on the left, with a compact ranked complaint-area list on the right at wider screen sizes.
- Clear **← REAR** and **FRONT →** markers, a front headlight, and a rear taillight make vehicle orientation apparent.
- Heat spots and numerical labels show complaint counts across eight vehicle zones: battery/electrical, wheels/brakes, front sensors, rear sensors/camera, drive motor, cockpit, windshield/wipers, and rear seats/child anchors.
- NHTSA component categories are mapped to representative vehicle locations; this is a visual grouping, not a diagnosis of the exact faulty part.
- Four complaints name no mapped component and are counted separately rather than placed on the vehicle.

### 2. Bottom-left: top three complaint areas

The section was first built with detailed examples, then shortened at your request to numbered areas, counts, and **3–5 representative keywords or short phrases** per area.

| Rank | Complaint area | Reports | Representative keywords |
|---|---|---:|---|
| 1 | Brakes, wheels & stability | 18 | Brake warning; sudden jerk; tire failure; stability control; steering |
| 2 | Battery & electrical | 17 | Charging failure; battery smoke; software brick; door locks; power loss |
| 3 | Front driver-assist sensors | 13 | AEB failed; lane assist jerk; sudden acceleration; parking surge |

### 3. Bottom-right: one area trending higher

The section highlights **Battery & electrical**, the area with the largest positive absolute increase in complaint count across two consecutive 90-day periods.

| Comparison period | Received-date range | Reports |
|---|---|---:|
| Previous | May 18–August 15, 2026 | 2 |
| Recent | August 16–November 13, 2026 | 4 |

This is an increase of **2 reports (+100%)**. The section includes comparison bars, affected models and model years, dated report summaries, and source links. Recent report summaries cover door-lock failure, intermittent charging failure, smoke while charging, and an emergency-braking/collision-warning incident in a complaint also categorized under electrical issues.

## Interpretation and limitations

- One complaint can count in several vehicle zones. It counts only once within each zone, even if it names multiple components mapped there. Zone totals therefore can exceed the 53 unique complaints.
- Trends use **received dates**, not incident dates, and are anchored to the snapshot's latest report—not today's date.
- The sample is small and uneven across products and model years; it is not a complete census of BMW complaints.
- An increase in reports is **not a measured vehicle failure rate**. Owner complaints are reports, not verified findings.
- NHTSA API links worked during collection, but access restrictions prevented verification of the linked NHTSA vehicle web pages.

## Validation and current scope

Earlier implementation checks included browser inspection and automated tests for component-to-zone mapping, counting, ranking, and trend-window calculations. The SUV drawing was refined to remove stray lines and improve front/rear clarity.

The requested three dashboard sections are complete. The bottom sections were initially reserved as empty space and have since been filled at your request. No live data refresh, user accounts, or database has been added, and the app has not yet been published. This summary does not change the dashboard.


![Juno dashboard Example](https://github.com/Shawn1234Maltese/juno-pm/02-prototype/Juno-Dashboard-Prototype-Image.png)
![Juno dashboard](Juno-Dashboard-Prototype-Image.png)
