# AIS K8s Pre POC Lab Config

ดู [คู่มือ Deploy และลำดับการติดตั้ง](INSTALL.md) สำหรับ requirements และขั้นตอน deploy YAML จนถึงการทดสอบบริการ และดูคำศัพท์ของระบบใน [CONTEXT.md](CONTEXT.md)

## ภาพรวมระบบ

```mermaid
flowchart LR
    subgraph K8S["Kubernetes · namespace: smlerp"]
        ERPService["ERP Service · HTTP 8080"]
        ERP["ERP<br/>smlerp-service"]
        RESTService["REST Service · HTTP 8080"]
        REST["Java REST<br/>smljavarestservice"]
        Stock["Stock Process<br/>smlerp-stock-process-service"]
        HookStatus["SMLHook Status · HTTP 8080"]
        Hook["SMLHook<br/>smlhook-worker"]
        TCCService["TCC Updater Service · HTTP 80"]
        TCC["TCC Updater<br/>sml-tcc-updater"]
        Config["Shared config PVC<br/>smlerp-config-pvc · /etc/config"]
        Admin["pgAdmin · ส่วนเสริม"]

        ERPService --> ERP
        RESTService --> REST
        HookStatus --> Hook
        TCCService --> TCC
        ERP --> Config
        REST --> Config
        Stock --> Config
    end

    Broker["STOMP broker"]
    DB[("PostgreSQL")]
    NFS["NFS Storage"]
    Webhooks["External Webhooks"]
    TCCAPI["TCC API"]

    ERP --> Broker
    Broker --> Stock
    ERP -.-> DB
    REST -.-> DB
    Stock -.-> DB
    Hook -.-> DB
    TCC -.-> DB
    Admin -.-> DB
    Config --> NFS
    Hook --> Webhooks
    Webhooks -.-> TCCService
    TCC --> TCCAPI
```


## Pre-requisites

- Kubernetes Cluster
- NFS Storage

## Quick Start

รันจาก root ของ repository ตามลำดับนี้ โดยดูคำสั่งและรายละเอียดใน [INSTALL.md](INSTALL.md)

1. **เตรียมระบบพื้นฐาน** — Kubernetes พร้อมใช้งาน, NFS provisioner และ StorageClass `nfs-client` พร้อม รวมถึง PostgreSQL, broker ที่รองรับ STOMP และไฟล์ config ของแอป
2. **สร้าง namespace `smlerp`** — ก่อนสร้าง resource ของแอปทั้งหมด
3. **สร้าง PVC สำหรับ config** — deploy `smlerp-service/smlerp-service-config-pvc.yaml` และรอ PVC เป็น `Bound`
4. **นำไฟล์ config ลง PVC** — ใช้ Pod ชั่วคราวตามคู่มือ คัดลอกไฟล์ให้ครบก่อนเริ่ม ERP และ Stock Process
5. **สร้าง Secrets ของทั้งสองบริการ** — ทำสำเนาและปรับค่าจาก `smlerp-service/smlerp-service-secret.yaml` และ `stockprocess-service/smlerp-stock-process-service-secret.yaml` ให้ตรงกับระบบจริง แล้ว deploy สำเนาที่แก้แล้ว
6. **Deploy ERP** — deploy `smlerp-service/smlerp-service-service-clusterip.yaml` ก่อน แล้วตามด้วย `smlerp-service/smlerp-service-deployment.yaml` และรอ rollout สำเร็จ
7. **Deploy Stock Process** — deploy `stockprocess-service/smlerp-stock-process-service-deployment.yaml` และรอ rollout สำเร็จ
8. **Deploy Java REST Service** — deploy `smljavarestservice/service.yaml` และ `smljavarestservice/deployment.yaml` (ใช้ `smlerp-config-pvc` ร่วมกันที่ `/etc/config`) และหากต้องการเปิดผ่าน Ingress ให้ deploy `smljavarestservice/ingress.yaml`
9. **Deploy SMLHook** — สร้าง Secret จาก `smlhook/secret.example.yaml` แล้ว deploy `smlhook/configmap.yaml`, รัน Job `smlhook/jobs/migrate.yaml` เมื่อต้อง migrate ฐานข้อมูล, และ deploy `smlhook/service.yaml` กับ `smlhook/deployment.yaml` (คง `replicas: 1` และ `Recreate`)
10. **Deploy SML to TCC Order Status Updater** — สร้าง Secret จาก `smltccorderstatusupdator/secret.example.yaml` แล้ว deploy `smltccorderstatusupdator/configmap.yaml`, `smltccorderstatusupdator/service.yaml` และ `smltccorderstatusupdator/deployment.yaml` (คง `replicas: 1` และ `Recreate`) และหากต้องการเปิดผ่าน Ingress ให้ deploy `smltccorderstatusupdator/ingress.yaml`
11. **ทดสอบบริการ** — ใช้ port-forward ตรวจ health ของแต่ละบริการ แล้วทดสอบการเชื่อมต่อฐานข้อมูลและการส่ง/รับงานผ่าน broker

