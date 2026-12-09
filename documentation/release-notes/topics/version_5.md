# Version 5

## Hyperview 5.7 (October 05, 2026)

```{raw} html
<div class="pb-3">
<div style="padding:56.25% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/1238416420?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture; clipboard-write; encrypted-media; web-share" referrerpolicy="strict-origin-when-cross-origin" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="Hyperview DCIM 5.7 Software Release"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>
</div>
```

This section covers significant changes and bug fixes in Hyperview 5.7.x since version 5.6.x

:::{important}

1. This release has changes and improvements to the Data Collector software. We strongly recommend updating your installed Data Collectors to the latest version to maintain an optimal monitoring and discovery experience.
2. "Sign in with Microsoft" is deprecated and will be supported until December 2026. All single sign-on functionality has moved to SAML 2.0. See the {ref}`Entra ID SAML configuration guide<entra-id-saml-configuration-doc>` to migrate.
   :::

### New Feature: Connectivity Visualization (Phase 1)

The first phase of connectivity visualization has been added to the product. Circuits have a new Network Path tab that shows the assets and connections that make up the circuit. Users can select an asset or connection to view more information about it, and export the network path as a JPG, PDF, or PNG. See {ref}`Circuit Network Path<circuit-network-path-doc>` for more information.

### New Feature: Custom Sensors

Users can now create custom sensors, which are numeric sensors whose values are calculated from a formula that uses other sensors as inputs. Custom sensors can be managed from the new Custom Sensors page (_Assets → Custom Sensors_). See {ref}`Custom sensors<custom-sensors-doc>` for more information.

### Enhanced Feature: Floor Plan Layout

- A new Fluid Heat Map is available as a **beta**.
- Assets, tiles, and shapes can now be aligned with each other.
- Row and column headers are now sticky.
- Row and column labels now support templates.
- The pan and zoom of a layout can now be saved.
- Multiple custom properties can now be selected at the same time.

### New Feature: Rack Temperature Heat Map

Racks can now display a temperature heat map in the 2D, 3D, and rack elevation views.

### Enhanced Feature: Notification - Alarm Policies

Added "Warning only" as an option for alarm policies.

### Enhanced Feature: Multi-tab Support

- Multi-tab support has been improved across the application.
- UX helpers have been added to open a page or information in a new tab.

### Enhanced Feature: Single Sign-On

"Sign in with Microsoft" is deprecated, and all single sign-on functionality has moved to SAML 2.0. A quick start guide for setting up Microsoft Entra ID is available. See the {ref}`Entra ID SAML configuration guide<entra-id-saml-configuration-doc>` for more information.

### Enhanced Feature: Advanced Search

Advanced Search now supports exact and substring matches.

### Enhanced Feature: Battery Bank

- Battery Bank support has been improved. Smaller, rackable models can now be racked using a user model.
- Ohm is now a supported sensor measurement unit.
- Bank voltage and resistance sensor types have been added to the supported sensors.

### Enhanced Feature: Modbus Monitoring

- Modbus monitoring has been enhanced to support a large number of assets and sensors.
- Corresponding improvements were made to the monitoring pipeline to allow greater sensor throughput and frequency.

### Enhanced Feature: Data Collector

Podman is now fully supported by the Data Collector installer. See {ref}`Setting up Data Collectors<setting-up-data-collectors-doc>` for more information.

### Notable bug fixes

- **AS-14955** Fixed a bug that caused token refresh to fail if multiple application tabs are open in Chromium-based browsers.
- **AS-18331** Fixed a bug that caused the Asset Tracker grid to not be sorted chronologically.
- **AS-19807** Fixed a bug that caused the Rack Space Availability and Rack Space KPIs widgets to not display an alert when the required sensors are missing or when the user does not have access to the sensors.
- **AS-19818** Fixed a bug that can cause custom models added to the catalog to fail validation.
- **AS-20608** Fixed a bug that, under certain conditions, may cause changes to the Sensor Monitoring setting to fail to save.
- **AS-21050** Fixed a bug that, under certain conditions, could cause daily sensor summaries to fail to calculate.
- **AS-21110** Fixed a bug that caused the Rated Power property to fail to display on the PDU and RPP asset type properties page.

### Changes in version 5.7.1

- **AS-21196** Updated backend dependency packages.

### Changes in version 5.7.2

- **AS-21262** Fixed a bug that reduced the efficiency of background task lookups.
- **AS-21264** Fixed a bug that could cause a segfault under certain conditions.
- **AS-21266** Updated backend dependency packages.

### Changes in version 5.7.3

- **AS-21297** Optimized database connection configuration.
- **AS-21310** Added various optimizations to steady-state internal application tasks.
- **AS-21317** Updated backend dependency packages.

### Changes in version 5.7.4

- **AS-21340** Fixed a bug that could cause errors when viewing circuit connections.
- **AS-21344** Fixed a bug that could cause errors when searching for assets with multiple serial numbers.
- **AS-21345** Updated backend dependency packages.
- **AS-21347** Added a warning to the SAML domain field.
- **AS-21349** Fixed a bug that under certain conditions could cause certain grid data to be out of date.

### Changes in version 5.7.5

- **AS-21414** Fixed a bug that could allow a non-administrator authenticated user to create an API Client.
- **AS-21427** Updated dependency packages.

### Changes in version 5.7.6

- **AS-21431** Improved data collector authentication workflow.
- **AS-21442** Updated dependency packages.

## Hyperview 5.6 (June 02, 2026)

This section covers significant changes and bug fixes in Hyperview 5.6.x since version 5.5.x

:::{important}

1. This release has changes and improvements to the Data Collector software. We strongly recommend updating your installed Data Collectors to the latest version to maintain an optimal monitoring and discovery experience.
2. Customers using Hyperview's open-source tools, such as hvcli, must update to the latest version.
   :::

### Enhanced Feature: Modbus and BACnet definitions

- Modbus and BACnet definitions have an optional description field that can be used by customers.
- Modbus and BACnet numeric sensors can now support offset and multiplier calculations.
- Modbus and BACnet definitions have a new tab that shows the associated assets.
- Modbus definitions can now allow you to address multiple device addresses for the same asset.

### Enhanced Feature: New power-providing assets

The following new asset types have been added to the product.

- Battery Bank
- Switchboard
- Switchgear

### Other notable changes and improvements

- To help with troubleshooting and verification of SNMP-based sensors, the Sensor List and Sensor Search have the option to display OID.

### Notable bug fixes

- **AS-20086** Fixed a bug that could cause the asset audit page to display Dashboard links for unsupported asset types.
- **AS-20327** Fixed a bug that could cause the dashboard Auto-Refresh to freeze.
- **AS-20584** Fixed a bug that could cause component asset sensors to not be returned in Advanced Search results when filtering.

### Changes in version 5.6.1

- **AS-20634** Fixed a bug that could cause Advanced Search to not return results when filtering on multiple properties.
- **AS-20635** Fixed a bug that could cause the PDU/RPP layout to not show when merging PDU/RPP assets.
- **AS-20654** Exposed AssetTracker internal batch polling configuration so it can be set by advanced users and Hyperview support.

### Changes in version 5.6.2

- **AS-20660** Fixed a bug that could cause the asset monitoring state to not save under certain conditions.
- **AS-20696** Fixed a bug that could cause an asset with Modbus components to save with the wrong address under certain conditions.

### Changes in version 5.6.3

- **AS-20713** Updated frontend dependency packages.
- **AS-20714** Updated backend dependency packages.

### Changes in version 5.6.4

- **AS-20718** Fixed a bug that could cause the wrong Modbus slave address to be used for polling Modbus-based sensors when Modbus components are used.

### Changes in version 5.6.5

- **AS-20733** Fixed a bug that could cause the sensor access policy changes to not be updated in the sensor search index under certain conditions.

### Changes in version 5.6.6

- **AS-20777** Updated in-memory database connection settings

### Changes in version 5.6.7

- **AS-14705** Fixed a bug that could cause grid labels to overlap if the user creates a large grid in a small window
- **AS-20481** Fixed a bug in search where applying a Rack type filter also adds a Rack PDU type filter in Advanced Search
- **AS-20836** General dependency updates
- **AS-20841** Extended sensor linking to allow users to link energy and dry contact sensors to other assets

### Changes in version 5.6.8

- **AS-20890** Added improvements to the service health check subsystem
- **AS-20891** Added improvements to the Job management subsystem
- **AS-20896** Added improvements to the service liveness check subsystem

## Hyperview 5.5 (April 08, 2026)

```{raw} html
<div class="pb-3">
<div style="padding:56.25% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/1185461092?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture; clipboard-write; encrypted-media; web-share" referrerpolicy="strict-origin-when-cross-origin" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="Hyperview DCIM 5.5 Software Release"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>
</div>
```

This section covers significant changes and bug fixes in Hyperview 5.5.x since version 5.4.x

:::{important}

1. This release has changes and improvements to the Data Collector software. We strongly recommend updating your installed Data Collectors to the latest version to maintain an optimal monitoring and discovery experience.
2. Customers using Hyperview's open-source tools, such as hvcli, must update to the latest version.
   :::

### Enhanced Feature: SAML 2.0 Single Sign-On Support

Hyperview administrators can now configure a SAML 2.0 compliant IdP for single sign-on. This is in addition to the built-in "Sign in with Microsoft" functionality, which uses OpenID Connect.

### Enhanced Feature: Advanced Search

- A new Sensor Search section was added to Advanced Search. Users will be able to use this new functionality to manage sensors in bulk and search for sensors across all asset types.
- The Asset Type filter in Advanced Search has been enhanced to support selecting multiple types at the same time.
- Component serial numbers have been separated from asset serial numbers.
- Custom properties from Business Entities can be added to Advanced Search columns and can be used in search filters.

### Enhanced Feature: Notification - Alarm Policies

Alarm policies have been enhanced to allow users to select individual sensor thresholds if the policy includes the Sensor Threshold category. This will allow administrators to be more precise when creating these policies.

### Enhanced Feature: Bulk update access policies for Connectivity and Business Entities

Administrators can now update Access Policies in bulk for Business Entities, Connections, and Circuits.

### Enhanced Licensed Feature: Rack Security - TANlock Support

Support for TANlock Smart Rack/Cabinet locks has been improved to include remote unlocking of a Rack door from Hyperview.

:::{note}
This feature requires the "Control" add-on. It can only be accessed by users with the appropriate role and access to the asset.
:::

### New Feature: Status Page

Platform Status is now accessible via the product's help menu. Users can subscribe to the latest operational updates on the Hyperview platform.

### Other notable changes and improvements

- The Location Rack Power Ranking - Top 10 Widget was enhanced to handle long names in a better way.
- The Credentials grid now has an optional column to show the assets that use the credential for control operations.
- Document management has been enhanced to scan any uploaded documents for malware.
- Enhanced the rack elevation view to provide more information when an asset is clicked.

### Notable bug fixes

- **AS-19787** Fixed a bug that suppressed an error message to the user if the layout background image dimensions are too large.
- **AS-19986** Fixed a bug that prevented devices with an updated direction from being placed near the border of auto-generated Layout grids.
- **AS-19988** Fixed a bug that caused connection bulk import to fail if the connection name is missing.
- **AS-20193** Fixed a bug that required users to set unnecessary properties when adding custom patch panel models to the Hyperview Catalog.

### Changes in version 5.5.1

- **AS-20362** Fixed a bug that caused some notifications not to be sent under certain conditions.

### Changes in version 5.5.2

- **AS-20409** Update package dependencies.

### Changes in version 5.5.3

- **AS-20433** Updated search indexer to improve speed.

### Changes in version 5.5.4

- **AS-20366** Fixed a bug that could cause increased memory usage.

### Changes in version 5.5.5

- **AS-20536** Update Data Collector package dependencies.
- **AS-20537** Update application package dependencies.

## Hyperview 5.4 (January 23, 2026)

```{raw} html
<div class="pb-3">
<div style="padding:56.25% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/1163397174?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture; clipboard-write; encrypted-media; web-share" referrerpolicy="strict-origin-when-cross-origin" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="Hyperview DCIM 5.4 Software Release"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>
</div>
```

This section covers significant changes and bug fixes in Hyperview 5.4.x since version 5.3.x

:::{important}

1. This release has changes and improvements to the Data Collector software. We strongly recommend updating your installed Data Collectors to the latest version to maintain an optimal monitoring and discovery experience.
2. Customers using Hyperview's open-source tools, such as hvcli, must update to the latest version.
3. To ensure the new "Access Policy" column displays in the correct order within the Sensors List, users may need to clear their browser cache.
   :::

### Enhanced Feature: Sensor Management

Sensor management has been enhanced to support per-sensor access control. This is useful when customers want to limit user access to specific sensors on assets.

### Enhanced Feature: BACnet Monitoring

BACnet/IP monitoring has been enhanced to support more complicated network topologies.

:::{note}
Customers must update to 5.4.x version of the Data Collector to take advantage of these improvements.
:::

### Enhanced Feature: Location Dashboard Widgets

The following new widgets have been added to the Location Dashboard:

1. Rack Power Ranking - Top 10: The current top 10 racks by power consumption.
2. Power Usage: Total Facility Power to the IT Energy line graph.
3. Average Temperature: Location Average Temperature over time line graph.
4. Average Humidity: Location Average Humidity over time line graph.

The widgets can also be added to any custom Location dashboard.

### Enhanced Feature: Quick & Advanced Search

An exact/fuzzy match search toggle has been added to the search bar in Quick and Advanced Search.

The Advanced Search query builder was enhanced to add an “Is Equal to Any Of” filter. This will allow users to create searches that could match multiple potential values to a property or custom property. E.g., Matching a set of possible serial numbers.

### Enhanced Feature: Location Layout View

The Location Layout View has been enhanced to allow users to visualize business entities on the layout. E.g., to visualize the racks owned by various departments in the organization.

### Enhanced Feature: Alarm Event Management

SNMP Trap alarm events have been enhanced with an extra action to display the raw trap variable data coming from the device. This is useful when troubleshooting any SNMP Trap-related issues, such as Unknown Traps.

### Enhanced Feature: Sensor Data Export

Sensor data export has been enhanced to include an additional option to convert the reading timestamps to local time.

### Enhanced Feature: Firmware Management

Firmware management interfaces and data grids have been enhanced to display if a device is configured for firmware update control operations. A bulk action has been added to allow users to update the device control operations credentials from the firmware management interface.

### Enhanced Feature: AssetTracker

Hardware support for AssetTracker has been improved:

1. The C68 Expansion Hub is now supported.
2. Single and dual-door sensors are now supported. Dual-door sensors are supported only with the C68 Expansion Hub.

**Door Status Sensor** was added as a new standard asset property on racks, with a default of _None_. Where applicable, Hyperview users must set it to the correct option.

:::{important}
The C68 Expansion Hub and door sensors may not be compatible with older gateways or older firmware versions. Please ensure that the gateway hardware and firmware have appropriate support.
:::

### Other notable changes and improvements

- PDUs/RPPs can be bulk-imported with a dedicated template.
- Various areas of the product were enhanced to support deep linking to associated assets and entities.

### Notable bug fixes

- **AS-16555** Fixed a bug that could cause some properties to be missing when manually creating a PDU/RPP asset.
- **AS-17598** Fixed a bug that could cause the temperature Heat Map coordinates to be incorrectly positioned.
- **AS-18340** Fixed a bug that could cause asset models with special characters to fail asset import.
- **AS-19182** Fixed a bug that could cause toast notifications not to appear after a user action.
- **AS-19616** Fixed a bug that could cause Quick Search to fail under certain conditions.

### Changes in version 5.4.1

- **AS-19842** Fixed a bug in the V5008 Smart Gateway binary deserialization protocol adapter that caused an incompatibility with newer firmware versions.

### Changes in version 5.4.2

- **AS-20022** Fixed a bug in document metadata input validation.
- **AS-20036** Fixed a bug that caused assets with some special characters in the name to fail validation.

### Changes in version 5.4.3

- **AS-20182** Update frontend dependencies.
- **AS-20183** Update backend dependencies.

## Hyperview 5.3 (November 24, 2025)

```{raw} html
<div class="pb-3">
<div style="padding:56.25% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/1143606694?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture; clipboard-write; encrypted-media; web-share" referrerpolicy="strict-origin-when-cross-origin" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="Hyperview DCIM 5.3 Software Release"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>
</div>
```

This section covers significant changes and bug fixes in Hyperview 5.3.x since version 5.2.x

:::{important}

1. This release has changes and improvements to the Data Collector software. We strongly recommend updating
   your installed Data Collectors to the latest version to maintain an optimal monitoring and discovery
   experience.

2. Customers using Hyperview open-source tools such as hvcli must update to the latest version.
   :::

### Enhanced Feature: Sensor Management

An enhancement to sensor management was added that allows users to change sensor names. Users with a Power User or higher role can edit any asset sensor and change its name.

### Changes in version 5.3.1

- **AS-19476** Update to package dependencies.

## Hyperview 5.2 (October 22, 2025)

```{raw} html
<div class="pb-3">
<div style="padding:56.25% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/1134355917?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture; clipboard-write; encrypted-media; web-share" referrerpolicy="strict-origin-when-cross-origin" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="Hyperview DCIM 5.2 Software Release"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>
</div>
```

This section covers significant changes and bug fixes in Hyperview 5.2.x since version 5.1.x

:::{important}

1. This release has changes and improvements to the Data Collector software. We strongly recommend updating
   your installed Data Collectors to the latest version to maintain an optimal monitoring and discovery
   experience.

2. Customers using Hyperview open-source tools such as hvcli must update to the latest version.
   :::

### Enhanced Feature: Connectivity

Carrier has been added as a standard property on Circuits. This field is searchable, sortable and importable via the standard import template.

### Enhanced Feature: Quick Search & Advanced Search

Quick Search has been updated to include discovered asset host name.

Advanced Search filter builder has been updated to include host name as a property filter.

### Enhanced Feature: Data Collector

Various optimizations have been added to enhance monitoring and communication performance with the Hyperview API.

openSUSE Leap 15 and 16 have been tested and are now supported for running the data collector software.

:::{note}
Customers must update to the 5.2.x version of the data collector to take advantage of these improvements.
:::

### Enhanced Feature: Modbus Monitoring

The Modbus definition builder has been enhanced to support 64 bit input and holding registers.

:::{note}
Customers must update to the 5.2.x version of the data collector to take advantage of these improvements.
:::

### Other notable changes and improvements

- Desired Temperature was added as an asset property to the following asset types; CRAC, CRAH, Chiller, In Row Cooling, Environmental Monitor, Rack PDU, Small UPS, and Location. This is in addition to the Rack asset type. Adding this property will allow customers to create more granular threshold alarm events for these asset types.
- Enumerated sensor readings via the API have been extended to add the raw value. Customers consuming sensor updates via the API can get the string and raw enumerated values using the same API call.
- Improvements have been added to the handling of long user-set names for various entities in the application.

### Notable bug fixes

- **AS-15269** Fixed a bug that could cause an asset location move to be reverted.
- **AS-19118** Fixed a bug that caused the incorrect unit of measure to be displayed in an alarm event message.
- **AS-19119** Fixed a bug that caused the incorrect event message template to be used for some sensor threshold alarm events.
- **AS-18557** Fixed a bug that could cause the mouse wheel zoom functionality to not work properly on Firefox.
- **AS-18952** Fixed a bug that could cause the Business Entity to be missing from Circuit & Connection Info panels.

### Changes in version 5.2.1

- **AS-19160** Fixed a bug the could cause the Connect/Disconnect Asset button to not show on the Rack PDU and Transfer Switch layout page when Outlet Control is not licensed.

### Changes in version 5.2.2

- **AS-19317** Fixed a bug that, under certain conditions, could cause updates to existing Modbus Definitions not to save.

## Hyperview 5.1 (August 22, 2025)

```{raw} html
<div class="pb-3">
<div style="padding:56.25% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/1125547131?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture; clipboard-write; encrypted-media; web-share" referrerpolicy="strict-origin-when-cross-origin" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="Hyperview DCIM 5.1 Software Release"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>
</div>
```

This section covers significant changes and bug fixes in Hyperview 5.1.x since version 5.0.x

:::{important}

1. This release has changes and improvements to the Data Collector software. We strongly recommend updating
   your installed Data Collectors to the latest version to maintain an optimal monitoring and discovery
   experience.

2. Customers using Hyperview open-source tools such as hvcli/asset tool must update to the latest version.
   :::

### New Licensed Feature: Accelerated Polling

This feature allows administrators to specify sub-five minute polling periods up to once every minute.

:::{note}
Please contact the Hyperview sales or support teams for more information.
:::

### Enhanced Feature: 2D, 3D, Map, Multi-Rack and Rack Layout

The 2D layout editor has been improved to allow for snapping to rack. This will improve the UX of placing multiple racks next to each other by allowing for more precise placement.

The 2D layout editor has been improved to auto-hide the controls while drawing a grid.

A new **Custom Property** filter was added to the **View** menu of the Rack and Location 2D, 3D, Map and Multi-Rack layout section. This will allow Hyperview users to filter and report on various ad-hoc data in the system.

For example, If you have a custom property that classifies assets by network location, such DMZ, Production or Test, and you have that data captured in Hyperview, you will be able to create a report that would quickly visualize the location and distribution of assets that carry these properties.

Please refer to the Hyperview product documentation and user guide for more information.

### Enhanced Feature: Asset Dashboard

This new widget (Associations) displays asset association to business entities, linked sensors, power providers and network connections and circuits. It provides one view to see these dependencies and connections in one place.

### Enhanced Feature: Catalog

This feature improves the usability of the catalog by allowing users that want to customize existing models to easily clone existing data and perform the needed customization, for example, change product images.

### Enhanced Feature: Chart time range selector

The time range selector for charts has been improved to add support for local-time and UTC time ranges. Previously, the time range selector allowed only for UTC based time ranges. Once selected, the chart will show the selected option.

### Enhanced Feature: Data Grids

Grid double click action has been improved to be more consistent and available on more data grids. This will improve the navigation experience within the product.

Grids now support two modes. The first is adaptive mode (the current default), where rows adjust to display applicable data based on the screen width. The second is non-adaptive mode, which enables horizontal scrolling to accommodate extra columns. Switch between modes using the button next to the grid column selector.

### Enhanced Feature: DC Power / Rectifier Support

A new asset type called DC Rectifier has been added to support DC-powered data centers.

The discovery engine has been enhanced to add support for DC rectifier discovery and monitoring.

The power analysis engine for location has also been improved to take DC power in various power analysis pipelines if configured to do so.

### Enhanced Feature: Localization

French language support has been added to the product UI.

### Enhanced Feature: Manual Sensors

Customers that are managing the telemetry from temperature and humidity sensors can now add more than one sensor per device. Prior to this release assets were limited to one manual temperature and humidity sensor.

### Enhanced Feature: Patch Panel Management

Support for patch panels has been enhanced. Modular patch panels can now have extra metadata that would make it easier to manage and report on slot number, module information and other useful attributes.

Port naming has been improved to allow for an extra expansion variable for the slot number.

### Enhanced Feature: Rack Management

Blanking panels and cable management have been added as rack accessories. This will allow Hyperview users to visualize them in rack elevations.

A **Tools** menu has been added to the Rack Layout page to allow Hyperview users to manage the placement of these accessories.

Please refer to the Hyperview product documentation and user guide for more information.

### Other notable changes and improvements

- Occupied units: Racked devices should display the occupied rack unit range for the asset.
- Asset tag for component: Custom components can now have an optional asset tag property.
- Direct rack sensor linking: Directly detected rack sensors can now be linked to a specific position in a rack.
- Work Orders access has been limited to Power Users and above roles.
- The Quick Search panel has been improved to increase speed. Furthermore, help text was added to highlight fuzzy versus exact-match search queries.

### Notable bug fixes

- **AS-18152** Fixed a bug that caused certain data coming from external integration not to appear in advanced search.
- **AS-17991** Fixed a bug that caused the wrong location name to be displayed in the discovery report.
- **AS-17260** Fixed a bug that caused asset bulk import to fail on certain assets.
- **AS-16208** Fixed a bug that caused the data grid in adaptive mode not to display information if the cell data is very long.

### Changes in version 5.1.1

- **AS-18717** Fixed a misconfiguration in one of the default location dashboard widgets.

## Hyperview 5.0 (June 12, 2025)

```{raw} html
<div class="pb-3"><iframe src="https://scribehow.com/embed/Hyperview_50_Release_Features__nroPpUJxTtWeEHoi7Ey3GA?removeLogo=true&as=video" width="100%" height="640" allow="fullscreen" style="aspect-ratio: 16 / 12; border: 0; min-height: 480px"></iframe></div>
```

This section covers significant changes and bug fixes in Hyperview 5.0.x since version 4.9.x

:::{important}

1. This release has changes and improvements to the Data Collector software. We strongly recommend updating
   your installed Data Collectors to the latest version to maintain an optimal monitoring and discovery
   experience.

2. Customers using Hyperview open-source tools such as asset tool must update to the latest version.
   :::

### New Feature: AI Assistant Beta

An **opt-in** AI Assistant beta is being introduced in this version of Hyperview. Hyperview Administrators are able to enable this functionality. Once enabled, Hyperview users can use it to get information about the application, navigate, search and perform read only actions.

A **Settings -> General -> AI Assistant** page has been added to allow administrators to enable or disable the AI Assistant. The AI Assistant is disabled by default.

Feedback is welcome as we improve this functionality.

### Enhanced Feature: Quick and Advanced Search

The search system has been rebuilt in this version of Hyperview. Improvements include an updated interface, keyboard shortcuts, speed, and performance improvements.

Search UX has been improved by including a docking option to allow customers to interact with the search system, recall previous searches or interact with the AI Assistant as needed without leaving the quick search interface.

:::{important}
If you are using the search API in any custom scripts, please make sure to test and update them if needed to maintain compatibility with this version of the API.
:::

### Enhanced Feature: Business Entities

The Associated Assets list has been improved to include the Lifecycle State.

### Enhanced Feature: Connectivity

Hyperview Users can now set a port side on network device ports. This is to allow for more precise metadata management while documenting physical network layer infrastructure.

### Enhanced Feature: BACnet Monitoring

The BACnet definition builder has been enhanced to support the multi-state value object type.

### Enhanced Feature: Modbus & BACnet monitoring

The definition builder has been enhanced to support the scaling of generic numeric sensors with a multiplier.

### Enhanced Feature: Location 2D and 3D Layout

Users can now provide horizontal and vertical offsets on grids to place them more precisely.

### Enhanced Feature: Auto Discovery

- Rittal smart Rack PDU support has been improved.
- Cisco switch and environmental monitor support has been improved to discover and monitor more sensors and device models.
- General improvements have been added to Lenovo, Panduit, APC, HPE, Vertiv and Eaton Server, CRAC, PDU and UPS equipment.

### Enhanced Feature: Settings

A **Settings -> General -> Data Sharing** page has been added to allow administrators to control Catalog and Diagnostic data sharing.

:::{note}

- Data sharing is disabled by default.
  :::

### Other notable changes and improvements

- The API version has been updated to version 5.0.
- Dashboard widget responsive behavior has been enhanced.
- A Lifecycle page has been added to the Location asset type.
- The Data Collector installer has been updated to allow administrators to skip pre-flight checks before installation.
- Max upload file size has been increased to 20MB across the application.

### Notable bug fixes

- **AS-16918** Fixed a bug that caused an error to be displayed if a user adds a circuit without a circuit ID.
- **AS-16953** Fixed a bug that, under certain conditions, caused a rack elevation asset label to be displayed on the wrong side.
- **AS-16978** Fixed a bug that, under certain conditions, caused an unhandled error when uploading circuits.
- **AS-17380** Fixed a bug that, under certain conditions, caused Memory and Storage components to not be created when performing SSH discovery.
- **AS-17436** Fixed a bug that, under certain conditions, caused memory size to not be calculated correctly when converting to higher capacities.

### Changes in version 5.0.1

- **AS-18075** Fixed a bug that, under certain conditions, caused saved searches not to work properly with the new search system.

