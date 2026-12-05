---
title: "Real Estate Economics & Landlord-Tenant Alignment"
version: "0.2.1"
canonical: "https://www.ainativeoffice.org/medical/sections/economics/"
---
# Real Estate Economics & Landlord-Tenant Alignment

> From *Sovereign Clinical AI Edge Infrastructure* — Version 0.2.1 — RFC. Canonical URL: https://www.ainativeoffice.org/medical/sections/economics/

An underwriting sensitivity analysis for infrastructure-enhanced Medical Office Buildings, and the colocation compute service model.

Integrating sovereign edge compute changes the commercial real estate underwriting profile of suburban and retail Medical Office Buildings. Traditional suburban office assets face market headwinds and softening valuations, often trading at capitalization rates between 7.50% and 8.50%. Specialized Medical Office Buildings have historically transacted at tighter rates — observed ranges of roughly 6.00% to 6.50% — attributed to tenant retention, physical build-out investment, and lease stability. Those are observed market spreads across a class of assets, not a rate an individual building acquires by installing infrastructure.

The value mechanism this specification claims is operational rather than mechanical. Infrastructure-enhanced build-out creates value through three channels a lender or appraiser can diligence directly: expansion of Net Operating Income through premium rents and compute capacity fees; longer effective lease duration and lower renewal risk, because a practice whose clinical workflow depends on in-building silicon can face higher switching costs than one whose fit-out is millwork and cabling; and access to specialized healthcare debt pools priced against licensed medical tenancy. Capitalization rates are set by the buyer pool at the moment of sale and are a function of submarket liquidity, tenant credit, lease term, and prevailing rates — none of which a landlord controls. Any cap-rate improvement is therefore an underwriting hypothesis to be sensitivity-tested per asset, and the analysis that follows is presented as a sensitivity model rather than a projection.

### Underwriting Sensitivity Analysis for Infrastructure-Enhanced MOBs

The following is a sensitivity analysis, not a forecast. It illustrates how value responds to two independent variables — Net Operating Income and exit capitalization rate — and it is included so that a reader can see how much of the headline outcome depends on the rate assumption rather than on operating performance. No party to this specification represents that any particular cell will be realized.

Take a 50,000-square-foot asset generating a baseline Net Operating Income of $2,000,000. Underwritten as commodity suburban office at an 8.00% cap rate, it supports a valuation near $25,000,000. Assume the sovereign edge build-out — enclave, three-phase power, liquid-cooling hookups, dark fiber — supports premium rents and compute capacity fees that lift NOI to $2,250,000. Holding the cap rate flat at 8.00%, that NOI gain alone produces roughly $28,125,000: an increase of about $3,125,000 attributable, in this illustration, to operations, and the portion of the outcome most directly driven by the landlord's execution.

$$V = \frac{\text{NOI}}{r_{\text{cap}}}$$

Operating contribution, holding the rate constant: $$\Delta V_{\text{NOI}} = \frac{2{,}250{,}000}{0.0800} - \frac{2{,}000{,}000}{0.0800} \approx \$3{,}125{,}000$$

| Exit Cap Rate Scenario | Valuation at $2.25M NOI | Change vs. $25M Baseline | Underwriting Interpretation |
| --- | --- | --- | --- |
| 8.50% — rate widening | $26,470,588 | +$1,470,588 | Operating gains partially offset by a softer exit market; the build-out may still help protect basis. |
| 8.00% — no rate movement | $28,125,000 | +$3,125,000 | The base case. In this illustration, attributable to NOI expansion with the rate held constant. |
| 7.00% — partial re-rating | $32,142,857 | +$7,142,857 | Assumes the asset is recognized as medical rather than commodity office by a competitive bidder set. |
| 6.25% — full medical re-rating | $36,000,000 | +$11,000,000 | Upper bound. Requires the asset to clear at the tight end of observed MOB pricing — an outcome contingent on market conditions, not on infrastructure. |

The spread across these scenarios is the point. Roughly $3.1 million of the range is earned through NOI expansion and is diligenceable from the rent roll and the compute service agreements. The remaining $7.9 million between the base case and the upper bound is a function of the exit cap rate, which the owner does not control and which no build-out guarantees. Institutional underwriting should credit the operating case, treat any re-rating as optionality rather than basis, and stress the analysis at a widened rate to confirm the investment survives an unfavorable exit. Sensitivity to the rate assumption should be disclosed to lenders and equity partners rather than compressed into a single headline valuation.

The shift may also improve Commercial Mortgage-Backed Securities debt underwriting. Lenders evaluate risk using the Debt Service Coverage Ratio; an asset deriving more than 50% of spatial allocation or NOI from licensed healthcare tenants may qualify for institutional medical-office debt pools, which have been offered at lower rates (illustratively 6.20%–6.50% versus 7.00%+ for standard office), longer amortization, and higher loan-to-value limits — which can lower the property owner's capital cost. Terms depend on the lender and on market conditions at the time of financing.

### The Colocation Compute Service Model

To monetize sovereign compute, property owners can move beyond conventional square-footage leasing toward an AI-Native colocation model.

| Leasing Metric | Traditional Commercial Lease | AI-Native Colocation Compute Service Model |
| --- | --- | --- |
| Primary Billing Metric | Dollars per rentable square foot ($/RSF/year) | Allocated compute power & infrastructure ($/kW/month) |
| Capital Improvement | Tenant finances complete interior fit-out | Landlord constructs STC-55 shell, liquid loop, and power envelope |
| Revenue Stability | Fixed base rent with 2.5%–3.0% annual escalations | Tiered structure combining land rent with compute capacity fees |
| Tenant Relocation Risk | Moderate; tenant can relocate at lease expiration | Lower; integration with localized compute and sensors raises the cost of relocating |

Under this model the operator leases physical real estate at market rates and bills dedicated power capacity, direct liquid-cooling hookups, high-speed local fiber, and secure space within the STC-55 enclave on a $/kW/month basis. The infrastructure integration can make relocation costlier for the tenant than under a conventional lease.

### Infrastructure, MEP & Sustainability (ESG)

The energy efficiency of compute infrastructure is measured by Power Usage Effectiveness — total facility energy divided by energy delivered to compute hardware. Legacy air-cooled server closets often run inefficiently, with PUE between 1.6 and 2.0. Deploying Direct-to-Chip liquid cooling within the sovereign enclave can reduce auxiliary cooling power substantially, with a design target of facility PUE below 1.15.

Liquid cooling also unlocks building-level thermal reclamation. Coolant circulating across D2C cold plates exits the rack as heated fluid between 110°F and 130°F. Rather than dissipating this energy through external cooling towers, the closed-loop system routes heated glycol through a liquid-to-liquid heat exchanger into the building's mechanical systems — feeding hydronic perimeter heating and snow-melt loops. Converting server exhaust into usable building energy can reduce heating costs and may support GRESB and ENERGY STAR ratings, presenting institutional investors with a more energy-efficient healthcare asset.
