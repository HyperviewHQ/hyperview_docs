(carbon-footprint-methodology-doc)=

# Carbon Footprint Report Methodology

This topic describes the methodology used by the Carbon Footprint report (*Reports → Carbon Footprint → Methodology*).

:::{note}
Carbon footprint reporting requires the Reporting add-on. Only licensed instances will have relevant features. To confirm if you have a Reporting license, check the License page (*Settings → License*, Administrator-only).
:::

:::{note}
Please be aware that widgets on the Carbon Footprint report that display MTCO2e data incorporate Carbon Emission offsets. To enhance the accuracy of this data, it is essential for users to specify their carbon emission offset percentage. This adjustment can be made by setting the Average Scope 2 Carbon Offset (%) property value on locations:

**Information > Properties > Average Scope 2 Carbon Offset (%)**
:::

## Calculations

Calculations are based on sensor values from the selected location.

**Scope 2 Carbon Emission Equivalent (MTCO2e):** (Total Energy Consumption in kWh × Emission Factor) / 1,000.

- **Energy Consumption:** Obtained from the Average kWh By Day sensor.
- **Emission Factor:** Represents CO2e emissions per unit of energy consumed, with the current factor at 0.402757. Source: EPA.
- **Division by 1000:** Converts kilograms to metric tons.

**Scope 2 Carbon Emission Equivalent With Offset (MTCO2e):** Scope 2 Carbon Emission Equivalent (MTCO2e) × Average Scope 2 Carbon Offset (%) property value.

**PUE:** The PUE Sensor value is determined by the PUE Setting property value:

- PUE 1 (Total Facility Power / Sum IT Energy Based on UPS Output Total Power)
- PUE 2 (Total Facility Power / Sum IT Energy Based on PDU/RPP Output Total Power)
- PUE 3 (Total Facility Power / Sum IT Energy Based on Rack Total Power)

## Your Carbon Emission Summary

**Estimated Carbon Emission:** Sum of Scope 2 Carbon Emission Equivalent (MTCO2e) sensor values for the selected location over the selected time period.

**Estimated Carbon Emission With Offsets:** Sum of Scope 2 Carbon Emission Equivalent With Offset (MTCO2e) sensor values for the selected location over the selected time period.

**You Saved Value:** Difference between Estimated Carbon Emission and Estimated Carbon Emission With Offsets.

**Savings Equivalents:** Converts carbon savings into equivalent environmental impacts (e.g., miles driven, forest area for CO2 absorption). Source: EPA.

## Historical Carbon Footprint

**Emissions Value:** Daily Scope 2 Carbon Emission Equivalent With Offset (MTCO2e) sensor values for the selected location over the selected time period.

## Workload-specific CO2 Impact

**Workload Type Specific MTCO2e Calculation:** Sum of the Estimated Carbon Emission With Offsets by rack Workload Type for the selected location over the selected time period.

## Energy Efficiency Index

**PUE Value:** Average PUE of the selected location over the selected time period.

## Historical PUE

**Historical PUE Value:** Average daily PUE sensor values for the selected location over the selected time period.

## Additional information

### Handling missing data

In our methodology, we acknowledge that there are scenarios where power-related data may be unavailable for certain assets within a data center. This could arise from a variety of situations.

**Absence of Sensors:** Some older or less sophisticated equipment may not have integrated sensors capable of measuring power usage.

**Data Transmission Issues:** Interruptions or failures in data transmission systems can lead to gaps in the collected data.

**Maintenance and Downtime:** Regular maintenance or unexpected downtime of assets can result in periods where no data is recorded.

### Scope 1, 2, and 3 emissions

**Scope 1 Emissions:** These are direct emissions that result from activities a data center has direct control over. For data centers, this typically includes emissions from onsite power generation and other operational sources that are directly owned or managed by the data center. Scope 1 emissions are considered the most controllable and include sources like CO2 emissions from generators within the data center itself.

**Scope 2 Emissions:** These are indirect emissions that result from the production of energy used by the data center. This includes emissions from electricity, steam, or chilled water provided to the data center. It's often categorized as an indirect impact as it's related to the data center's energy consumption but occurs outside its direct control.

**Scope 3 Emissions:** Scope 3 emissions are broader and encompass indirect emissions beyond energy production, such as supply chain emissions, transportation, and more. While data centers may have less direct influence over these emissions, addressing them is crucial for a comprehensive sustainability strategy. Strategies to reduce Scope 3 emissions in data centers include using renewable energy, optimizing supply chains, and minimizing transportation impacts.

### External resources

- [Emissions & Generation Resource Integrated Database (eGRID)](https://www.epa.gov/egrid)
- [Greenhouse Gas Equivalencies Calculator | US EPA](https://www.epa.gov/energy/greenhouse-gas-equivalencies-calculator)
