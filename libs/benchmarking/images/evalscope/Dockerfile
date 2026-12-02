FROM python:3.15.2-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

RUN pip install --no-cache-dir \
      "evalscope==1.11.1" \
      # The operator's generic wrapper reads the harness's stdout with awk, and evalscope's
      # report dumper uses numpy's toJSON; both are present transitively, but pinning them
      # here is cheaper than discovering the next base-image prune.
      numpy

WORKDIR /bench

# The operator runs `sh -c <script>` against this image; no project entrypoint exists.
# The command line comes from the plane in `parameters["command"]`, so no flags are baked in.
ENTRYPOINT ["sh"]
