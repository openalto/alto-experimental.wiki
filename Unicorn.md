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
    - flows
    - ingress-point
    properties:
      flows:
        type: array
        items:
          $ref: "#/definitions/FlowSpec"
      ingress-point:
        type: $ref: "#/definitions/Ipv4Addr"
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
