=====================
Prometheus Metrics
=====================

The featureflags server exposes Prometheus metrics that can be used to monitor the health and performance of the service.

Graph Metrics
-------------

.. describe:: action_time

   Action latency.

   :labels:
      - ``action`` (string) - Action name

.. describe:: action_errors

   Action errors count.

   :labels:
      - ``action`` (string) - Action name

.. describe:: graph_pull_time

   Graph pull time.

.. describe:: graph_pull_errors

   Graph pull errors count.