# SML ERP Cluster

A Kubernetes deployment context hosting the SML ERP backend services, asynchronous stock processing, and shared configuration storage in the `smlerp` namespace.

## Language

**SML ERP Web Service**:
The core ERP application server handling primary business requests and publishing downstream stock work to the message broker.
_Avoid_: ERP backend, legacy service, web app

**SML Java REST Service**:
The REST API service exposing `/SMLJavaRESTService` endpoints for external or client integrations against the shared ERP configuration and database.
_Avoid_: REST backend, API gateway, Java service

**Stock Process Service**:
The background worker service that consumes stock processing tasks from the message broker and updates inventory state.
_Avoid_: Stock consumer, worker pod, queue processor

**Shared Config Volume**:
The single `ReadWriteMany` persistent storage claim mounted across all SML application services so they read identical ERP configuration files and shared temporary artifacts.
_Avoid_: Config folder, NFS disk, temp volume

**STOMP Broker**:
The external message broker connecting the SML ERP Web Service and Stock Process Service for asynchronous stock job delivery.
_Avoid_: Queue server, RabbitMQ, message bus

**SMLHook**:
The outbox webhook forwarder worker (`smlhook-worker` in the `smlerp` namespace) that polls ERP database outbox events and dispatches them to external webhooks with at-least-once delivery.
_Avoid_: Webhook daemon, DB trigger script, polling agent

**SML to TCC Order Status Updater**:
The integration service (`sml-tcc-updater` in the `smlerp` namespace) that receives webhooks from SML ERP, enriches order and payment status from PostgreSQL, and pushes status updates to the TCC API via its persistent outbox.
_Avoid_: TCC proxy, status cron, order sync job
