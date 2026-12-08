SNAP PageRank timings
=====================

This table compares five PageRank backends on three SNAP graphs. It reports
conversion time separately from the median of three warm calls. Each graph is
undirected, and every backend returns scores matching igraph. NetworKit uses
``tol=1e-10``; the other iterative backends use ``tol=1e-6`` where supported.

.. list-table:: PageRank seconds, measured 2026-12-08
   :header-rows: 1
   :widths: 16 17 15 15 15

   * - SNAP graph
     - Backend
     - Version
     - Conversion
     - Warm median
   * - ego-Facebook
     - igraph
     - 1.0.0
     - :bench:`snap.pagerank.ego_facebook.igraph.conversion`
     - :bench:`snap.pagerank.ego_facebook.igraph.warm_median`
   * - ego-Facebook
     - SciPy
     - 1.16.3
     - :bench:`snap.pagerank.ego_facebook.scipy.conversion`
     - :bench:`snap.pagerank.ego_facebook.scipy.warm_median`
   * - ego-Facebook
     - GraphBLAS
     - python-graphblas 2026.11.0
     - :bench:`snap.pagerank.ego_facebook.graphblas.conversion`
     - :bench:`snap.pagerank.ego_facebook.graphblas.warm_median`
   * - ego-Facebook
     - NetworKit
     - 11.3
     - :bench:`snap.pagerank.ego_facebook.networkit.conversion`
     - :bench:`snap.pagerank.ego_facebook.networkit.warm_median`
   * - ego-Facebook
     - cuGraph
     - 26.2.0
     - :bench:`snap.pagerank.ego_facebook.cugraph.conversion`
     - :bench:`snap.pagerank.ego_facebook.cugraph.warm_median`
   * - ca-AstroPh
     - igraph
     - 1.0.0
     - :bench:`snap.pagerank.ca_astroph.igraph.conversion`
     - :bench:`snap.pagerank.ca_astroph.igraph.warm_median`
   * - ca-AstroPh
     - SciPy
     - 1.16.3
     - :bench:`snap.pagerank.ca_astroph.scipy.conversion`
     - :bench:`snap.pagerank.ca_astroph.scipy.warm_median`
   * - ca-AstroPh
     - GraphBLAS
     - python-graphblas 2026.11.0
     - :bench:`snap.pagerank.ca_astroph.graphblas.conversion`
     - :bench:`snap.pagerank.ca_astroph.graphblas.warm_median`
   * - ca-AstroPh
     - NetworKit
     - 11.3
     - :bench:`snap.pagerank.ca_astroph.networkit.conversion`
     - :bench:`snap.pagerank.ca_astroph.networkit.warm_median`
   * - ca-AstroPh
     - cuGraph
     - 26.2.0
     - :bench:`snap.pagerank.ca_astroph.cugraph.conversion`
     - :bench:`snap.pagerank.ca_astroph.cugraph.warm_median`
   * - com-Youtube
     - igraph
     - 1.0.0
     - :bench:`snap.pagerank.com_youtube.igraph.conversion`
     - :bench:`snap.pagerank.com_youtube.igraph.warm_median`
   * - com-Youtube
     - SciPy
     - 1.16.3
     - :bench:`snap.pagerank.com_youtube.scipy.conversion`
     - :bench:`snap.pagerank.com_youtube.scipy.warm_median`
   * - com-Youtube
     - GraphBLAS
     - python-graphblas 2026.11.0
     - :bench:`snap.pagerank.com_youtube.graphblas.conversion`
     - :bench:`snap.pagerank.com_youtube.graphblas.warm_median`
   * - com-Youtube
     - NetworKit
     - 11.3
     - :bench:`snap.pagerank.com_youtube.networkit.conversion`
     - :bench:`snap.pagerank.com_youtube.networkit.warm_median`
   * - com-Youtube
     - cuGraph
     - 26.2.0
     - :bench:`snap.pagerank.com_youtube.cugraph.conversion`
     - :bench:`snap.pagerank.com_youtube.cugraph.warm_median`

GraphBLAS had the shortest CPU warm time on ca-AstroPh and com-Youtube. cuGraph
had the shortest warm time on com-Youtube. Conversion was excluded from the
warm-call measurement. The cuGraph conversion and algorithm both ran on the
GPU; the runner did not substitute a CPU backend.

The tests used the SNAP edge lists for `ego-Facebook
<https://snap.stanford.edu/data/egonets-Facebook.html>`_, `ca-AstroPh
<https://snap.stanford.edu/data/ca-AstroPh.html>`_, and `com-Youtube
<https://snap.stanford.edu/data/com-Youtube.html>`_. Cite McAuley and Leskovec,
NIPS 2012 for ego-Facebook; Leskovec, Kleinberg, and Faloutsos, ACM TKDD 2007
for ca-AstroPh; and Yang and Leskovec, ICDM 2012 for com-Youtube. The compressed
source checksums are:

- ego-Facebook: ``125e84db872eeba443d270c70315c256b0af43a502fcfe51f50621166ad035d7``
- ca-AstroPh: ``51bf1e2cace269b884481a8502474efa67c0fd01d998ff7f5a154d7d3e527f27``
- com-Youtube: ``dff1b97ba7d2fa9c59884b67dcd2275e717ff9501f86ed82ce6582ed4971f3e0``

The ca-AstroPh source file contains mirrored records and self-loops; its unique
undirected edge count matches the SNAP page. The pages provide citation
guidance; no explicit reuse license was identified there during preparation.

Runtime versions were igraph 1.0.0, SciPy 1.16.3, python-graphblas 2026.11.0
with SuiteSparse GraphBLAS 10.5.2.0, NetworKit 11.3, and cuGraph 26.2.0 from
RAPIDS 26.02. NetworKit 11.3 was built from upstream source. The full source
checksums, runtime pins, and per-backend parity and memory results are recorded
with the `benchmark runner <https://github.com/graphistry/pyg-bench>`_.

.. bench-provenance:: snap-pagerank-multisize-20261208
