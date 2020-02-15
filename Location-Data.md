# Overview

Locations encompass all astral bodies in the Star citizen universe, including: Systems, Planets, Moons, Lagrange Points, Asteroid fields. 

Data is stored as a parent-referencing hierarchical manner.

A "system" is the highest level entity, as such it's parent_id and system_id will both be 0 (null)

All top level locations will be connected to a system (assuming no rogue planets). This includes: Planets, Stars, Lagrange Points, free floating asteroid fields, Jump Points

Each Planet can have multiple locations under it, including: Moons, asteroid belts, POIs

Moons can likewise have multiple locations under them: Asteroid belts, POIs

All locations, apart from systems, also have a pointer to the System they are within

POIs are fixed points of interest, and can be attached to any location. They are stored separately. POIs can include: Stations, outposts, caves and terrain features, mining/farming resource locations etc.

# Types and Subtypes

## SYSTEM
* none

## PLANET
* Protoplanet
* Terrestrial Rocky
* Gas Dwarf
* Smog
* Ocean
* Gas Giant
* Iron
* Ice Giant
* Dwarf
* Coreless
* Desert
* Mesoplanet
* Super Jupiter
* Puffy
* Lava
* Carbon
* Chthonian
* Rogue
* Evaporating

## SATELLITE
* Moon

## ASTEROID_FIELD
* System Cluster