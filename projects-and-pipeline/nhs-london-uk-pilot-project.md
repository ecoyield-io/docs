# Case Study: NHS London (SPV-Based Loan Wrapper)

## Overview

The NHS pilot is EcoYield’s first EV charging deployment, serving as a flagship example of an **SPV-based Loan Wrapper** deployment. It demonstrates our model of pairing reliable, grant-eligible infrastructure with revenue-sharing that directly benefits the NHS. 

### Protocol Architecture in Practice
* **Asset Wrapper:** The project is isolated within a dedicated SPV, with its own **Loan Manager** clone managing the debt.
* **Collateral:** 100% of the SPV shares are held as ERC-3643 tokens in the protocol escrow.
* **Repayment:** Charging revenues are automatically converted to USDC and pushed to the Lending Pool via the Loan Manager.


***

## Project Specifications

* Location: NHS Diagnostic Ward Site, UK
* System Size: 8 × twin ROLEC Quantum units (15 operational charging ports, 7 kW each)
* Power Supply: 230V AC, 50/60 Hz
* Features:
  * Dual sockets (charge two vehicles per unit)
  * Contactless payment terminal
  * LCD display screen with live status & MID-approved metering
  * OCPP 1.6 compliant for integration with back-office systems
  * RFID access + app control
* Charger Efficiency: 93%
* Standards: UK Smart Charge Point Regulations compliant, IP54/IK10 rated

***

## Financials

* Funding Requirement: $44,297 &#x20;
* Year 1 Revenue: \~$15,799 (based on 2 hrs per port per day usage)
* Annual Gross Revenue: \~$46,565
* Electricity Cost: $0.27/kWh
* User Rate: $0.61/kWh (indexed 5% annually)
* Operational Expenses (O\&M + licensing): $4,563/year
* Projected IRR: \~38.6% gross
* NHS Revenue Share: 20% (\~$3,950/year)
* Net Margin per kWh: \~$0.29
* Payback Period: \~5 years (inflation-protected revenues)

***

## Timeline

* Funding Close: Q4 2025
* Deployment Start: \~6 weeks post-funding
* Operational Date: Q1 2026

***

## Impact

* Establishes EcoYield’s first NHS partnership for EV charging.
* Generates dual value streams: investor yield + NHS revenue share.
* Supports NHS Net Zero strategy while improving site sustainability profile .
* Enhances staff, patient, and visitor EV access, encouraging adoption across healthcare estates.
* Provides a scalable blueprint for expansion to other NHS Trusts and UK public sector estates.

***

## Project Documentation

{% file src="../.gitbook/assets/Summary Report - NHS EV Charging Station.pdf" %}

{% file src="../.gitbook/assets/EV Charger - Quantum Data Sheet.pdf" %}

{% file src="../.gitbook/assets/Academic Paper - Modelling EV Charging Infrastructure in NHS Trusts.pdf" %}

{% file src="../.gitbook/assets/Financial Spreadsheet - NHS, EV Charging Station.xlsx" %}
