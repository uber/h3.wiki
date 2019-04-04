This document describes what the H3 project hopes to accomplish. The H3 project supports geospatial use cases at Uber, making it easy, correct, and efficient to analyze, model, and visualize spatial data. H3 also seeks to be part of a complete open source data analytics stack, from data indexing to visualization.

* Visualization: Integration with data visualization tools to make H3 indexed data easy to work with.
  * Better Kepler.gl integration, for example binning points to H3 hexagons
  * Better Deck.gl integration, for example instance rendering and a grid layer.
* Website improvements (https://uber.github.io/h3/)
  * Add illustrations to the documentation website
  * Improve the front page of the H3 documentation website.
  * Better documentation: The documentation should have code examples, language switching for supported bindings, etc.
  * Additional H3 exploration tools and examples
* Algorithms: Improvements or additional algorithms built on the H3 grid system
  * Improvements to H3 to local IJ algorithm (better and more consistent handling for deleted subsequences)
  * Improved implementation of the H3 line algorithm that follows great arcs.
  * Improved implementation of h3SetToMultiPolygon using vertex mode
  * Improved implementation of polyfill using h3Line or other convex hull approach
* Packaging: Make H3 easy to install for all users
  * H3 available as a Debian package
  * H3 available as an Alpine Linux package
  * Improvements to the C filter applications
  * Parity between filter applications and the public API (parity with other bindings)
  * Test coverage for C filter applications
* Bindings: Make H3 easy to use from many programming environments
  * Bindings to other languages and frameworks are always welcome!
  * For the Uber Java binding:
    * Proper support for Android
    * Allow renaming/shading of the library
  * For the Uber Python binding:
    * Improved installation experience
  * For the Uber Go binding:
    * Exposing the region algorithms
  * Javascript:
    * Additional binding using WebAssembly
* Integrations: Make H3 data easy to work with in a variety of applications
  * Integration with GIS systems, such as QGIS.
  * Integration with database systems, such as Elasticsearch, MySQL, etc
* H3 library and build system: Improvements to the way the H3 library is written and built.
  * Improved code generation practices: generated code is automatically regenerated and does not require manual copy+pasting, and data/tables that can be generated are generated.
  * Additional benchmarking and optimization of the core library
  * H3 as a GPU shader
* Static files
  * Static shape files in different formats, such as SHP, GeoJSON, or KML (within reasonable limits, e.g. coarse enough resolution)
  * A way for users to generate static shape files at a higher resolution
* H3 grid system and indexing system
  * Representation of bidirectional edges between indexes
  * Representation of vertices of indexes