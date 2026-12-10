(important-asset-properties-doc)=

# Asset properties

Assets can have many properties and many property types. These properties can be updated using one of the following methods:

1. Discovery
2. Inherited from catalog data
3. Inherited from the parent asset at creation
4. Filled by a third-party integration
5. Inputted by the user

Asset properties can have an impact on how the system behaves. Some critical properties, especially identifying properties like Serial Number and GUID, cannot be changed once they have been populated by the auto-discovery process.

:::{note}
Certain properties such as "Rack Design" are copied from a property set on the parent location. This is done on asset creation only.
:::

Asset properties are usually grouped under the following types:

## Base

These are the properties of Name, Location, Type, Manufacturer and Model. The base properties answer the **what** and **where** questions of an asset.

Base properties of an asset are usually detected by the auto-discovery process. However, a user can always update an asset manually or override the data filled in by auto-discovery.

For manually added assets, these properties can be set individually or in bulk using the **Import** feature.

### How discovery updates the Name property

To avoid overwriting values that users have set, Hyperview applies the following rules to the Name property of an asset:

- When an asset is discovered for the first time, its name is taken from the discovery definition.
- If the asset's name came from discovery and the display name is later changed on the device itself, the name is updated in Hyperview the next time the asset is discovered.
- Users can override the name in Hyperview at any time.
- If a user changes the name in Hyperview after the initial discovery, the user-defined name is kept when the asset is rediscovered.
- If an asset was added manually and a discovery later merges with it, the manually entered name is kept.

Assets added using the **Import** feature follow the same rules as manually added assets. Their names are not updated by discovery, because Hyperview assumes that you want to keep managing these names yourself.

:::{note}
Depending on the protocol used, discovery can also populate the **DNS Hostname** and **Hostname** properties, which are visible on the asset's Properties page (*Dashboard → Information → Properties*). Users cannot edit these properties. They are only updated by discovery.
:::

If the names of manually added or imported assets need to follow the names reported by discovery, you can:

- Use the API to read the asset's discovered properties and update the Name property with that information.
- Use the [Hyperview CLI (hvcli)](https://github.com/HyperviewHQ/hvcli). The `update-asset-name` command updates the name of a single asset, identified by its asset ID. The `bulk-update-asset-name` command updates the names of multiple assets from a CSV file with `asset_id` and `new_name` columns. An [example CSV file](https://github.com/HyperviewHQ/hvcli/tree/main/example_input) is available in the hvcli repository. Run either command with the `--help` option for usage information. For download and configuration steps, see {ref}`Managing definitions with hvcli<hvcli-definitions>`. When configuring hvcli to update asset names, assign the API client a role that can update an asset name, such as Power User or above.
- Delete the assets from Hyperview and rediscover them without manually setting the Name property. Future name changes on the device are then picked up by discovery. However, deleting an asset also removes its custom properties and historical data.

:::{warning}
hvcli can modify data in Hyperview. Test bulk name changes on a small sample of assets before applying them to all assets.
:::

For more information about discovering assets, see {ref}`Discoveries<discoveries-doc>`.

## Contact

These are location-specific properties. They contain the address, latitude, longitude and the location's human contact information.

The Address property is always checked using the Google Maps API and once a match is found, the validated address is stored along with the latitude and longitude reported by the API.

This data is used to plot the location on the map layout and is also used to read the available weather forecast.

## Cooling

These properties apply to locations and racks. The Rack Delta-T Calculation Orientation property controls the behavior of the Delta-T calculation for racks that have linked temperature sensors. New racks will clone their parent location's setting. Users can override this value per rack or in bulk.

## Location settings

These properties apply to locations. Location settings contain properties that provide metadata about the location such as location type, and properties that dictate the default values set for new racks created under the location.

The **Rack Design** property sets the power **Design Value** which is the power budget for the rack and the **Desired Rack Temperature** sets the desired average temperature value for the rack.

## AssetTracker

These properties apply to racks and assets that can be mounted in a rack. The **AssetTracker ID** property holds the RFID tag ID which is used to automatically track the location of the asset.

The **Master Module ID** property is rack specific and it holds the ID of the master module assigned to the rack.

More information is provided in the {ref}`AssetTracker <assettracker-doc>` section.

## General

These properties contain asset information such as serial number, firmware version and GUID. General properties can vary by asset type. It is required, however, that assets have at least a unique serial number.

## Model

These properties are usually filled in from the product catalog. More information about model data and how it is managed is provided in the {ref}`Catalog Management <catalog-management-doc>` section.

Important model properties include its dimensions (width, height, depth), weight and power properties.

## Power

These properties apply to power-providing and power-consuming assets. They hold information such as the number of phases, rated power, number of outlets, power factor and other power properties.

Power properties are usually provided by the product catalog or by the auto-discovery process. In some cases, they can be updated by the user when an asset is added manually.

Power properties are especially important for power-providing assets such as rack PDUs. They can influence alarm event triggers, such as a warning when reaching 80% of rated power. Or can influence the behavior of other power-related asset pages such as the layout page of a rack PDU.

### Location-specific power properties

- **DC Rectifier PUE(1/2/3)** controls if DC Rectifier power is added to IT Energy when PUE is calculated for the location.
- **Design Value** is the power budget in Watts for the location, this setting influences alarm event thresholds and power charts for the location.
- **IT Energy Setting** controls how the IT Energy sensor for the location is derived, and it selects the appropriate PUE calculation for the location.
- **PUE Setting** sets the preferred PUE source (PUE 1, PUE 2 or PUE 3).
- **Rack Total Power Setting** sets the initial default total power sensor calculation for child racks created under the location. Users can override this setting per rack.

### Rack-specific power properties

- **Design Value** is the power budget in Watts for the rack, this setting influences alarm event thresholds and power charts for the rack. The default setting of this value is copied from the parent location's "Rack Design" property at creation. Users can override this setting for specific racks.
- **Rack Total Power Setting** controls the calculation method for the Total Power sensor. The default method is copied from the parent location at creation. Users can override this setting per rack.

:::{note}
Design values are used to track power budgets for racks and locations. Default thresholds track if assets are within design values and will create alarm events if they are above the set thresholds (80% by default).
:::

### Model-specific power properties

- **Rated Power** is the maximum amount of power the equipment is designed to safely deliver or handle under normal conditions.
- **Rated Voltage** is the voltage level the equipment is designed to operate at.
- **Rated Current** is the maximum current the equipment can safely carry or supply.
- **Rated VA (Volt Amps)** is the maximum apparent power the equipment can handle, combining both the usable power (watts) and any extra demand caused by how devices draw current.
- **Power Factor** is the ratio of real power (watts) to apparent power (volt-amps). It shows how efficiently the equipment uses the electricity it draws.

## SNMP

Where applicable, some SNMP properties are read by the auto-discovery process and provided to users as extra metadata, such as configured device contact, and system description. This data is useful when seeing if devices have been configured properly and when troubleshooting issues.
