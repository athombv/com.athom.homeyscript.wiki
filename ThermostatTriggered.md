Use a thermostat to control one or more relays that are hooked into radiators to set the heat of the room. This is to circumvent problems with direct associations and to add more logic, i.e. hysteresis control. Note! The script assumes that the thermostat and the relays are set up in the same zone tree, i.e. Floor 1 has a thermostat and one heater relay, and under Floor 1 there is a Kitchen, which also has a thermostat => the one thermostat can control both of these heater relays.

When you have this script in the HomeyScript, then in flows add two flows per thermostat: One triggered from temperature change, and the other triggered from target temperature change. Both of these can call into this script with the argument of the zone where the thermostat and the radiator relays are located.

```
let zoneName = args[0] || 'Kitchen';

let debug = false;
let hysteresis = 0.5;

let zones = await Homey.zones.getZones();
let devices = await Homey.devices.getDevices();

let zone = getZone(zones, zoneName);

let thermostat;
let radiatorRelays = [];

// Find the thermostat and the relays to control
Object.values(devices).forEach(device => {
    if (deviceInZone(device.zone, zone)) {
        if (debug) { 
            log('Device in zone:', device.name, device.zoneName, device.class); 
        }

        if (device.class === 'thermostat') {
            thermostat = device;
        }
        else if (device.class === 'socket' && device.virtualClass === 'heater') {
            radiatorRelays.push(device);
        }
    }
});

if (debug) { 
    log('Thermostat to use:', thermostat); 
    log('Radiator relays to control:', radiatorRelays); 
}

var currentTemp = thermostat.capabilitiesObj.measure_temperature.value;
var targetTemp = thermostat.capabilitiesObj.target_temperature.value;

log(new Date().toISOString(), 'Current temp:', currentTemp, 'Target temp:', targetTemp, 'Hysteresis:', hysteresis); 

// Decide if we need to heat or cool
if (currentTemp > targetTemp + hysteresis) {
    callForHeatOrCool(false, radiatorRelays);
}
else if (currentTemp < targetTemp - hysteresis) {
    callForHeatOrCool(true, radiatorRelays);
}

return true;

// ########################################################################

function getZone(zones, zoneName) {
    let retVal;
    Object.values(zones).forEach(z => {
        if (z.name === zoneName) {
            retVal = z;
        }
    });
    return retVal;
}

function deviceInZone(deviceZone, matchZone) {
    if (deviceZone == matchZone.id) {
        return true;
    }
    else if (deviceZone.parent) {
        return deviceInZone(zones[deviceZone.parent], matchZone);
    }
}

function callForHeatOrCool(heat, radiatorRelays) {
    Object.values(radiatorRelays).forEach(radiatorRelay => {
        radiatorRelay.setCapabilityValue('onoff', heat);
        if (heat) {
            log("Call for heat from ", thermostat.name, ' to ', radiatorRelay.name);
        }
        else {
            log("Call for cool from ", thermostat.name, ' to ', radiatorRelay.name);
        }
    });
}
```