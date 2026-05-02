# Certified Devices

This is the catalog of devices that work with AgriKit. To add yours, see [`CONTRIBUTING.md`](../../CONTRIBUTING.md) and the [device certification guide](https://github.com/agrikit/platform/blob/main/docs/iot/CERTIFICATION.md).

## How this list is organized

- **Certification tier:** Community (self-declared), Verified (test-suite + unit on our rack), Premier (full partnership)
- **Capabilities:** What the device measures or controls
- **Connectivity:** WiFi, LoRaWAN, BLE, Zigbee, wired
- **Where to buy:** Direct vendor link

## Sensors

### Soil

_(empty — be the first to list a device)_

Template entry for vendors:

```markdown
### Acme Soil Pro v3

- **Vendor:** Acme Sensors Inc · [acmesensors.example](https://acmesensors.example)
- **Tier:** Verified
- **Capabilities:** `soil_moisture`, `soil_temp`, `ec`
- **Connectivity:** WiFi, LoRaWAN
- **Power:** Solar + battery (3-year life)
- **Buy:** [Acme store](https://acmesensors.example/products/soil-pro-v3)
- **Docs:** [Integration guide](https://acmesensors.example/docs/agrikit)
- **Test report:** [JSON](./reports/acme-soil-pro-v3.json)
- **Maintainer:** [@acme-engineering](https://github.com/acme-engineering)
```

### Weather stations

_(empty)_

### Hydroponics (EC, pH, water level)

_(empty)_

### Plant physiology (sap flow, dendrometer)

_(empty)_

### Cameras (RGB, multispectral, thermal)

_(empty)_

## Actuators

### Drip / irrigation valves

_(empty)_

### Dosing pumps

_(empty — note: these get extra safety review per the certification policy)_

### Grow lights

_(empty)_

### Climate (fans, heaters, shade)

_(empty)_

## Gateways

### LoRaWAN

_(empty)_

### Zigbee → AgriKit

_(empty)_

### BLE-mesh → AgriKit

_(empty)_

## All-in-one controllers

_(empty — for greenhouse automation systems that bundle multiple capabilities)_

---

## For vendors: how to get listed

1. Implement [AgriKit Device Protocol v1](https://github.com/agrikit/platform/blob/main/docs/iot/DEVICE_PROTOCOL.md)
2. Run the [certification test suite](https://github.com/agrikit/platform/tree/main/firmware/tests) and save the JSON report
3. Fork this repo
4. Add your entry to the appropriate section above (alphabetical within section)
5. Add your test report to `reports/{vendor}-{model}.json`
6. Open a PR

Maintainers review for: spec compliance (test report shows green), no obvious safety issues, clear info, working buy link. Usually merged within a week.

For Verified or Premier tier badges, follow up after listing — see [the certification guide](https://github.com/agrikit/platform/blob/main/docs/iot/CERTIFICATION.md).
