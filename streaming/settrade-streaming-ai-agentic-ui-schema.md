# Settrade Streaming — AI Agentic UI Schema

> **Context:** Conceptual UX/UI Case Study for Settrade Streaming\
> **Purpose:** Define structured data contracts for Lite/Pro mode orchestration, DR/DRx comparison, Quick Visual Order, and Fat-Finger Guardrails.

---

## 1. Core Entities

### 1.1 UserModeState

```json
{
  "active_mode": "lite | pro",
  "preserve_context": true,
  "active_account_type": "equity | tfex | cash_balance",
  "selected_symbol": "NVDA80"
}
```

### 1.2 AssetInstrument

```json
{
  "symbol": "NVDA80",
  "asset_class": "thai_equity | dr | drx | tfex",
  "currency": "THB",
  "last_price": 24.50,
  "change_pct": 3.2,
  "reference_fx": {
    "pair": "USD/THB",
    "rate": 34.10,
    "underlying_market_status": "open | closed | pre_market"
  },
  "tags": ["AI & Chips", "Global Hub"]
}
```

---

## 2. Agentic Intent & Recommendation Schema

```json
{
  "intent_id": "req_001",
  "persona_segment": "mook_dca | bridge_global | ton_pro",
  "raw_prompt": "DCA 3,000 THB in DR/DRx",
  "recommendations": [
    {
      "symbol": "NVDA80",
      "estimated_shares": 122,
      "estimated_commission_thb": 18.50,
      "risk_level": "low | medium | high",
      "rationale_short": "THB-quoted DR with FX reference"
    }
  ],
  "requires_human_confirmation": true
}
```

---

## 3. Quick Visual Order & Guardrail Schema

```json
{
  "order_draft_id": "ord_901",
  "symbol": "NVDA80",
  "side": "buy | sell",
  "input_mode": "amount_thb | shares",
  "amount_thb": 5000.00,
  "estimated_commission_thb": 18.50,
  "net_total_thb": 5018.50,
  "guardrail": {
    "triggered": true,
    "reason_code": "PRICE_DEVIATION | WIDE_SPREAD | ODD_LOT | STALE_QUOTE",
    "deviation_pct": 6.8,
    "confirmation_type": "tap | hold_1200ms",
    "allow_edit_without_reset": true
  }
}
```

---

## 4. UI Component Contract (Slide & Prototype Mapping)

| Component | Bound Schema | Key Display Fields |
| :--- | :--- | :--- |
| **Mode Switcher** | `UserModeState` | `active_mode`, `preserve_context` |
| **DR/DRx Hub Card** | `AssetInstrument` | `symbol`, `last_price`, `change_pct`, `reference_fx` |
| **Quick Visual Order** | `OrderDraft` | `amount_thb`, `estimated_commission_thb`, `net_total_thb` |
| **Guardrail Banner** | `guardrail` | `triggered`, `deviation_pct`, `confirmation_type` |