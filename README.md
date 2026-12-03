# Awesome Telematics [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Open-source GPS tracking, fleet management and vehicle telematics: tracker protocols, platform SDKs, tachograph, OBD and CAN, routing, EV charging and dash cameras.

People land here searching for an awesome telematics list, awesome GPS tracking, awesome fleet management, a Teltonika, GT06 or JT808 protocol parser, a self-hosted GPS tracking server, a Wialon or Geotab API client, or a tachograph .ddd parser. Every entry was checked by hand: the repository exists, is not archived and was updated recently, unless the entry says otherwise.

> **Maintained by the team behind [Asset Track](https://theassettrack.com/)**: custom Wialon development (integrations, data pipelines and fleet apps) plus white-label products you can launch under your own brand. Our free browser tools for Teltonika packets and tachograph files are listed under Online tools below.

## Contents

- [Tracking platforms](#tracking-platforms)
- [Fleet management](#fleet-management)
- [Personal location tracking](#personal-location-tracking)
- [Device protocols](#device-protocols)
  - [Teltonika](#teltonika)
  - [GT06 and Concox](#gt06-and-concox)
  - [JT/T 808 and JT/T 1078](#jtt-808-and-jtt-1078)
  - [Video telematics](#video-telematics)
- [Platform SDKs and APIs](#platform-sdks-and-apis)
- [Tachograph](#tachograph)
- [OBD-II and CAN bus](#obd-ii-and-can-bus)
- [GPS and NMEA](#gps-and-nmea)
- [Maps and geospatial](#maps-and-geospatial)
- [Routing and route optimization](#routing-and-route-optimization)
- [EV charging and OCPP](#ev-charging-and-ocpp)
- [Dash cameras](#dash-cameras)
- [AI and MCP servers](#ai-and-mcp-servers)
- [Online tools](#online-tools)
- [Reference data](#reference-data)
- [Related lists](#related-lists)

## Tracking platforms

- [Traccar](https://github.com/traccar/traccar) - Self-hosted GPS tracking server in Java with over 200 device protocols.
  - [Traccar Web](https://github.com/traccar/traccar-web) - Web dashboard for Traccar.
  - [Traccar Client](https://github.com/traccar/traccar-client) - Cross-platform mobile app that reports the phone's location to a Traccar server.
  - [Traccar Docker](https://github.com/traccar/traccar-docker) - Docker images for Traccar.
  - [Traccar Geocoder](https://github.com/traccar/traccar-geocoder) - Reverse geocoding service built for Traccar.
  - [Traccar SMS Gateway](https://github.com/traccar/traccar-sms-gateway) - Android app that turns a phone into an SMS gateway for Traccar.
- [GPS-Tracker](https://github.com/eusonlito/GPS-Tracker) - PHP platform for Sinotrack, Coban, Teltonika, Concox, Jimilab, OsmAnd and Queclink devices.
- [OpenRemote Fleet Management](https://github.com/openremote/fleet-management) - Fleet telematics built on the OpenRemote IoT platform.
- [Routario](https://github.com/bkbilly/Routario) - Real-time fleet tracking with alerts and sensor analytics.
- [TrackIt](https://github.com/flespi-software/TrackIt) - Vue GPS tracking app on top of flespi, with device map and message history.
- [AgileGPS](https://github.com/gx0r/agilegps) - Node.js tracking server for Queclink GV50, GV300 and GV500 trackers. Not updated since 2023.

## Fleet management

- [Fleetbase](https://github.com/fleetbase/fleetbase) - Modular open-source logistics and supply chain operating system.
- [Tracktor](https://github.com/javedh-dev/tracktor) - Self-hosted vehicle tracking and management system.
- [Fleet Telematics Engine](https://github.com/assettrackhq/fleet-telematics-engine) - Headless engine that turns GPS positions into trips, idling, speeding, harsh driving and fuel events.
- [Logistics App](https://github.com/suxrobGM/logistics-app) - Fleet management platform with an AI dispatcher that matches loads to trucks.

## Personal location tracking

- [Dawarich](https://github.com/Freika/dawarich) - Self-hosted alternative to Google Timeline.
- [GeoPulse](https://github.com/tess1o/geopulse) - Self-hosted location timeline and Google Timeline alternative.
- [OwnTracks Recorder](https://github.com/owntracks/recorder) - Stores locations sent by the OwnTracks apps.
  - [OwnTracks Android](https://github.com/owntracks/android) - Android app.
  - [OwnTracks iOS](https://github.com/owntracks/ios) - iPhone app.
  - [OwnTracks Frontend](https://github.com/owntracks/frontend) - Vue web interface for the recorder.
- [GPSLogger](https://github.com/mendhak/gpslogger) - Lightweight GPS logging app for Android.
- [Compass](https://github.com/aaronpk/Compass) - GPS tracking server that stores data in flat files.

## Device protocols

### Teltonika

- [teltonika-codec](https://github.com/assettrackhq/teltonika-codec) - TypeScript decoder and encoder for Codec 8, 8 Extended and 16 AVL data and Codec 12, 13 and 14 commands, for Node.js and the browser.
- [teltonika-fm-parser](https://github.com/uro/teltonika-fm-parser) - PHP encoder and decoder for the Teltonika FM protocol.
- [teltonikaparser](https://github.com/filipkroca/teltonikaparser) - Go decoder for Teltonika UDP packets.
- [teltonika](https://github.com/alim-zanibekov/teltonika) - Go implementation of the Teltonika TCP and UDP codecs. Not updated since 2024.

### GT06 and Concox

- [gt06](https://github.com/vondraussen/gt06) - Node.js parser and response builder for GT06 tracker messages.

### JT/T 808 and JT/T 1078

The Chinese road transport standards that most trackers and MDVRs made in China speak.

- [jt808](https://github.com/assettrackhq/jt808) - Go library for JT/T 808, JT/T 1078 and T/JSATL12 active safety, with no dependencies.
- [jt808-server](https://github.com/yezhihao/jt808-server) - Java server for JT/T 808 2011, 2013 and 2019 over TCP and UDP, with JT/T 1078 video.
- [JT808](https://github.com/SmallChi/JT808) - C# JT/T 808 library for the 2011, 2013 and 2019 versions.
  - [JT808Gateway](https://github.com/SmallChi/JT808Gateway) - C# gateway built on it.
  - [JT1078](https://github.com/SmallChi/JT1078) - C# JT/T 1078 video protocol library. Not updated since 2022.
- [jt808-server-go](https://github.com/fakeyanss/jt808-server-go) - Go access server for JT/T 808, JT/T 1078 and active safety, standalone or clustered.

### Video telematics

- [n9m](https://github.com/assettrackhq/n9m) - Go implementation of N9M, the protocol Streamax MDVRs and dash cameras speak.
- [howen](https://github.com/assettrackhq/howen) - Go implementation of the Howen protocol used by Howen ME mobile DVRs and AI dash cameras.

## Platform SDKs and APIs

- [wialon-sdk](https://github.com/assettrackhq/wialon-sdk) - Typed TypeScript client for the Wialon Remote API: token login, units, trips, drivers and reports.
- [python-wialon](https://github.com/wialon/python-wialon) - Official Python wrapper for the Wialon Remote API.
- [aiowialon](https://github.com/o-murphy/py-aiowialon) - Async Python wrapper for the Wialon Remote API.
- [wialonjs-api](https://github.com/wialon/wialonjs-api) - Official JavaScript wrapper for the Wialon Remote API.
- [php-wialon](https://github.com/wialon/php-wialon) - Official PHP library for the Wialon Remote API.
- [Geotab SDK](https://github.com/Geotab/sdk) - Samples and docs for the MyGeotab API.
- [mygeotab-python](https://github.com/Geotab/mygeotab-python) - Python client for the MyGeotab API.
- [samsara-python](https://github.com/samsarahq/samsara-python) - Python SDK for the Samsara REST API.
- [flespi-io-js](https://github.com/flespi-software/flespi-io-js) - JavaScript client for flespi over HTTP and MQTT.
- [pytraccar](https://github.com/ludeeus/pytraccar) - Python client for the Traccar API.
- [Navixy API](https://github.com/Navixy/navixy-api) - Public API documentation for the Navixy platform.

## Tachograph

- [dddparser](https://github.com/assettrackhq/dddparser) - TypeScript parser and signature verifier for EU tachograph .ddd files: driver cards and vehicle units, Gen1 and Gen2.
- [tachoparser](https://github.com/traconiq/tachoparser) - Go parser for vehicle unit and driver card files, first and second generation.
- [tachograph-go](https://github.com/way-platform/tachograph-go) - Go SDK for .ddd files.
- [DDDTachograph_Reader](https://github.com/Syax89/DDDTachograph_Reader) - Python .ddd analyzer with signature verification.
- [readesm-js](https://github.com/densolo/readesm-js) - JavaScript port of the readesm tachograph file reader. Not updated since 2023.

## OBD-II and CAN bus

- [opendbc](https://github.com/commaai/opendbc) - CAN message definitions (DBC) and a Python API for many car models.
- [cantools](https://github.com/cantools/cantools) - Python tools for DBC, KCD and ARXML files and decoding CAN messages.
- [python-can](https://github.com/hardbyte/python-can) - CAN bus interface layer for Python, with support for most adapters.
- [SavvyCAN](https://github.com/collin80/SavvyCAN) - Qt desktop app for capturing and reverse engineering CAN traffic.
- [AndrOBD](https://github.com/fr3ts0n/AndrOBD) - Android OBD-II diagnostics with any ELM327 adapter.
- [python-OBD](https://github.com/brendan-w/python-OBD) - Python module for live OBD-II data over ELM327. Not updated since early 2025.
- [udsoncan](https://github.com/pylessard/python-udsoncan) - Python implementation of UDS (ISO 14229).
- [ELM327-emulator](https://github.com/Ircama/ELM327-emulator) - ELM327 emulator with multi-ECU simulation for testing OBD-II software.
- [ELMduino](https://github.com/PowerBroker2/ELMduino) - Arduino library for ELM327 Bluetooth OBD-II scanners.
- [DDT4all](https://github.com/cedricp/ddt4all) - Open-source OBD and ECU diagnostics tool.
- [Open-SAE-J1939](https://github.com/DanielMartensson/Open-SAE-J1939) - C implementation of SAE J1939 for embedded systems and PC.
- [python-can-j1939](https://github.com/juergenH87/python-can-j1939) - SAE J1939 support for python-can.
- [AgIsoStack++](https://github.com/Open-Agriculture/AgIsoStack-plus-plus) - C++ ISO 11783 (ISOBUS) stack for agricultural machinery.

## GPS and NMEA

- [pynmea2](https://github.com/Knio/pynmea2) - Python NMEA 0183 parser.
- [GPS.js](https://github.com/rawify/GPS.js) - NMEA 0183 parser for Node.js and browsers.
- [nmea-simple](https://github.com/101100/nmea-simple) - JavaScript parser and encoder for NMEA 0183 sentences.
- [go-nmea](https://github.com/adrianmo/go-nmea) - NMEA parser in pure Go.
- [lwgps](https://github.com/MaJerle/lwgps) - Lightweight C NMEA parser for embedded systems.
- [TinyGPSPlus](https://github.com/mikalhart/TinyGPSPlus) - Arduino NMEA parsing library.

## Maps and geospatial

- [Leaflet](https://github.com/Leaflet/Leaflet) - JavaScript library for interactive maps.
- [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js) - Vector tile maps in the browser.
- [Turf](https://github.com/Turfjs/turf) - Geospatial analysis in JavaScript: distances, buffers, point-in-polygon for geofences.
- [H3](https://github.com/uber/h3) - Hexagonal hierarchical spatial index.
- [phpgeo](https://github.com/mjaschen/phpgeo) - PHP library for distances, polygons and geofence checks.
- [FMM](https://github.com/cyang-kth/fmm) - Fast C++ map matching of GPS traces to a road network.
- [Barefoot](https://github.com/bmwcarit/barefoot) - Java map matching library from BMW Car IT. Not updated since 2023.

## Routing and route optimization

- [OSRM](https://github.com/Project-OSRM/osrm-backend) - C++ routing engine for OpenStreetMap with map matching and distance tables.
- [GraphHopper](https://github.com/graphhopper/graphhopper) - Java routing engine for OpenStreetMap, as a library or a server.
- [Valhalla](https://github.com/valhalla/valhalla) - C++ routing engine with truck costing, isochrones and map matching.
- [VROOM](https://github.com/VROOM-Project/vroom) - Vehicle routing problem solver for delivery and pickup planning.
- [jsprit](https://github.com/graphhopper/jsprit) - Java toolkit for rich vehicle routing problems.

## EV charging and OCPP

- [SteVe](https://github.com/steve-community/steve) - Java OCPP server for managing charging stations.
- [CitrineOS](https://github.com/citrineos/citrineos-core) - TypeScript charging station management system for OCPP 2.0.1.
- [ocpp](https://github.com/mobilityhouse/ocpp) - Python implementation of OCPP.
- [ocpp-rpc](https://github.com/mikuso/ocpp-rpc) - Node.js client and server for OCPP-J RPC over WebSocket.

## Dash cameras

- [Alibi](https://github.com/Myzel394/Alibi) - Android app that turns a phone into a dashcam.
- [tesla_dashcam](https://github.com/ehendrix23/tesla_dashcam) - Merges Tesla dashcam clips into one video.

## AI and MCP servers

- [wialon-mcp](https://github.com/assettrackhq/wialon-mcp) - MCP server and agent skill to ask Wialon fleet questions from Claude Code, Codex or Cursor.
- [traccar-mcp](https://www.npmjs.com/package/traccar-mcp) - MCP server for Traccar devices, positions, geofences, drivers and events.
- [mcp_obd_ii](https://github.com/janspoerer/mcp_obd_ii) - MCP server that lets AI agents read data from OBD-II cars.

## Online tools

- [Teltonika decoder](https://theassettrack.com/tools/teltonika-decoder/) - Paste a Teltonika hex packet and read the records; runs in the browser.
- [Teltonika AVL ID list](https://theassettrack.com/tools/teltonika-avl-ids/) - Searchable list of Teltonika AVL IO element IDs.
- [DDD file viewer](https://theassettrack.com/tools/ddd-file-viewer/) - Open tachograph .ddd files in the browser; the file never leaves the device.
- [flespi Toolbox](https://github.com/flespi-software/Toolbox) - Diagnostic tool for devices, streams and channels in flespi.

## Reference data

- [mileage-rates](https://github.com/assettrackhq/mileage-rates) - Official mileage allowance rates for 24 countries, dated and sourced.
- [awesome-automotive-can-id](https://github.com/iDoka/awesome-automotive-can-id) - CAN IDs and payloads for many car brands and models.

## Related lists

- [awesome-canbus](https://github.com/iDoka/awesome-canbus) - CAN bus tools, hardware and resources.
- [awesome-automotive](https://github.com/Marcin214/awesome-automotive) - Automotive engineering resources.
- [awesome-transit](https://github.com/MobilityData/awesome-transit) - Transit APIs, apps, datasets and software.
- [awesome-ev-charging](https://github.com/juherr/awesome-ev-charging) - Tools for electric vehicle charging.
- [awesome-gtfs](https://github.com/andredarcie/awesome-gtfs) - GTFS libraries and resources.

## Contributing

Pull requests welcome. Read the [contribution guidelines](contributing.md) first.

---

Curated by Asset Track. Want a fleet app under your own brand? See [white-label fleet management](https://theassettrack.com/white-label-fleet-management/).
