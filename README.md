# HITMS Smart Campus Navigation & Emergency Route Finder

A 3D web model of the Hyderabad Institute for Technology and Management Sciences (HITMS) campus. It is made with HTML, JavaScript and the three.js library. This is a Data Structures project.

## What it does

- Shows the outside of the campus in 3D: buildings, roads, parking, gardens, boundary wall and four gates.
- Lets you go inside the Academic Block and walk around the Ground floor, Floor 1 and Floor 2.
- Has a navigation panel. Choose a start place and a destination and it shows the shortest route with arrows and step by step directions.
- Has a "Nearest exit" button for emergencies.
- Lets you block a gate or the stairs and the route changes.

## Data structures used

- Graph (adjacency list): places are nodes, paths and corridors are edges, and each edge has a length. The campus graph has 114 nodes and 120 edges.
- Priority queue (binary min-heap): used by Dijkstra's algorithm to pick the nearest place.
- Set: used to store blocked nodes.

## How to run

1. Download or clone this repository.
2. Open `index.html` in a web browser (Chrome is best). It is a single file, so no server is needed.
3. An internet connection is needed, because three.js is loaded from a CDN.

## How to use

- Outside: drag to rotate, scroll or pinch to zoom, tap a gate tower to go inside.
- Inside: use the arrow buttons (or W A S D and arrow keys) to walk, drag to look around.
- Use the buttons at the top to jump to different views.
- Use the Navigate button to find a route.

## Files

- `index.html` : the whole project in one file (styles, code and the photos). The photos are stored as text at the top of the file.
- `docs/Project_Proposal.pdf` : project proposal
- `docs/flowchart.png` : flowchart of how the application works
- `docs/Presentation.pptx` : project presentation
- `README.md` : this file

## Built with

- HTML, CSS, JavaScript
- three.js (r128)

## Author

Honey, 25BSCS007, Section 25BSCS - A
Hyderabad Institute for Technology and Management Sciences
