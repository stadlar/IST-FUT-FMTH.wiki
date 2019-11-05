## Account transfer

```javascript
{
  "Document": {
    "-xmlns": "urn:iso:std:iso:20022:tech:xsd:pain.001.001.03",
    "CstmrCdtTrfInitn": {
      "GrpHdr": {
        "MsgId": "MIPI-123456789RI-123456789",
        "CreDtTm": "2017-02-14T20:23:34.000Z",
        "NbOfTxs": "1",
        "CtrlSum": "123",
        "InitgPty": {
          "Nm": "PaymentInitiator",
          "Id": {
            "OrgId": {
              "Othr": {
                "Id": "DE10000000012",
                "SchmeNm": { "Prptry": "PISP" }
              }
            }
          }
        }
      },
      "PmtInf": {
        "PmtInfId": "BIPI-123456789RI-123456789",
        "PmtMtd": "TRF",
        "NbOfTxs": "1",
        "CtrlSum": "123",
        "PmtTpInf": {
          "SvcLvl": { "Cd": "SEPA" }
        },
        "ReqdExctnDt": "2017-02-15",
        "Dbtr": { "Nm": "PSU Name" },
        "DbtrAcct": {
          "Id": { "IBAN": "DE87200500001234567890" }
        },
        "ChrgBr": "SLEV",
        "CdtTrfTxInf": {
          "PmtId": { "EndToEndId": "RI-123456789" },
          "Amt": {
            "InstdAmt": {
              "-Ccy": "EUR",
              "#text": "123"
            }
          },
          "Cdtr": { "Nm": "Merchant123" },
          "CdtrAcct": {
            "Id": { "IBAN": " DE23100120020123456789" }
          },
          "RmtInf": { "Ustrd": "Ref Number Merchant-123456" }
        }
      }
    }
  }
}
```