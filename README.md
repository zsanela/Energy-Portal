# Energy-Portal
End-to-end commercial building energy & BAS control analytics using Python and Power BI to detect HVAC sequence faults and quantify thermal waste.
Commercial HVAC & Building Automation (BAS) Fault Detection Dashboard

Summary

An end-to-end commercial building energy and Building Automation System (BAS) analytics portfolio project built using Python (Pandas, NumPy) and Power BI (DAX). Using multi-meter hourly interval data from 10 commercial buildings, this project automates the detection of HVAC sequence-of-operation faults, evaluates occupancy setback schedules, and quantifies wasted thermal energy in kBtu.

Key Control Diagnostics & Dashboard Visuals

• Executive Fault KPIs: Tracks portfolio-wide Simultaneous Heating & Cooling Rate %, Missed Economizer Rate %, Night-to-Day Electric Ratio, and Estimated Wasted Thermal Energy (kBtu) inside a dedicated _BAS_Measures folder.
• Outdoor Air Temperature Signature (Scatter Chart): Plots normalized chilled water EUI (kBtu/sqft) against outdoor dry-bulb temperature (°F) across occupied and unoccupied modes to verify chiller balance points and expose mechanical cooling running during "free cooling" economizer conditions (45°F–60°F).
• 24-Hour BAS Occupancy & Setback Profile (Line Chart): Compares hourly average electricity demand (kWh) across weekdays and weekends (0–23 hrs) to audit fan ramp-up schedules and night setback compliance.
• Shoulder-Season Fault Timeline (Combo Chart): Tracks monthly simultaneous heating/cooling waste (kBtu) and fault rates (%) to pinpoint spring and fall deadband drift and leaking reheat valves.
• Facility BAS Audit Matrix (Table): Ranks buildings by night-to-day electric baseload ratio (>0.75 alert threshold) and wasted thermal energy to prioritize commissioning and sequence retuning.

Data Model Architecture

The Python ETL (Extract, Transform, Load) pipeline transforms wide utility meter CSVs into a clean star schema optimized for Power BI slicing and DAX time-intelligence measures:
• pbi_dim_buildings (Dimension): Building ID, site ID, primary space usage, square footage, and year built.
• pbi_fact_hourly_hvac (Fact): Hourly electricity, chilled water, and hot water readings (kWh & normalized EUI), outdoor air/dewpoint temperatures (°F), Heating/Cooling Degree Hours (Base 65°F), BAS schedule mode, and binary fault flags.
• pbi_summary_bas_audit (Summary): Pre-aggregated facility-level night-to-day electric ratios and total fault hours.




• Data Engineering & Fault Logic: Python, Pandas, NumPy, Jupyter Notebook
• Visualization: Power BI Desktop, DAX, Star-Schema Modeling
