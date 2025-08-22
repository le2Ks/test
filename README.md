# test



12:51:51
￼
getdifficulty


12:51:51
￼
48.97395853098208


12:51:54
￼
getnetworkhashps


12:51:54
￼
5920946676.68934


12:51:57
￼
getblockchaininfo


12:51:57
￼
{
  "chain": "main",
  "blocks": 32319,
  "headers": 32319,
  "bestblockhash": "00000000041b342e20beeb6ded789679b8958d16c175b2ed5a61d4de8eb97fd4",
  "difficulty": 48.97395853098208,
  "mediantime": 1755892118,
  "verificationprogress": 0.9998642647334918,
  "chainwork": "0000000000000000000000000000000000000000000000000012cbbd0a3c07e0",
  "pruned": false,
  "softforks": [
    {
      "id": "bip34",
      "version": 2,
      "enforce": {
        "status": true,
        "found": 1000,
        "required": 750,
        "window": 1000
      },
      "reject": {
        "status": true,
        "found": 1000,
        "required": 950,
        "window": 1000
      }
    }, 
    {
      "id": "bip66",
      "version": 3,
      "enforce": {
        "status": true,
        "found": 1000,
        "required": 750,
        "window": 1000
      },
      "reject": {
        "status": true,
        "found": 1000,
        "required": 950,
        "window": 1000
      }
    }, 
    {
      "id": "bip65",
      "version": 4,
      "enforce": {
        "status": true,
        "found": 1000,
        "required": 750,
        "window": 1000
      },
      "reject": {
        "status": true,
        "found": 1000,
        "required": 950,
        "window": 1000
      }
    }
  ],
  "bip9_softforks": [
    {
      "id": "csv",
      "status": "failed"
    }, 
    {
      "id": "dip0001",
      "status": "failed"
    }
  ]
}


12:54:03
￼
getblocktemplate


12:54:03
￼
{
  "capabilities": [
    "proposal"
  ],
  "version": 536870912,
  "rules": [
  ],
  "vbavailable": {
  },
  "vbrequired": 0,
  "previousblockhash": "00000000043141e36d42dbcdf6c5d3394bbe0141081188e88297f374cc8b08b9",
  "transactions": [
  ],
  "coinbaseaux": {
    "flags": ""
  },
  "coinbasevalue": 7120000000,
  "longpollid": "00000000043141e36d42dbcdf6c5d3394bbe0141081188e88297f374cc8b08b944",
  "target": "0000000005853600000000000000000000000000000000000000000000000000",
  "mintime": 1755892130,
  "mutable": [
    "time", 
    "transactions", 
    "prevblock"
  ],
  "noncerange": "00000000ffffffff",
  "sigoplimit": 20000,
  "sizelimit": 1000000,
  "curtime": 1755892441,
  "bits": "1c058536",
  "height": 32322,
  "masternode": {
  },
  "masternode_payments_started": false,
  "masternode_payments_enforced": true,
  "superblock": [
  ],
  "superblocks_started": false,
  "superblocks_enabled": false,
  "foundation": [
    {
      "payee": "RZ7gBAhUJ3Jqsem7zTPbgdkfrHEd3XpgrT",
      "script": "76a91405765052a0ecaf4a321231d93107ac69dc6ca5e688ac",
      "amount": 712000000
    }
  ]
}
