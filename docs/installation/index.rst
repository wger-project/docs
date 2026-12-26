.. _production:

Installation
============

For production, use the supplied stack in the :doc:`Docker Compose guide <docker>`
rather than running the ``wger/server`` image by itself. The stack includes nginx
to serve static files and uploaded media.

The other installation paths exist for cases where Docker isn't an option,
but they're not as extensively tested or are submitted by the community.

.. toctree::
   :maxdepth: 1
   :hidden:

   docker
   kubernetes
   from-source
   truenas
   cloudron
   proxmox

:doc:`docker`
    Recommended production setup, uses Docker and Docker Compose.

:doc:`kubernetes`
    Helm charts for deploying to a Kubernetes cluster.

:doc:`from-source`
    Installation from source, when Docker isn't an option.

**Community-contributed installation guides:**

:doc:`truenas`
    Installation guide for TrueNAS SCALE.

:doc:`cloudron`
    Package for Cloudron.

:doc:`proxmox`
    Proxmox installation script.