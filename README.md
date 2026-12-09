# Discrete Fracture Network (DFN) Simulator

## Overview
This repository contains the final project for the *Programming and Scientific Computing* (Programmazione e Calcolo Scientifico, PCS) course at Politecnico di Torino. 
The goal of this C++ project is to process a 3D Discrete Fracture Network (DFN), compute the intersection traces between planar fractures, and generate the corresponding 2D polygonal meshes by cutting the fractures along their traces.

## Project Pipeline
The software is divided into two main computational phases:
1.  **Trace Identification:** Reads a DFN from an input file, computes the intersecting traces between fractures, and classifies them as *passing* (connecting edges) or *non-passing*. Traces are sorted by length.
2.  **Polygonal Mesh Generation:** Cuts each fracture polygon using its traces, generating a complete PolygonalMesh (0D vertices, 1D edges, 2D sub-polygons) with an anti-clockwise ordering of elements.

## Technologies & Tools
*   **Language:** C++ (Object-Oriented, STL)
*   **Build System:** CMake
*   **Testing:** GoogleTest (Unit and integration testing for geometric algorithms)
*   **Visualization:** ParaView (Export of 3D meshes and traces to `.vtk`/`.vtu`)
*   **Documentation:** UML Diagrams & LaTeX

## Repository Structure
*   `Project/`: Main source code.
    *   `src/`: Core C++ algorithms (geometry, intersections).
    *   `src_paraview/`: Export routines for 3D visualization.
    *   `src_test/`: GoogleTest suites.
    *   `DFN/`: Input files with different network scales (from 3 to 362 fractures).
*   `3rd_party_libraries/`: External dependencies (e.g., Eigen, GoogleTest).

## How to Build
1. Clone the repository.
2. Navigate to the project folder:
   ```bash
   cd Project
