# 06 — C4 Container

finance-budgets-api เป็นบริการเดี่ยวหนึ่งเรื่อง (Budgets) มีฐานข้อมูลของตัวเอง โค้ดร่วมมาจาก `platform-cellkit` 2.0.2 ที่ล็อกรุ่นไว้ repo นี้ไม่มีโค้ด API กลางของตัวเอง ถือ `cell.yaml`, migrations, ไฟล์สำหรับปล่อยงาน ขั้นตอนธุรกิจอยู่ใน [01](01-business-process.md)

อ่านจาก commit `d12f00b64c` เมื่อ 2026-12-31

```mermaid
flowchart TB
  CALLER["ผู้เรียก: เว็บ, MCP, งานอัตโนมัติ (ถือ token ของตัวเอง)"]
  subgraph RW["Railway project finance-budgets-api (Docker image เดียว)"]
    API["budgets-api: FastAPI, healthcheck /health, หลับเมื่อไม่มีคนใช้"]
  end
  subgraph GH["GitHub Actions"]
    REL["relay-outbox.yml: budgets-relay"]
  end
  subgraph LOCAL["เครื่องของเจ้าของ"]
    MCP["budgets-mcp: stdio"]
    DBT["budgets-db: migrate, provision"]
  end
  DB[("Neon Postgres: 1 ตารางข้อมูล, outbox, RLS ต่อ workspace")]
  EP["empire-platform: สิทธิ์ การบันทึกการทำงาน audit"]
  KF[("Kafka finance.events.v1")]
  CALLER -->|HTTPS, Bearer JWT| API
  MCP -->|HTTPS, token ของผู้เรียก| API
  API -->|role budgets_api| DB
  API -->|decide ก่อนอ่าน, execution รอบการเขียน| EP
  DBT -->|role budgets_migrator| DB
  API -->|ส่งทันทีหลังเขียน แบบพยายามเท่าที่ได้| KF
  REL -->|role budgets_publisher| DB
  REL -->|ส่งที่ค้าง| KF
```

## ส่วนประกอบ

| ส่วน | รันที่ไหน | ทำอะไร |
|---|---|---|
| `budgets-api` | Railway | API ของทุกทรัพยากรด้านล่าง ตรวจ JWT เอง แล้วถามสิทธิ์ที่ empire-platform |
| `budgets-relay` | GitHub Actions `relay-outbox.yml` | ส่ง event ใน outbox ที่ค้างไป Kafka เริ่มเมื่อ platform-jobs-worker หรือคนสั่ง |
| `budgets-mcp` | เครื่องที่เปิด MCP | เครื่องมือ `budgets.<resource>.*` เรียก API ด้วย token ของผู้เรียก |
| `budgets-db` | เครื่องของเจ้าของ | สร้างฐานข้อมูลและรัน migration ไม่ได้รันเองตอนปล่อย |

## ข้อมูล

| ทรัพยากร | เส้นทาง | ตาราง | ส่ง event |
|---|---|---|---|
| budget-plan | `/v1/budget-plans` | `budget_plans` | ใช่ |

## เมื่อบางส่วนล่ม

| ล่ม | ผล |
|---|---|
| empire-platform | อ่านและเขียนไม่ได้ (503) ตั้งใจให้เป็นแบบนี้ เพราะไม่รู้สิทธิ์ก็ไม่ให้ผ่าน `/health` ยังตอบปกติ |
| ฐานข้อมูล Neon | อ่านและเขียนไม่ได้ `/health` ยังตอบปกติ เพราะบอกแค่ว่าโปรแกรมเปิดอยู่ `platform-cellkit` 2.0.2 ยังไม่มี `/readyz` ที่ตรวจฐานข้อมูล |
| Kafka | การเขียนอื่นสำเร็จตามปกติ event ค้างใน outbox แล้วส่งใหม่ในรอบถัดไป |

## ปล่อยและย้อนกลับ

รวมเข้า `main` แล้ว Railway ปล่อยเองหลัง CI ผ่าน ทุกบริการอยู่ Singapore ใกล้ฐานข้อมูล ย้อนกลับด้วยการ redeploy รุ่นก่อนใน Railway ส่วน migration เพิ่มไฟล์ใหม่ต่อท้ายเท่านั้น จึงไม่ย้อนตามโค้ด

Sources: `cell.yaml`, `pyproject.toml`, `.railway/railway.ts`, `Dockerfile`, `db/roles.sql`, `migrations/`, `.github/workflows/relay-outbox.yml`; `platform-cellkit` 2.0.2: `app.py`, `platform.py`, `db.py`, `publisher.py`, `relay.py`, `refs.py`
