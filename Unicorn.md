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
        $ref: "#/definitions/Ipv4Addr" or null (TODO-Q)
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
  PathProperty:
    required:
    - domain-id
    - ingress-port
    properties:
      domain-id:
        type: string
      ingress-port:
        type: string
      egress-port:
        type: string
  PathQueryRequest:
    required:
    - queries
    properties:
      queries:
        type: array
        items:
          $ref: "#/definitions/QuerySpec"
  PathQueryResponse:
    required:
    - flow-paths
    - path-property
    properties:
      flow-paths:
        $ref: "#/definitions/VectorArray"
      path-property:
        type: array
        items:
          $ref: "#/definitions/PathProperty"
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
        name: flows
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
