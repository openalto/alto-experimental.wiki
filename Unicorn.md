# ALTO in Cross-Domain Use Cases #

## Basic Type Schema Definition ##

``` yml
definitions:
  Ipv4Addr:
    type: string
    pattern: ^(([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])\.){3}([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5]))$
  FlowSpec:
    required:
    - srcIP
    - dstIP
    properties:
      srcIP:
        $ref: "#/definitions/Ipv4Addr"
      dstIP:
        $ref: "#/definitions/Ipv4Addr"
  QueryDesc:
    required:
    - flow
    - ingress-point
    properties:
      flow:
        $ref: "#/definitions/FlowSpec"
      ingress-point:
        $ref: "#/definitions/Ipv4Addr"
  VectorArray:
    type: array
    items:
      type: array
      items:
        type: integer
  ErrorResponse:
    properties:
      meta:
        properties:
          code:
            enum:
            - E_SYNTAX
            - E_MISSING_FIELD
            - E_INVALID_FIELD_TYPE
            - E_INVALID_FIELD_VALUE
          message:
            description: Provides the details of the error
            type: string
        required:
        - code
        type: object
```

## Inter-Domain Path Query ##

### Schema ###

``` yml
definitions:
  PathQueryRequest:
    required:
    - queries
    properties:
      queries:
        type: array
        items:
          $ref: "#/definitions/QueryDesc"
  PathQueryResponse:
    required:
    - ingress-point-paths
    properties:
      ingress-point-paths:
        type: array
        items:
          $ref: "#/definitions/Ipv4Addr"

paths:
  /as-path/lookup:
    post:
      description: "Make a recursive path query"
      consumes:
      - application/json
      produces:
      - application/json
      parameters:
      - in: body
        name: queries
        required: true
        schema:
          $ref: "#/definitions/PathQueryRequest"
      responses:
        200:
          description: Success
          schema:
            $ref: "#/definitions/PathQueryResponse"
        default:
          description: Error
          schema:
            $ref: "#/definitions/ErrorResponse"
```

### Simple Mode Example ###

If the media type in HTTP header is `application/json`, the cross-domain
path query protocol uses the simple mode.

**Request**

``` http
POST /xdom-alto/as-path/lookup
Host: as1.alto.example.com
Content-Length: [TBD]
Content-Type: application/json
Accept: application/json

{
  "queries": [
    {
      "flow": {
        "srcIP": "10.0.1.100",
        "dstIP": "10.0.2.100"
      },
      "ingress-point": null
    },
    {
      "flow": {
        "srcIP": "10.0.1.101",
        "dstIP": "10.0.3.100"
      },
      "ingress-point": null
    }
  ]
}
```

**Response**

``` http
HTTP/1.1 200 OK
Content-Length: [TBD]
Content-Type: application/json

{
  "ingress-point-paths": [
    ["173.16.1.2", "173.16.1.5"],
    ["173.16.1.2", "173.17.2.5", "172.18.1.8"]
  ]
}
```

## Intra-Domain Resource Query ##

### Schema ###

``` yml
definitions:
  ResourceProperty:
    required:
    - availbw
    properties:
      availbw:
        type: integer
  ResourceQueryRequest:
    required:
    - queries
    properties:
      queries:
        type: array
        items:
          $ref: "#/definitions/QueryDesc"
  ResourceQueryResponse:
    required:
      - ane-paths
      - ane-property
    properties:
      ane-paths:
        $ref: "#/definitions/VectorArray"
      ane-property:
        type: array
        items:
          $ref: "#/definitions/ResourceProperty"
paths:
  /rsa/lookup:
    post:
      description: Returns resource state abstraction in simple mode
      consumes:
      - application/json
      produces:
      - application/json
      parameters:
      - name: flows
        in: body
        required: true
        schema:
          $ref: "#/definitions/ResourceQueryRequest"
      responses:
        200:
          description: Success
          schema:
            $ref: "#/definitions/ResourceQueryResponse"
        default:
          description: Error
          schema:
            $ref: "#/definitions/ErrorResponse"
```

### Simple Mode Example ###

**Request**

``` http
POST /xdom-alto/rsa/lookup
Host: as2.alto.example.com
Content-Length: [TBD]
Content-Type: application/json
Accept: application/json

{
  "queries": [
    {
      "flow": {
        "srcIP": "10.0.1.100",
        "dstIP": "10.0.2.100"
      },
      "ingress-point": "173.16.1.2"
    },
    {
      "flow": {
        "srcIP": "10.0.1.101",
        "dstIP": "10.0.3.100"
      },
      "ingress-point": "173.16.1.2"
    }
  ]
}
```

**Response**

``` http
HTTP/1.1 200 OK
Content-Length: [TBD]
Content-Type: application/json

{
  "flow-resources": [
    [0, 1],
    [0, 2],
  ],
  "resource-property": [
    {
      "availbw": 100000000
    },
    {
      "availbw": 70000000
    },
    {
      "availbw": 50000000
    }
  ]
}
```

## Controller Query

### Schema

``` yml
definitions:
  UrlQueryRequest:
    required:
    - ingress-port
    properties:
      ingress-port:
        type: string
        description: The IP address of an ingress port
  UrlQueryResponse:
    required:
    - server-url
    properties:
      server-url:
        type: string
        description: The URL of a Unicorn domain server
paths:
  /unidom/lookup:
    post:
      description: Returns the URL for a Unicorn domain server (usually colocated with an SDN controller)
      consumes:
      - application/json
      produces:
      - application/json
      parameters:
      - name: query
        in: body
        required: true
        schema:
          $ref: "#/definitions/UrlQueryRequest"
      responses:
        200:
          description: OK
          schema:
            $ref: "#/definitions/UrlQueryResponse"
        default:
          description: Error
          schema:
            $ref: "#/definitions/ErrorResponse"
```

### Simple Mode Example

**Request**

**Response**
