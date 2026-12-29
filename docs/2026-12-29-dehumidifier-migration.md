# Dehumidifier socket migration — 29 December 2026

VERIFIED: Migrated humidity automation from a Zigbee socket to a Tuya socket, retained 55% on / 52% off hysteresis, updated five automation references and one dashboard control, removed the obsolete energy badge and disabled three energy/cost helper entities without intentionally deleting historical data. Configuration validation and HTTP readiness passed. Post-restart recorder showed both sockets off, humidity 49%, and automation enabled. No physical relay cycle was forced. A second newly reported Tuya socket was not present in the registry after restart and remains pending identification.

A scoped configuration backup preceded the stopped-service registry migration. No private infrastructure identifiers are included.
