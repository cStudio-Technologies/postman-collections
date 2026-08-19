# cStudios Postman & Bruno Collections 📬

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/cstudios)
[![Website](https://img.shields.io/badge/Website-cstudio.sbs-3A4ED8)](https://www.cstudio.sbs)
[![Docs](https://img.shields.io/badge/API_Docs-cstudio.sbs%2Fdocs-10B981)](https://www.cstudio.sbs/docs)

Official Postman collection for the **[cStudios Indian Verification & Data API Platform](https://www.cstudio.sbs)**.

Test all 15+ real-time Indian verification endpoints directly in Postman or Bruno with pre-configured requests, query parameters, and authentication headers.

---

## 🚀 How to Import into Postman

1. Download **[`cstudios-apis.postman_collection.json`](./cstudios-apis.postman_collection.json)**.
2. Open Postman and click **Import** (top left).
3. Drag & drop the downloaded JSON file.
4. Set your Collection Variable:
   - Click on the imported collection **cStudios Indian Verification APIs**.
   - Go to the **Variables** tab.
   - Set the `API_KEY` variable to your cStudios API key.
   - Click **Save**.

---

## ⚡ Endpoints Included

### 1. Finance & KYC
- `GET /v1/upi/verify` — Verify UPI ID (VPA) & retrieve account holder name
- `GET /v1/upi/lookup-by-number` — Find all UPI IDs linked to a mobile number
- `GET /v1/ifsc/info` — Bank branch, MICR code, and payment capabilities
- `GET /v1/gstin/to-pan` — Extract PAN & map all GST registrations
- `GET /v1/pan/to-gstin` — Discover all active/inactive GST registrations by PAN

### 2. Vehicle & Transportation
- `GET /v1/rto/vehicle-info` — Complete RTO registration, insurance, fitness & PUCC
- `GET /v1/vehicle/fastag` — Check FASTag active status, issuing bank & balance
- `GET /v1/rto/challan` — Traffic challan violation history & pending fines

### 3. Location & Intelligence
- `GET /v1/pincode/info` — Post office, city, district & state details
- `GET /v1/phone/info` — Telecom carrier, circle & location details
- `GET /v1/imei/info` — Smartphone model, brand & full hardware specs

---

## 🔑 Need a Free API Key?

- 🌐 **Website:** [https://www.cstudio.sbs](https://www.cstudio.sbs)
- 💬 **WhatsApp:** [Get Key on WhatsApp](https://wa.me/message/OFW3YTE333WOA1)
- 📧 **Email:** [contact@cstudio.sbs](mailto:contact@cstudio.sbs)

---

## 📄 License

This collection is released under the [MIT License](https://opensource.org/licenses/MIT).
