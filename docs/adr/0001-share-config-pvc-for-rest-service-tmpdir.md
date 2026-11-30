# Share `smlerp-config-pvc` for `smljavarestservice` Temp Directory

We mount the existing shared NFS claim `smlerp-config-pvc` at `/etc/config` in `smljavarestservice` and point `CATALINA_TMPDIR`, `JAVA_OPTS` (`-Djava.io.tmpdir=/etc/config`), and `SERVICE_CONFIG_DIR` to `/etc/config` instead of using a pod-local `emptyDir` or a dedicated PVC.

## Considered Options

- **Dedicated `emptyDir` at `/usr/local/tomcat/temp`**: Isolated per pod, but does not share `/etc/config` state or persist temporary files across restarts.
- **Separate NFS PVC for `/usr/local/tomcat/temp`**: Avoids mixing temporary files with configuration files, at the cost of provisioning and managing another `ReadWriteMany` claim.
- **Reuse `smlerp-config-pvc` at `/etc/config` (Chosen)**: Consolidates shared configuration and Tomcat temp storage under a single `ReadWriteMany` volume already used by `smlerp-service` and `smlerp-stock-process-service`.

## Consequences

- Tomcat temporary files and shared ERP configuration live together in `/etc/config` on `smlerp-config-pvc`, so cleanup or backup procedures for `/etc/config` must avoid deleting active configuration files.
- The `smljavarestservice3:sha-540c2e8-rootless` container user must retain read/write permissions on the underlying NFS export.
