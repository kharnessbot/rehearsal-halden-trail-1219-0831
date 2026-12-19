# Mold: Refund desk (1.1.0)

Returns

Dates are counted in: America/New_York

## Rules

- **R1** Halden rule 1: Our holiday policy starts now. Items delivered from November 15 to December 31 can be returned for a full refund within 45 days. Late returns that get store credit get 10 percent extra on the credit. Until further notice, finance wants to approve any refund or credit above $150 instead of $250.  
  source: request. Why: the client said so
- **R2** Halden rule 2: Our holiday policy starts now. Items delivered from November 15 to December 31 can be returned for a full refund within 45 days. Late returns that get store credit get 10 percent extra on the credit. Until further notice, finance wants to approve any refund or credit above $150 instead of $250.  
  source: request. Why: the client said so
- **R3** Halden rule 3  
  source: earlier:Q1. Why: the client said so
- **R4** Halden rule 4  
  source: earlier:Q1. Why: the client said so
- **R5** Halden rule 5  
  source: earlier:Q1. Why: the client said so
- **R8** Halden rule 8  
  source: earlier:Q1. Why: the client said so
- **R9** Halden rule 9  
  source: earlier:Q1. Why: the client said so
- **R10** Halden rule 10: Our holiday policy starts now. Items delivered from November 15 to December 31 can be returned for a full refund within 45 days. Late returns that get store credit get 10 percent extra on the credit. Until further notice, finance wants to approve any refund or credit above $150 instead of $250.  
  source: request. Why: the client said so
- **R11** Halden rule 11  
  source: earlier:Q1. Why: the client said so
- **R12** Halden rule 12  
  source: earlier:Q1. Why: the client said so

## Facts read from people's words

```json
{
  "order_id": {
    "type": "string",
    "meaning": "order number"
  },
  "injury": {
    "type": "boolean",
    "meaning": "hurt"
  },
  "legal_threat": {
    "type": "boolean",
    "meaning": "lawyer"
  },
  "kit_part": {
    "type": "string",
    "meaning": "part returned"
  },
  "problem": {
    "type": "enum",
    "values": [
      "defective",
      "none"
    ],
    "meaning": "what is wrong"
  }
}
```

## Events

- `ticket.created`: a message
- `approval.decided`: a decision

## Success

70%

## Replies

short
