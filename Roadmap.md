This document describes what the H3 project hopes to accomplish. The H3 project supports geospatial use cases at Uber, making it easy, correct, and efficient to analyze, model, and visualize spatial data. H3 also seeks to be part of a complete open source data analytics stack, from data indexing to visualization.

[`P0`- `P2`]: Highest priority to lowest priority

[`HelpWanted`]: Please consider [contributing](https://github.com/uber/h3/blob/master/CONTRIBUTING.md)!

***

Some planned changes require breaking changes to the H3 API. The semantic versioning scheme used by H3 requires these changes to be a major version change. To reduce the number of times users of the library need to think about breaking changes, we plan to batch a number of breaking changes together in the 4.0.0 release. The H3 index structure is not planned to change in 4.0.0, and all index data will be forward and backwards compatible between the versions. Changes planned for the 4.0.0 release of H3 ([uber/h3#104](https://github.com/uber/h3/issues/104)):

* Make naming of "k-ring"/neighborhood functions clearer and more consistent ([uber/h3#42](https://github.com/uber/h3/issues/42))
* Make naming of types clearer and more consistent ([uber/h3#259](https://github.com/uber/h3/issues/259)) 
* Standardize the error handling approach in the C library ([uber/h3#216](https://github.com/uber/h3/issues/216))

***

These features are not specifically planned for the 4.0.0 release:

* **Visualization:** Integration with data visualization tools to make H3 indexed data easy to work with.
  * Better Kepler.gl integration, for example binning points to H3 hexagons ([uber/kepler.gl#394](https://github.com/uber/kepler.gl/issues/394)) [`P1`]
  * Better Deck.gl integration, for example instance rendering a grid layer ([uber/deck.gl#2619](https://github.com/uber/deck.gl/issues/2619)) [`P1`]
* **Website improvements:** https://uber.github.io/h3/
  * Rebuild website with `ocular-gatsby` [`P0`]
  * Better documentation: The documentation should have code examples, language switching for supported bindings, etc. [`P0`]
  * Add illustrations to the documentation website [`P2`]
  * Improve the front page of the H3 documentation website. [`P1`]
  * Additional H3 exploration tools and examples [`P2`]
* **Algorithms:** Improvements or additional algorithms built on the H3 grid system
  * Improvements to H3 to local IJ algorithm (better and more consistent handling for deleted subsequences - [#184](https://github.com/uber/h3/issues/184)) [`Correctness`, `Feature`, `P1`]
  * Improved implementation of the H3 line algorithm that follows great arcs ([#195](https://github.com/uber/h3/issues/195)) [`Feature`, `P1`]
  * Improved implementation of h3SetToMultiPolygon using vertex mode [`Performance`, `Correctness`, `P1`]
  * Improved implementation of polyfill using h3Line or other convex hull approach ([#136](https://github.com/uber/h3/issues/136)) [`Performance`, `Correctness`, `P1`]
* **Packaging:** Make H3 easy to install for all users
  * H3 available as a Debian package [`P2`]
  * H3 available as an Alpine Linux package [`P2`]
  * Improvements to the C filter applications (e.g. better CLI, accept CLI input, etc) [`P1`]
  * Parity between filter applications and the public API (parity with other bindings) [`P1`]
  * Test coverage for C filter applications [`P1`]
* **Bindings:** Make H3 easy to use from many programming environments
  * Bindings to other languages and frameworks are always welcome! [`HelpWanted`]
  * For the Uber Java binding:
    * Proper support for Android [`HelpWanted`]
    * Allow renaming/shading of the library [`P2`]
  * For the Uber Python binding:
    * Improved installation experience [`P0`]
  * For the Uber Go binding:
    * Exposing the region algorithms [`P0`]
  * Javascript:
    * ReactNative support [`HelpWanted`]
    * Additional binding using WebAssembly [`P2`]
* **Integrations:** Make H3 data easy to work with in a variety of applications
  * Integration with GIS systems, such as QGIS. [`HelpWanted`]
  * Integration with database systems, such as Elasticsearch, MySQL, etc [`HelpWanted`]
* **H3 library and build system:** Improvements to the way the H3 library is written and built.
  * Improved code generation practices: generated code is automatically regenerated and does not require manual copy+pasting, and data/tables that can be generated are generated. [`P2`]
  * Additional benchmarking and optimization of the core library [`P2`]
  * H3 as a GPU shader [`HelpWanted`]
* **Static files**
  * Static shape files in different formats, such as SHP, GeoJSON, or KML (within reasonable limits, e.g. coarse enough resolution - possibly another repo or a CDN) [`P2`]
  * A way for users to generate static shape files at a higher resolution [`P2`, `HelpWanted`] 
* **H3 grid and indexing system**
  * Representation of bidirectional edges between indexes ([#133](https://github.com/uber/h3/issues/133)) [`P2`]
  * Representation of vertices of indexes ([#96](https://github.com/uber/h3/issues/96)) [`P1`]