# Discrete Fracture Network (DFN) Simulator

## Overview
This repository contains the final project for the *Programming and Scientific Computing (PCS)* course at Politecnico di Torino. 

The software is a C++ simulator designed to process 3D Discrete Fracture Networks. It identifies the intersection traces between planar fractures, classifies them, and generates the corresponding 2D polygonal meshes by geometrically cutting the fractures along their traces.

## Core Features
*   **3D Geometry & Intersections:** Computes the exact intersection traces between 3D polygons.
*   **Bounding Box Optimization:** Implements a 3D Bounding Box (`BBox3D`) pre-check to rapidly discard non-intersecting fractures, drastically reducing the computational cost of solving linear systems.
*   **Trace Classification:** Automatically classifies traces as *passing* or *non-passing* (Tips) for each fracture and sorts them by length in descending order.
*   **Polygonal Mesh Generation:** Cuts the original fractures into sub-polygons, generating a complete mesh structure (0D vertices, 1D edges, 2D cells) with anti-clockwise ordering.
*   **Unit Testing:** Comprehensive test suites implemented using GoogleTest to verify geometric algorithms.

## Technologies Used
*   **Language:** C++ 
*   **Linear Algebra:** Eigen (for 3D vector math and matrix operations)
*   **Build System:** CMake
*   **Testing:** GoogleTest
*   **Visualization:** ParaView (3D rendering of `.vtk` outputs)

## Repository Structure
*   `src/`: Core C++ algorithms for geometry, intersection, and meshing (`Utils.cpp`).
*   `src_paraview/`: Export routines for 3D visualization.
*   `src_test/`: GoogleTest suites for unit and integration testing.
*   `DFN/`: Input datasets with various scales (from 3 to 362 fractures).
*   `Export_Paraview/`: State files to easily load and color the meshes in ParaView.



1. Navigate to the project directory:
   ```bash
   cd Project
