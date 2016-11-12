### [GET] /api/dns/v1/zones/

Get all user zones

    curl -X GET http://cloudns.ru/api/dns/v1/zones/ -u {EMAIL}:{SECRET}

**Results**

    {
      "items": [
        {
          "id": 15,
          "name": "test2.com",
          "status": "inactive"
        }
      ],
      "total": 1
    }

### [POST] /api/dns/v1/zones/

Create new zone

**Request**

     curl -XPOST https://cloudns.ru/api/dns/v1/zones/ -u {EMAIL}:{SECRET} -d '{"zone": "test4.com"}' -H "Content-Type: application/json"

**Response**

    {
      "message": "ok",
      "status": 0,
      "zone_id": 20
    }

### [DELETE] /api/dns/v1/zones/{ZONE}

Delete zone

**Request**

    curl -XDELETE https://cloudns.ru/api/dns/v1/{ZONE} -u {EMAIL}:{SECRET}

**Response**

    {
      "status": 0
    }

### [GET] /api/dns/v1/zones/{ZONE}

Get Zone details with layers list

**Example**

    curl -XGET https://cloudns.ru/api/dns/v1/{ZONE} -u {EMAIL}:{SECRET}

**Response**

    {
      "layers": [
        "default"
      ],
      "status": 0,
      "zone": {
        "id": 16,
        "name": "test3.com",
        "status": "inactive"
      }
    }
