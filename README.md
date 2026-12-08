## No 1

Diagram tersebut menunjukan infrastruktur aplikasi peminjaman online, dimana user melalui mobile apps melakukan pengajuan peminjaman online dengan hit backend microservice spring boot. microservice melakukan background proses melalui service worker, dan melanjutkan logic dan validasi terhadap pengajuan dan jika pengajuan disetujui dilanjutkan pencairan ke core banking system melaui SOA. 

OpenAPI digunakan untuk mendokumentasikan semua REST API, jenkins digunakan untuk automation CI/CD, dan Kibana digunakan untuk monitoring log dan menganalisa jika terjadi error

## No 2

### Endpoint
| Method | Path | Fungsi |
| --- | --- | ---|
| POST | /api/v1/disburse | Pencairan Pinjaman| 

### Header
| Header | Required | Keterangan |
| --- | --- | ---|
| Content Type | Y | Application/JSON| 
| Request-Id | Y | UUID|
| Authorization | Y | Bearer<jwt>|

### Request Body
```json
{
  "loan_id": "MDR-LN-001",
  "customer_id": "MDR-00001",
  "disbursement_details": {
    "approved_amount": 50000000,
    "admin_fee": 50000,
    "net_disbursement_amount": 49950000,
    "tenor": 60,
    "purpose": "KPR",
    "bank_code": "001",
    "bank_account": "1234567890",
    "branch": "Ciledug"
  }
}
```


| Field | Tipe Data | Validasi |
| --- | --- | ---|
| loan_id | String | Required | 
| customer_id | String | Required |
| disbursement_details.approved_amount | Integer | Required |
| disbursement_details.admin_fee | Integer | Required |
| disbursement_details.net_disbursement_amount | Integer | Required |
| disbursement_details.tenor | Integer | Required |
| disbursement_details.purpose | String | Required |
| disbursement_details.bank_code | String | Required (3 Digit) |
| disbursement_details.bank_account | String | Required (10-16 digit) |
| disbursement_details.branch | String | Required |

### Response Success (201)
```json
{
  "response_code" : "201",
  "status" : "OK",
  "message" : "Pencairan Sukses",
  "correlation_id" : "uuid",
  "data": {
    "loan_id": "MDR-LN-001",
    "customer_id": "MDR-00001",
    "approved_amount": 50000000,
    "admin_fee": 50000,
    "net_disbursement_amount": 49950000,
    "tenor": 12,
    "purpose": "KPR",
    "bank_code": "001",
    "bank_account": "1234567890",
    "branch": "Ciledug"
  }
}
```

### Response Failure
```json
{
  "response_code" : "400",
  "status" : "Failed",
  "message" : "Invalid request payload",
  "correlation_id" : "uuid"
}
```


| Response Code | Message |
| --- | --- |
| 400 | Invalid request payload | 
| 401 | Invalid or missing token | 
| 500 | Internal Server Error | 
| 500 | Service Downstream | 
