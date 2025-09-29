# Blockchain Layer 2 Payment Network with Gasless ERC20 Transfer

## 1. Introduction 
- ปัญหาใน Payment Network ปัจจุบัน (Visa, Mastercard)
- Pain points ของ Blockchain L1 (ค่า gas สูง, blocktime ช้า, UX แย่)
- Vision ของ Layer 2 กับการนำมาใช้จริงใน Payment

---

## 2. Blockchain Layer 2 for Payments 
- ความหมายของ Layer 2 (Rollup, Optimistic, ZK, Sidechain)
- Blocktime 1 วินาที → ข้อดีต่อ Payment network
- Scaling throughput ให้รองรับ transaction จำนวนมาก
- Use cases:
  - Retail payment
  - Micropayment
  - Recurring payment

---

## 3. ERC20 & Limitations for Payments 
- ERC20 Standard ปกติ → ต้องจ่าย gas เอง
- ทำไม gasless important ต่อ end-user
- ข้อจำกัดด้าน security / replay attack

---

## 4. EIP-3009: Transfer with Authorization 
- Concept: `receiveWithAuthorization`
- Parameters: from, to, value, validAfter, validBefore, nonce, signature
- Flow:
  1. ผู้โอน sign message
  2. ผู้รับ submit transaction
  3. Chain execute transfer
- ตัวอย่าง business logic:
  - Merchant รับ token โดยไม่ให้ลูกค้าจ่าย gas
  - Subscription / auto-debit payment

---

## 5. EIP-712: Typed Data Signing 
- ความสำคัญของ EIP-712 (human-readable signing)
- โครงสร้าง:
  - DomainSeparator
  - Types
  - Values
- Integration กับ wallet (Metamask, WalletConnect)
- Demo flow:
  1. User sign message
  2. Backend relay
  3. On-chain execution
- Security consideration:
  - Domain binding
  - ป้องกัน replay attack ข้าม chain

---

## 6. System Architecture for Gasless Payment Network 
- Roles:
  - **User (Payer)** → sign authorization
  - **Merchant (Payee)** → receive payment
  - **Relayer** → จ่าย gas แทน
  - **Settlement contract** บน Layer 2
- Revenue model:
  - ใครเป็นคนจ่าย gas? (merchant, relayer service, protocol sponsor)
- Integration กับ Layer 2 blocktime 1 วินาที → low-latency UX

---

## 7. Use Cases & Business Scenarios 
- Retail Payment (ร้านกาแฟ → scan QR)
- E-commerce Checkout
- Cross-border remittance
- Loyalty points / micropayment

---

## 8. Challenges & Future Work 
- UX & education (คนยังไม่คุ้นกับ signing)
- Security (phishing signature, expired nonce)
- Scalability & relayer management
- Interoperability → ขยายไป L1 / Multi-L2

---

## 9. Q&A / Wrap-up 
- Recap:
  - L2 → blocktime 1s → Payment
  - ERC20 + EIP-3009 → Gasless Transfer
  - EIP-712 → Secure Signing
- โอกาสในโลกจริง:
  - Financial inclusion
  - Seamless payments
