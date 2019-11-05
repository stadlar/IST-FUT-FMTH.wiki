## Credit card top-up

## Pay claim



## Account transfer

Domestic payment from person to person

```javascript
{
  "Document": {
    "-xmlns": "urn:iso:std:iso:20022:tech:xsd:pain.001.001.03",
    "CstmrCdtTrfInitn": {
      "GrpHdr": {
        "MsgId": "MIPI-123456789RI-123456789",
        "CreDtTm": "2019-11-05T13:23:34.000Z",
        "NbOfTxs": "1",
        "CtrlSum": "999",
        "InitgPty": {
          "Nm": "PaymentInitiator",
          "Id": {
            "OrgId": {
              "Othr": {
                "Id": "IS10000000012",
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
        "CtrlSum": "999",
        "PmtTpInf": {
          "SvcLvl": { "Cd": "SEPA" }
        },
        "ReqdExctnDt": "2017-02-15",
        "Dbtr": { "Nm": "PSU Name" },
        "DbtrAcct": {
          "Id": { "IBAN": "IS87200500001234567890" }
        },
        "ChrgBr": "SLEV",
        "CdtTrfTxInf": {
          "PmtId": { "EndToEndId": "RI-123456789" },
          "Amt": {
            "InstdAmt": {
              "-Ccy": "ISK",
              "#text": "999"
            }
          },
          "Cdtr": { "Nm": "Merchant123" },
          "CdtrAcct": {
            "Id": { "IBAN": " IS23100120020123456789" }
          },
          "RmtInf": { "Ustrd": "Ref Number Merchant-123456" }
        }
      }
    }
  }
}
```